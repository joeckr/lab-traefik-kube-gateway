# lab-traefik-kube-gateway

A Helm wrapper chart repository tailored for deploying a hardened, rootless Traefik Kubernetes Gateway API Controller (`traefik`) to Kubernetes clusters (such as Talos Linux) enforcing Pod Security Standards (`restricted` profile).

> **Note**: This repository is an umbrella/wrapper Helm chart wrapping the official upstream [`traefik`](https://traefik.github.io/charts) chart. It provides pre-configured, production-hardened defaults for clusters that enforce rootless execution across all namespaces, using the modern Kubernetes Gateway API (`gateway.networking.k8s.io/v1`).

---

## Features

- **Helm Wrapper Chart (`deploy/helm/`)**:
  - Overrides and configures the official upstream `traefik` chart (version `43.0.0`).
  - **Rootless & Hardened by Default**: Strictly compliant with the Kubernetes **Pod Security Admission (PSA) `restricted` profile**.
  - **Zero Elevated Capabilities**: Runs completely unprivileged by dropping `ALL` capabilities (`capabilities.drop: ["ALL"]`) with *zero* added capabilities. Binds to unprivileged container ports `8000` (`web`) and `8443` (`websecure`).
  - **Read-Only Root Filesystem**: Enforces `readOnlyRootFilesystem: true` with ephemeral `emptyDir` volumes mounted for `/tmp` and `/data`.
  - **No Host Networking**: Sets `hostNetwork: false`, preventing host namespace access and ensuring strict network isolation.
  - **Unprivileged User Execution**: Runs under non-root UID `65532` (`nonroot`), GID `65532`, and `fsGroup: 65532`.
  - **Service-Based Traffic Exposure**: Configured with a `LoadBalancer` service mapping external ports `80 -> 8000` and `443 -> 8443` without requiring host port mapping.
  - **DaemonSet Architecture**: Deploys as a `DaemonSet` with control-plane and master node tolerations for compact lab and bare-metal environments.
  - **Pure Kubernetes Gateway API Provider**: Dedicated exclusively to the Kubernetes Gateway API (`gateway.networking.k8s.io/v1`) with legacy `Ingress`, `IngressClass`, and `kubernetesCRD` providers disabled.
  - **Pre-provisioned GatewayClass & Gateway**: Automatically deploys the `traefik` `GatewayClass` (`traefik.io/gateway-controller`) and `traefik-gateway` `Gateway` configured to accept `HTTPRoute` attachments from `All` namespaces on the `web` (`8000`) listener, while syncing LoadBalancer status addresses.
- **Local Compose (`compose.yml`)**:
  - Spin up and test Traefik locally with Podman Compose without needing a cluster, with pre-configured entrypoints, dashboard access, and healthcheck.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, GitOps, security standards, and testing workflows outside of the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases (including `crds-i` / `crds-u` for Gateway API CRDs).
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting, IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks (`addlicense`).
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Guide](docs/deployment.md) — Gateway API CRDs prerequisite, chart overrides, development vs. cluster Helm installation, namespace PSA labeling, and example `HTTPRoute`.
- [GitOps (Flux CD)](docs/gitops.md) — Reconciling the published GHCR OCI chart with Flux CD.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix and zero-capability design.
- [Testing & Validation](docs/testing.md) — Local Compose test, CRD check, chart linting/rendering, Trivy scanning, and Gateway/controller verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Scans for secrets, IaC misconfigs, and workflow security
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Wrapper chart definition with traefik dependency
│       ├── Chart.lock               # Pinned dependency lockfile
│       ├── values.yaml              # Hardened rootless Gateway API configuration overrides
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           └── .gitkeep             # Wrapper chart templates placeholder
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # CRDs, chart overrides, Helm install, and HTTPRoute example
│   ├── gitops.md                    # Flux CD deployment guide
│   ├── security.md                  # Hardened PSS restricted architecture & matrix
│   └── testing.md                   # Validation and Gateway verification guide
├── compose.yml                      # Local lab service definition
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```sh
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `compose` | Start local Traefik container with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `crds-i` | Install Kubernetes Gateway API Standard CRDs | `kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml` |
| `crds-u` | Uninstall Kubernetes Gateway API Standard CRDs | `kubectl delete -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml --ignore-not-found` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install `test` Helm release for local dev/testing | `helm install test deploy/helm/` |
| `helm-u` | Uninstall `test` Helm release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and packages and pushes the Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
