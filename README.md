# agent-api-chart

Helm chart for **agent-api-server**, the agentic backend of the bouc.io AI platform: a two-phase
planner/executor loop with tool calling, memory retrieval, and SSE streaming.

## What it deploys

A stateless Deployment plus a ClusterIP Service, backed by two bundled subcharts: **PostgreSQL**
(on the `pgvector/pgvector` image, since the agent shares the platform's vector-capable Postgres
baseline) and **Valkey** (Redis-compatible), which carries the BullMQ job queues, the pub/sub
channel that fans SSE events out to the UIs, and the run token vault.

| Object | Name |
|---|---|
| Deployment | `agent-api-chart` |
| Service | `agent-api-chart` (port 80 to container port `environment.PORT`) |
| ServiceAccount | `agent-api-chart` (when `serviceAccount.create`) |
| PodDisruptionBudget | `agent-api-chart-pdb` (when `pdb.create`) |
| HorizontalPodAutoscaler | `agent-api-chart` (when `autoscaling.enabled`) |
| Ingress | `agent-api-chart` (when `ingress.enabled`) |
| PostgreSQL StatefulSet / Service | `agent-api-chart-db` (pod `agent-api-chart-db-0`, PVC `data-agent-api-chart-db-0`) |
| Valkey Deployment / Service | `agent-api-chart-redis-master` (PVC `agent-api-chart-redis-master`) |

Names assume FluxCD's `releaseName: agent-api-chart`, which is also the Service name other workloads
and Istio route to; any other release name `<release>` gives `<release>-agent-api-chart`. The
container is named `agent-api-chart` either way, so use `-c agent-api-chart` with `kubectl exec`.

The PodDisruptionBudget covers the app pods and allows one unavailable pod by default, so a node
drain can always evict a single-replica pod.

## Values

Values live in three files. There is no plain `values.yaml`, so always pass `base` plus exactly
one environment file, `helm lint` included.

| File | Purpose |
|---|---|
| `base.values.yaml` | Defaults shared by every environment |
| `lcl.values.yaml` | Local cluster overrides |
| `snbx.values.yaml` | Sandbox cluster overrides |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the `agent-api-chart.image`
helper, so a relocating operator overrides only the registry half, per release or through
`global.imageRegistry`. A `repository` whose first path segment already looks like a host is used
verbatim. An empty `image.tag` falls back to the chart's `appVersion`. In the cluster, FluxCD image
automation sets the tag on the HelmRelease in `fluxcdboucio`, so the tag in these files only matters
for a manual install.

### App configuration

Non-secret settings are the `environment` block, rendered inline into the Deployment. That
includes the executor limits, the LLM circuit breaker, the SSE heartbeat and the model keep-alive.
What each variable means is in `agent-api-server/.env.example`.

### Credentials

Nothing in this chart holds a password or a key. All three secrets come from Secrets that External
Secrets Operator populates, and all are read with `secretKeyRef`, so no secret material lands in a
ConfigMap:

| Value | Consumed by | Keys used |
|---|---|---|
| `database.existingSecret` (and `postgres.auth.existingSecret`) | the app, and the bundled Postgres | `DATABASE_URL` for the app, `password` for Postgres |
| `cache.existingSecret` (and `valkey.auth.usersExistingSecret`) | the app, and the bundled Valkey | `REDIS_URL` for the app, `redis-password` for Valkey's `default` user |
| `runTokenVault.existingSecret` | the app | `RUN_TOKEN_VAULT_KEY`, the key of the run token vault (default name `boucio-agent-run-token-vault-secret`) |

All three are **required**, bundled or external: the helpers fail the render with an explicit
message rather than producing a workload that cannot authenticate. Values from before the Bitnami
exit (`postgresql.auth.existingSecret`, `redis.auth.existingSecret`) fail the same way. Without
`RUN_TOKEN_VAULT_KEY` the server itself refuses to start, so a missing ExternalSecret shows up as a
crashlooping pod, not as runs that silently act for nobody.

### Database

