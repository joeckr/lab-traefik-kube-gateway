# Security & Hardened Architecture

Modern hardened Kubernetes environments (such as Talos Linux or clusters with Pod Security Admission enabled) enforce least privilege and namespace isolation. This wrapper chart is specifically tailored to meet the Kubernetes **Pod Security Standards (PSS) `restricted` profile**.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile:

- **Must Run As Non-Root**: Pod specification sets `runAsNonRoot: true` with non-root UID `65532` (`nonroot`) and GID `65532`. Containers cannot execute as UID 0.
- **No Host Namespaces (`hostNetwork: false`)**: Traefik runs inside its own isolated network namespace, preventing unauthorized access to the host network stack.
- **Drop All Capabilities**: Traefik runs on unprivileged container ports (`8000`, `8443`, `8080`, `9100`) and explicitly drops all capabilities (`capabilities.drop: ["ALL"]`). Unlike controllers binding directly to ports `< 1024`, Traefik does not require `NET_BIND_SERVICE` or file capabilities, preventing `EPERM` kernel execution rejections under `allowPrivilegeEscalation: false`.
- **Read-Only Root Filesystem**: The container runs with `readOnlyRootFilesystem: true`, mounting ephemeral `emptyDir` volumes at `/tmp` and `/data` to prevent runtime tampering with container binaries or configuration files.
- **Disallow Privilege Escalation**: Pods enforce `allowPrivilegeEscalation: false` to prevent child processes from acquiring additional privileges.
- **RuntimeDefault Seccomp**: Workloads enforce `seccompProfile: { type: RuntimeDefault }` to restrict syscalls to safe defaults.
- **Group Isolation**: Configured with `fsGroup: 65532` matching the controller's runtime group.

---

## Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | UID `65532` (`nonroot`), GID `65532`, `runAsNonRoot: true` |
| **Group Permissions** | Non-root GID / `fsGroup` | `fsGroup: 65532` |
| **Host Namespaces** | Forbidden (`hostNetwork: false`) | `hostNetwork: false` |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` (no elevated capabilities required) |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | `allowPrivilegeEscalation: false` |
| **Root Filesystem** | Read-only root filesystem recommended | `readOnlyRootFilesystem: true` with ephemeral `emptyDir` for `/tmp` and `/data` |
| **Port Binding** | Unprivileged (> 1024) | Listens on container ports `8000` (web), `8443` (websecure), `8080` (internal/ping), `9100` (metrics) |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Scoped API access | Managed via upstream chart ClusterRole RBAC & ServiceAccount |
| **Routing Layer** | Kubernetes Gateway API | `gateway.networking.k8s.io/v1` (`GatewayClass`, `Gateway`, `HTTPRoute`) |
| **Traffic Exposure** | Standard Kubernetes Service | `type: LoadBalancer` exposing external ports `80` and `443` |
