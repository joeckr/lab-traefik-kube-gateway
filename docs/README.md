# Documentation

Detailed documentation for `lab-traefik-kube-gateway` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Guide](deployment.md) — Gateway API Standard CRDs prerequisite, chart defaults & overrides (`deploy/helm/values.yaml`), local Compose, development vs. cluster Helm installation, namespace PSA labeling, and example `HTTPRoute`.
- [GitOps (Flux CD)](gitops.md) — Reconciling the published GHCR OCI chart (`oci://ghcr.io/joeckr/charts/gateway-traefik`) via Flux CD alongside Gateway API CRDs.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) architecture, zero-capability unprivileged ports, read-only root filesystem, and compliance matrix.
- [Testing & Validation](testing.md) — Local Compose test, CRD check, chart dependency building, linting, rendering, Trivy config scanning, and Gateway/controller cluster verification.
