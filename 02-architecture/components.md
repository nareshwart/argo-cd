# Argo CD Components

Argo CD ships as several Deployments/StatefulSets in the `argocd` namespace, plus a set of CRDs. Understanding each helps with troubleshooting and sizing.

## Core components

### `argocd-server`
- The API server (gRPC + REST) and hosts the **Web UI**.
- All CLI (`argocd`) and UI interactions go through this.
- Handles authentication (local users, SSO via Dex/OIDC), authorization (RBAC via `argocd-rbac-cm`), and exposes the `Application`/`AppProject` API.

### `argocd-repo-server`
- Clones/fetches Git repositories and Helm chart repos.
- Generates final Kubernetes manifests: runs `helm template`, `kustomize build`, plain YAML read, or a config management plugin.
- Caches repository content and rendered manifests for performance.
- Does **not** talk to the target Kubernetes cluster — purely responsible for "what should be deployed."

### `argocd-application-controller`
- The core reconciliation loop / operator.
- Watches `Application` CRs, continuously compares live cluster state vs. desired manifests from repo-server.
- Computes **Sync Status** and **Health Status**.
- Executes sync operations (create/update/prune resources) against target clusters.
- Emits Kubernetes events and updates `Application` status subresource.

### `argocd-dex-server` (optional)
- Identity broker enabling SSO integration (OIDC/SAML/LDAP/GitHub/Google/Okta/etc.) without Argo CD needing to implement each protocol itself.
- Can be skipped if only using local admin user or an external OIDC IdP configured directly.

### `argocd-redis` (and `argocd-redis-ha` in HA installs)
- In-memory cache for the repo-server (rendered manifests) and application-controller (live state cache) to reduce load on Git and the Kubernetes API.

### `argocd-applicationset-controller`
- Manages `ApplicationSet` CRs — a templating layer that generates many `Application` resources from a single spec (e.g., one per Git directory, per cluster, per pull request). Key for scaling GitOps to many apps/clusters/teams.

### `argocd-notifications-controller`
- Watches Application state changes and sends notifications (Slack, email, webhook, MS Teams) based on triggers (e.g., "on sync succeeded", "on health degraded").

### `argocd-applicationset-controller` webhook & `argocd-repo-server` webhook endpoint
- `argocd-server` also exposes a webhook endpoint so Git providers (GitHub/GitLab/Bitbucket) can push events for near-instant sync instead of waiting for the polling interval.

## Custom Resource Definitions (CRDs)

| CRD | Purpose |
|---|---|
| `Application` | Declares a single deployable unit: source (repo, path, revision, Helm/Kustomize params) + destination (cluster, namespace) + sync policy |
| `AppProject` | Multi-tenancy boundary: allowed source repos, destination clusters/namespaces, allowed resource kinds, roles/RBAC |
| `ApplicationSet` | Generates multiple `Application` resources from generators (list, cluster, git directories/files, matrix, pull request) |
| `AppProject` roles + `argocd-rbac-cm` ConfigMap | Fine-grained RBAC (who can sync/delete which apps) |

## Supporting Kubernetes objects created at install time

- `ConfigMaps`: `argocd-cm` (general config — repos, resource customizations), `argocd-rbac-cm` (RBAC policy), `argocd-cmd-params-cm` (component command-line flags).
- `Secrets`: `argocd-secret` (admin password hash, TLS certs, server signing key), per-repo/per-cluster credential secrets (labeled `argocd.argoproj.io/secret-type`).
- `ServiceAccounts` per component, bound via RBAC `ClusterRole`/`ClusterRoleBinding` (application-controller needs broad permissions to manage arbitrary resource kinds across namespaces it's authorized for).

## Component interaction summary table

| Component | Talks to Git? | Talks to target K8s API? | Stateful? |
|---|---|---|---|
| argocd-server | No (only via repo-server) | Read-only for status | No |
| argocd-repo-server | Yes | No | Cache only (ephemeral) |
| argocd-application-controller | No (via repo-server) | Yes (apply/prune) | Cache only |
| dex-server | No (IdP calls) | No | No |
| redis | No | No | Cache only |
| applicationset-controller | Indirectly (generators) | Creates Application CRs | No |
| notifications-controller | No | Watches Application CRs | No |
