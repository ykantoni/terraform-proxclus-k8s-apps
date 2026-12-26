# terraform-proxclus-k8s-apps

Applications for the Talos cluster built by
[terraform-proxclus-k8s-infra](https://github.com/ykantoni/terraform-proxclus-k8s-infra),
deployed and kept in sync by **ArgoCD**. Nothing here is applied by hand or by
Terraform: ArgoCD watches this repo's `main` branch and reconciles the cluster
to it.

## How it's wired

k8s-infra's ArgoCD addon creates one root `Application` (app-of-apps) pointed
at `apps/` in this repo. Every file in `apps/` is itself an `Application`, so:

- **Add an app**: add `apps/<name>.yaml` (plus its values/manifests under
  `<name>/`), push to `main`.
- **Change an app**: edit its values or manifests, push to `main`.
- **Remove an app**: delete `apps/<name>.yaml`, push. Prune is on and every
  child `Application` carries ArgoCD's resources finalizer, so its workloads
  are deleted too — including PVCs.

All apps sync automatically with prune and self-heal: changes made with
`kubectl` drift-revert within minutes. Change things through Git.

**Nothing pushed, nothing deployed.** ArgoCD reads GitHub, not a local
checkout, so local commits have no effect until pushed.

## Layout

| Application | Source | Namespace |
| --- | --- | --- |
| `ollama` | otwld/ollama chart + `ollama/ollama-values.yaml` | `ollama` |
| `open-webui` | open-webui chart + `ollama/open-webui-values.yaml` | `ollama` |
| `cnpg-operator` | cloudnative-pg chart | `cnpg-system` |
| `postgres-cnpg` | `postgres-cnpg/manifests/` (a CNPG `Cluster`) | `postgres` |
| `postgres` | `postgres/` (plain StatefulSets, metrics exporter, dashboard) | `postgres-primary`, `postgres-standby` |
| `postgres-mcp` | `postgres-mcp/` (crystaldba/postgres-mcp against the primary) | `postgres-mcp` |

Chart-based apps are multi-source `Application`s: the upstream chart, plus
this repo as `$values` for their values file.

## Secrets

This repo is **public**. No credentials go in it. CNPG generates its own
Secrets in-cluster; the plain `postgres` and `postgres-mcp` apps get their Secrets from OpenBao,
through External Secrets Operator (see `postgres` below). The local
`postgres/.env.*` files are gitignored.

## Status

```bash
kubectl -n argocd get applications
argocd app list            # after argocd login <argocd-server IP> --insecure
```

## postgres

`postgres/external-secrets.yaml` syncs both credential Secrets from OpenBao's
`secret/postgres`, which needs k8s-infra's External Secrets Operator installed
first. Until they sync, the StatefulSets stay in `CreateContainerConfigError`.

To store the credentials, run once from k8s-infra's sibling vm-infra repo (see
its `openbao/README.md`):

```bash
just bao-seed-postgres
```

Both sides share one password so the standby can replicate from the primary.
Print them with `just generate` or `just postgres-secrets` in k8s-infra.

To change the password, update `secret/postgres` and run `ALTER USER` in the
database: Postgres reads `POSTGRES_PASSWORD` only when initializing an empty
volume. Secrets refresh within an hour, or at once with:

```bash
kubectl -n postgres-primary annotate externalsecret postgres-credentials force-sync="$(date +%s)" --overwrite
kubectl -n postgres-standby annotate externalsecret postgres-credentials force-sync="$(date +%s)" --overwrite
```

## postgres monitoring

Each StatefulSet runs a `postgres_exporter` sidecar on port 9187. It connects
over localhost as `POSTGRES_USER` and reads the database named by
`POSTGRES_DB`. `postgres/monitoring.yaml` adds a PodMonitor per server, the
alert rules, and the "PostgreSQL primary / standby" Grafana dashboard. The
Prometheus `namespace` label tells the two servers apart.

The two servers are independent: the standby doesn't replicate from the
primary, so both show the role Primary and the replication-lag panels and
`PostgresReplicationLag` alert stay empty until streaming replication is set up.

## postgres-mcp

[Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp) gives MCP
clients schema browsing, `EXPLAIN` plans, index advice and health checks on
the primary. It serves Streamable HTTP at `http://192.168.1.90:8000/mcp`
(pinned in Cilium's pool), and inside the cluster at
`http://postgres-mcp.postgres-mcp:8000/mcp`. For Claude Code:

```bash
claude mcp add --transport http postgres http://192.168.1.90:8000/mcp
```

It connects as `POSTGRES_USER` from OpenBao's `secret/postgres`, through its
own ExternalSecret. The password reaches it as `PGPASSWORD`, so it needs no
URL escaping.

It sees one database: `sandbox11`, set in `DATABASE_URI` in that
ExternalSecret's template (not OpenBao's `POSTGRES_DB`, which is `app`). SQL
can't switch databases, so to analyze another one, change the name there.

**No authentication:** anyone on the LAN who can reach port 8000 can use it.
It runs with `--access-mode=restricted`, so SQL is read-only with a time limit,
but clients can still read every table that user can, and that user is the
Postgres superuser. For less exposure, point it at a read-only role instead.

The server rejects requests whose `Host` header isn't on its
`--allowed-hosts` list (HTTP 421, `Invalid Host header`). Clients using a
different address or name need adding to that list in
`postgres-mcp/postgres-mcp.yaml`.

## Platform dependency

Every app depends on the platform at runtime only: the `longhorn` default
StorageClass, Cilium's LoadBalancer pool, (for postgres and postgres-mcp) External
Secrets Operator's `openbao` ClusterSecretStore, (for postgres) kube-prometheus-stack's
PodMonitor and PrometheusRule CRDs, and (for ollama) the GPU Operator's
`nvidia` RuntimeClass and `nvidia.com/gpu.present` node label. Nothing here
references k8s-infra's Terraform state.
