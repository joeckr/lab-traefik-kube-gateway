# Deployment Guide

This repository maintains [`deploy/helm/`](../deploy/helm/) as the Helm wrapper chart overriding the official upstream [`traefik`](https://traefik.github.io/charts) chart (version `43.0.0`) configured exclusively for the Kubernetes Gateway API (`gateway.networking.k8s.io/v1`), alongside a root [`compose.yml`](../compose.yml) for fast local Traefik experimentation.

---

## 1. Prerequisite: Install Gateway API CRDs

Because upstream Traefik charts (`>= v38.x`) do not bundle Kubernetes Gateway API CRDs, install the official Standard channel Gateway API CRDs into your cluster before deploying the chart.

> [!NOTE]
> **CRDs are cluster-scoped**: CustomResourceDefinitions (`apiextensions.k8s.io/v1`) and `GatewayClass` resources are cluster-wide and **do not** belong to a specific namespace (you do not need `-n <namespace>` when applying them). However, the instantiated `Gateway`, `DaemonSet`, and `Service` created by the Helm chart—as well as any `HTTPRoute` resources created by your workloads—**are** namespaced. Because this chart configures `namespacePolicy.from: All` on the `Gateway` listener, `HTTPRoute` resources in any namespace can attach to the `traefik-gateway` in the release namespace.

```sh
mise run crds-i
# or: kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml

# Verify the cluster-scoped CRDs are established
kubectl get crd | grep gateway.networking.k8s.io
```

---

## 2. Chart Defaults & Overrides (`deploy/helm/values.yaml`)

[`deploy/helm/values.yaml`](../deploy/helm/values.yaml) configures the following hardened defaults on top of upstream `traefik`:

| Setting | Default in `deploy/helm/values.yaml` | Purpose |
|---|---|---|
| `traefik.deployment` | `enabled: true`, `kind: DaemonSet` | Deploys Traefik across cluster nodes for compact lab and bare-metal environments. |
| `traefik.podSecurityContext` | `runAsNonRoot: true`, UID/GID/`fsGroup: 65532`, `seccompProfile: RuntimeDefault` | Enforces non-root execution (`nonroot`) under PSS `restricted`. |
| `traefik.securityContext` | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: ["ALL"]` | Zero added Linux capabilities and immutable root filesystem (ephemeral `emptyDir` for `/tmp` and `/data`). |
| `traefik.service` | `enabled: true`, `single: true`, `type: LoadBalancer` | Maps external ports `80 -> 8000` and `443 -> 8443` without host networking or hostPort mappings. |
| `traefik.ports.web.forwardedHeaders.trustedIPs` | `["10.244.0.0/16"]` | Trusts forwarded headers from the cluster pod CIDR. |
| `traefik.gatewayClass.enabled` | `true` | Provisions the `traefik` `GatewayClass` (`traefik.io/gateway-controller`). |
| `traefik.gateway` | `enabled: true`, listener `web` on port `8000` (`HTTP`, `namespacePolicy.from: All`) | Pre-provisions `traefik-gateway` accepting `HTTPRoute` attachments from all namespaces. |
| `traefik.providers` | `kubernetesGateway.enabled: true` (`statusAddress.service.enabled: true`), `kubernetesCRD`/`kubernetesIngress`/`ingressClass` disabled | Pure Kubernetes Gateway API controller syncing LoadBalancer status addresses. |
| `traefik.resources` | Requests `100m`/`90Mi`, Limits `500m`/`256Mi` | Predictable resource bounds for lab nodes. |
| `traefik.tolerations` | `control-plane` & `master` (`Exists`, `NoSchedule`) | Allows scheduling on tainted control-plane nodes. |

---

## 3. Deploying to Kubernetes (`helm`)

> [!IMPORTANT]
> The `mise run helm-i` and `mise run helm-u` tasks are strictly for **development and testing** (they install/uninstall a release named `test` in your current default namespace). For an actual cluster installation, run `helm upgrade --install` directly with your desired release name and target namespace (or pull the published OCI chart from GHCR).

### Development & Testing (`mise`)

```sh
mise run helm-i
# Runs: helm install test deploy/helm/
```

### Actual Cluster Installation (`helm`)

Install (or upgrade) the chart into a dedicated namespace (e.g., `traefik` or `gateway-system`) from the local `deploy/helm/` directory or published GHCR OCI artifact:

```sh
# Install from local chart directory
helm upgrade --install gateway-traefik deploy/helm/ \
  --namespace traefik \
  --create-namespace

# Or install directly from GHCR OCI registry
helm upgrade --install gateway-traefik oci://ghcr.io/joeckr/charts/gateway-traefik \
  --namespace traefik \
  --create-namespace
```

> [!NOTE]
> When creating a new namespace on a cluster that enforces `restricted` Pod Security Admission at the namespace level, ensure the namespace is labeled accordingly:
>
> ```sh
> kubectl label namespace traefik \
>   pod-security.kubernetes.io/enforce=restricted \
>   pod-security.kubernetes.io/enforce-version=latest \
>   --overwrite
> ```

---

## 4. Routing Traffic with an `HTTPRoute`

Because `traefik-gateway` configures `namespacePolicy.from: All` on its `web` listener, workloads in any namespace can attach an `HTTPRoute` by referencing the `Gateway` name and namespace:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-app
  namespace: default
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
      sectionName: web
  hostnames:
    - "app.example.lab"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: example-app
          port: 8080
```

---

## 5. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) to spin up Traefik (`traefik:v3.8.0`) locally with Podman Compose without needing a cluster:

```sh
mise run compose
mise run logs
mise run down
```

---

## 6. Uninstalling from the Cluster

Clean up the deployed release (and optionally the Gateway API CRDs):

```sh
# Development / test release teardown
mise run helm-u
# or: helm uninstall test

# Actual cluster release teardown
helm uninstall gateway-traefik --namespace traefik

# Optional: Remove cluster-wide Gateway API CRDs
mise run crds-u
```
