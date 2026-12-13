# exia-backend-app

A generic Helm chart for deploying backend services — Go/Golang, Java/Spring Boot, FastAPI/Python, or any other HTTP service — and exposing them through the Kubernetes Gateway API (Kong Gateway).

The chart renders the usual workload resources (Deployment, Service, ServiceAccount, ConfigMap, HPA, probes) plus a Gateway and an HTTPRoute when enabled, so a single chart can go from "plain service" to "routed behind Kong" without a separate manifests file.

## Requirements

| Resource | Requirement |
| --- | --- |
| Helm | 3.x |
| Kubernetes | 1.19+ |
| Gateway API | Gateway resources + a controller (e.g. Kong Ingress Controller) — only if `gateway.enabled` / `httpRoute.enabled` |
| Kong Ingress Controller | A `GatewayClass` matching `gateway.gatewayClassName` (default `kong-us`) |

## Install

```sh
# Add the chart as a dependency or deploy from a local checkout
helm install exia-backend-app . --namespace backend --create-namespace

# Deploy with overrides (e.g. a Go API on port 8080 with a /healthz probe)
helm install exia-backend-app . \
  --set type=golang \
  --set image.repository=registry.example.com/backend/go-api \
  --set service.ports[0].name=api --set service.ports[0].port=8080 --set service.ports[0].containerPort=8080 \
  --set readinessProbe.httpGet.path=/healthz --set readinessProbe.httpGet.port=api
```

To uninstall:

```sh
helm uninstall exia-backend-app --namespace backend
```

## Framework examples

The chart is runtime-agnostic. `type` is informational; the probes, ports, and startup behavior are the things that actually change per framework.

| Framework | `type` | Port | Probe path |
| --- | --- | --- | --- |
| Go/Golang (API only) | `golang` | `8080` | `/healthz` |
| Go/Golang (API + UI) | `golang` | `[api 8080, ui 3000]` | `/healthz` |
| Java / Spring Boot | `java` | `8080` | `/actuator/health` |
| FastAPI / Python | `fastapi` | `8000` | `/health` |
| Anything else | `generic` | `8080` | `/` |

For slow-starting apps (Java, FastAPI), enable `startupProbe` and `terminationGracePeriodSeconds` (default `30`) so the pod drains in-flight requests on shutdown.

## Key values

| Value | Description | Default |
| --- | --- | --- |
| `image.repository` / `image.tag` / `image.pullPolicy` | Container image | empty / chart `appVersion` / `IfNotPresent` |
| `replicaCount` | Replicas | `1` |
| `service.type` | Service type | `ClusterIP` |
| `service.port` | Primary HTTP port (single-port apps) | `80` |
| `service.ports` | Multi-port (e.g. API + UI) | `[]` |
| `config` | Create a ConfigMap from `files` and mount it at `mountPath` | disabled |
| `gateway` | Create a Kong Gateway (requires a matching `GatewayClass`) | enabled |
| `httpRoute` | Expose the service via Gateway API HTTPRoute | disabled |
| `resources` | CPU/memory requests & limits | `25m` / `32Mi` |
| `autoscaling` | HorizontalPodAutoscaler | disabled |
| `livenessProbe` / `readinessProbe` | HTTP probes | `/` on port `http` |

The full set of options (env, envFrom, command/args, volumes, securityContext, annotations, etc.) is documented inline in [`values.yaml`](values.yaml).

## Configuration from runtime config

To mount app configuration as files, enable `config` and set `config.files`:

```sh
helm install exia-backend-app . \
  --set config.enabled=true \
  --set config.files.app\\.yaml=profile:prod
```

Each key in `config.files` becomes a file under `config.mountPath` (default `/etc/config`).

## Routing through Kong

`gateway` is enabled by default, which creates a Kong Gateway (using `gateway.gatewayClassName`, default `kong-us`) and a matching TLS listener. Enable `httpRoute` to attach an HTTPRoute to that Gateway:

```sh
helm install exia-backend-app . \
  --set httpRoute.enabled=true \
  --set httpRoute.hostnames[0]=api.example.com
```

`httpRoute.rules` defaults to a `PathPrefix /` rule routing to the chart's own service; override with `backendRefs` to route to other services, and add filters (e.g. `RequestHeaderModifier`) per rule.

## CI / packaging

The chart's CI (`pull_request` on `main`) lints, renders manifests (defaults, Gateway+HTTPRoute, and a Java/multi-port/runtime-config scenario), validates them with `kubeconform`, and packages the chart. The packaged chart is pushed to the Nora OCI registry (`oci://nora.exia.app/exia-backend-app-ci`) with the semver tag `1.0.{run}-pr.{pr}`, which `exia-artifact-promoter` resolves after merge to promote the chart to `oci://nora.exia.app/exia-backend-app:1.0.{run}`.

## License

No license file is present in this repository yet — see the chart metadata for details.
