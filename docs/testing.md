# Testing & Validation

---

## 1. Local Container Smoke Test (`compose.yml`)

Validate Traefik startup, entrypoints, and healthcheck locally via Podman Compose:

```sh
mise run compose
curl -sf http://localhost:8080/ping
mise run logs
mise run down
```

---

## 2. Build Dependencies, Lint, Render & Scan

Before deploying to a cluster, download the upstream `traefik` dependency tarball and validate the chart:

```sh
# Build upstream traefik dependency
mise run helm-d
# or: helm dependency build deploy/helm/

# Lint the chart
mise run helm-l
# or: helm lint deploy/helm/

# Render templates to rendered.yaml
mise run helm-t
# or: helm template test deploy/helm/ > rendered.yaml

# Scan deploy/ with Trivy
mise run trivy-config

# Run all repository hook checks
mise run check
```

---

## 3. Cluster Prerequisites & Deployment

Ensure Gateway API Standard CRDs are installed before installing the chart (see [Deployment Guide](deployment.md) for dedicated-namespace installation):

```sh
# Install cluster-scoped Gateway API Standard CRDs
mise run crds-i
kubectl get crd | grep gateway.networking.k8s.io

# Deploy development / test release (`test` in current namespace)
mise run helm-i
```

---

## 4. Verifying Health, Gateway & Controller Status

Verify that the `GatewayClass`, `Gateway`, and controller pods run cleanly (add `-n traefik` if installed into a dedicated namespace):

```sh
# Check pod status
kubectl get pods -l app.kubernetes.io/name=traefik

# Inspect pod events for any security policy rejections
kubectl describe pod -l app.kubernetes.io/name=traefik

# Verify GatewayClass and Gateway status (ACCEPTED & PROGRAMMED = True)
kubectl get gatewayclass,gateway

# Stream controller logs
kubectl logs -l app.kubernetes.io/name=traefik -f

# Verify the LoadBalancer service
kubectl get svc -l app.kubernetes.io/name=traefik
```

---

## 5. Teardown

```sh
# Development / test release teardown
mise run helm-u

# Optional: Remove cluster-wide Gateway API CRDs
mise run crds-u
```
