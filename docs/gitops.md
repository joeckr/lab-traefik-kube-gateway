# GitOps (Flux CD)

Upon release, GitHub Actions packages [`deploy/helm/`](../deploy/helm/) (bundling the locked `traefik` subchart dependency) and publishes it as an OCI artifact to GHCR (`oci://ghcr.io/joeckr/charts/gateway-traefik`).

---

## Prerequisite: Gateway API CRDs

Ensure the cluster-scoped Kubernetes Gateway API Standard CRDs (`v1.6.1` or newer) are installed and established before reconciling the `HelmRelease` (for example via a dedicated Flux `Kustomization` ordered with `dependsOn`).

---

## Reconciling with Flux CD (`OCIRepository` + `HelmRelease`)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: traefik
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: OCIRepository
metadata:
  name: gateway-traefik
  namespace: flux-system
spec:
  interval: 1h
  url: oci://ghcr.io/joeckr/charts/gateway-traefik
  ref:
    semver: ">=0.2.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: gateway-traefik
  namespace: traefik
spec:
  interval: 30m
  targetNamespace: traefik
  chartRef:
    kind: OCIRepository
    name: gateway-traefik
    namespace: flux-system
```

Cluster-specific overrides (such as `ports.web.forwardedHeaders.trustedIPs`, TLS listeners on `websecure`, or LoadBalancer annotations) can be supplied under `spec.values.traefik`.