The bundled database is the CloudPirates
[`postgres`](https://github.com/CloudPirates-io/helm-charts/tree/main/charts/postgres) chart
on the `pgvector/pgvector` image (the official `postgres` image plus the `vector` extension,
multi-arch). The chart version is pinned in `Chart.yaml` and the image tag in `base.values.yaml`.
It replaced the deprecated Bitnami `postgresql` subchart. Its names come from
`postgres.fullnameOverride`, so they do not depend on the release name.

| Key | Meaning |
|---|---|
| `database.existingSecret` | **Required.** The Secret the app reads `DATABASE_URL` from (`boucio-agent-db-secret`, written by External Secrets) |
| `postgres.enabled` | `true` bundles the database, `false` drops it (external database) |
| `postgres.fullnameOverride` | `agent-api-chart-db`: the StatefulSet, the Service `DATABASE_URL` points at, and the PVC `data-agent-api-chart-db-0` |
| `postgres.auth.username` / `postgres.auth.database` | Per environment (`ps_agent` / `ps_agent_db` on local). Must match the DSN the ExternalSecret assembles, since the two build the same connection string from opposite ends |
| `postgres.auth.existingSecret` | The same Secret; the database takes its `password` key |
| `postgres.image.repository` / `.tag` | `pgvector/pgvector` and its tag. The chart reads the PostgreSQL major version from the `pgNN` part of the tag |

The bundled database renders no NetworkPolicy and no PodDisruptionBudget of its own: it is
protected by its password and Istio STRICT mTLS.

**External database:** set `postgres.enabled: false` and point the ExternalSecret's `DATABASE_URL`
at the instance; nothing changes on the app side. Istio egress is `REGISTRY_ONLY`, so an instance
outside the cluster also needs a `ServiceEntry` (not wired yet).

### Cache

The bundled cache is the [Valkey](https://github.com/valkey-io/valkey-helm) chart on the official
`valkey/valkey` image (multi-arch), pinned in `Chart.yaml`. It replaced the deprecated Bitnami
`redis` subchart. Its data is short-lived (queued jobs, pub/sub, vaulted tokens that expire with
their token), so it was not migrated.

| Key | Meaning |
|---|---|
| `cache.existingSecret` | **Required.** The Secret the app reads `REDIS_URL` from (`boucio-agent-redis-secret`, written by External Secrets) |
| `valkey.enabled` | `true` bundles Valkey, `false` drops it (external cache, e.g. Memorystore) |
| `valkey.fullnameOverride` | `agent-api-chart-redis-master`, the Bitnami Service name, kept so `REDIS_URL` did not change |
| `valkey.auth.aclUsers.default` | The ACL user the app authenticates as (`REDIS_URL` carries a password only); its password is the Secret's `redis-password` key |

**External cache:** set `valkey.enabled: false` and point the ExternalSecret's `REDIS_URL` at the
instance; nothing changes on the app side.

### Gated capabilities

These ship disabled and must be turned on deliberately:

| Value | Meaning |
|---|---|
| `environment.EVAL_AUTO_APPROVE` | Master switch letting headless eval runs skip the human approval gate. Set `"true"` only on eval clusters. A per-run flag alone does nothing while this is off |
| `environment.ALLOW_CODE_EXECUTE` | Enables the sandboxed `code_execute` tool. Requires a container runtime reachable from the pod |

The sandbox is tuned by `environment.SANDBOX_IMAGE`, `SANDBOX_TIMEOUT_MS`, `SANDBOX_MEMORY`,
`SANDBOX_CPUS` and `SANDBOX_PIDS`. Those limits constrain the executed code, not the runtime access
the pod is granted.

`environment.RUN_TOKEN_MIN_VALIDITY_S` refuses to start a run with a token that has less time left
(`401 token_near_expiry`). The vault has no lifetime of its own (each entry lives as long as its
token), so keep it well below Keycloak's access token lifespan minus oauth2-proxy's
`cookie_refresh`.

### Annotations

- `deploymentAnnotations` carries `reloader.stakater.com/auto: "true"`. A `secretKeyRef` env var is
  read once at pod start, so a rotated database password only takes effect after a restart, which
  Reloader triggers. Inert if Reloader is not installed.
- `podAnnotations` carries the Prometheus scrape trio (`prometheus.io/scrape`, `path`, `port`). The
  port must match `environment.PORT`, or the app metrics (run counts, durations, LLM tokens, tool
  outcomes) are silently never collected.

## Probes

All three probes come from values, and they use two different endpoints on purpose:

| Probe | Path | Role |
|---|---|---|
| `startupProbe` | `/health/live` | Gives migrations and startup a generous window before the pod is judged |
| `livenessProbe` | `/health/live` | Restarts a wedged process |
| `readinessProbe` | `/health/ready` | Removes the pod from Service endpoints without restarting it |

Splitting live from ready is what lets a pod whose dependencies are briefly unavailable drop out of
rotation instead of entering a restart loop.

## Local usage

```bash
helm dependency build                 # fetch the subcharts
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template agent-api-chart . -f base.values.yaml -f lcl.values.yaml
helm install agent-api-chart . -f base.values.yaml -f lcl.values.yaml
```

Swap `lcl.values.yaml` for `snbx.values.yaml` on the sandbox cluster. A bare `helm lint .` fails,
because there is no `values.yaml` to fall back on.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
