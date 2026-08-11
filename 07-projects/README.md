# Argo CD Projects (`AppProject`)

`AppProject` is the multi-tenancy building block in Argo CD. While an `Application` describes *what* to deploy, an `AppProject` defines the **boundary of what's allowed** — which repos, which clusters/namespaces, which resource kinds, and who can operate on the apps inside it.

## Why Projects (Segregation Benefits)

Without projects, every `Application` in the cluster implicitly belongs to the `default` project, which — out of the box — allows **any** source repo, **any** destination cluster/namespace, and **any** Kubernetes resource kind. That's fine for a single-team demo, but doesn't scale once multiple teams/environments share one Argo CD instance.

| Segregation concern | How `AppProject` solves it |
|---|---|
| **Repo sprawl** — any app could point at any Git repo, including untrusted/unapproved ones | `spec.sourceRepos` whitelists exactly which repositories apps in this project may use |
| **Blast radius** — a misconfigured app could target any cluster/namespace | `spec.destinations` restricts which cluster(s) + namespace(s) apps may deploy into |
| **Privilege creep** — apps could create cluster-scoped resources (CRDs, ClusterRoles, Namespaces) they shouldn't | `spec.clusterResourceWhitelist` / `clusterResourceBlacklist` control cluster-scoped kinds |
| **Unsafe namespaced resources** — e.g., a team shouldn't be able to deploy `NetworkPolicy` or `ResourceQuota` changes | `spec.namespaceResourceWhitelist` / `namespaceResourceBlacklist` control namespaced kinds |
| **No team-level access control** | `spec.roles` + `argocd-rbac-cm` define per-project RBAC roles (e.g., `read-only`, `deployer`) mapped to SSO groups |
| **Accidental prod changes from a dev pipeline's token** | Project-scoped roles issue project-scoped JWT tokens (via `argocd proj role create-token`) usable in CI, limited to that project only |
| **No visibility grouping** | The Argo CD UI can filter/list applications by project, giving each team a clear view of "their" apps |

In short: **Projects turn Argo CD from a single-tenant tool into a safe, self-service, multi-tenant platform.**

## Key `AppProject` Fields

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: team-payments
  namespace: argocd
spec:
  description: Project for the Payments team
  sourceRepos:
    - https://github.com/my-org/payments-*   # allowed git repos (supports globs)
  destinations:
    - server: https://kubernetes.default.svc
      namespace: 'payments-*'                 # allowed destination namespaces (supports globs)
  clusterResourceWhitelist:                    # allowed cluster-scoped kinds
    - group: ''
      kind: Namespace
  namespaceResourceBlacklist:                  # denied namespaced kinds (blacklist form)
    - group: ''
      kind: ResourceQuota
    - group: ''
      kind: LimitRange
  roles:
    - name: read-only
      description: Read-only access to payments apps
      policies:
        - p, proj:team-payments:read-only, applications, get, team-payments/*, allow
      groups:
        - my-org:payments-viewers
    - name: deployer
      description: Can sync/deploy payments apps
      policies:
        - p, proj:team-payments:deployer, applications, sync, team-payments/*, allow
        - p, proj:team-payments:deployer, applications, get, team-payments/*, allow
      groups:
        - my-org:payments-deployers
```

* **`sourceRepos`** — whitelist of Git/Helm repo URLs (supports `*` glob). Use `'*'` only for training/demo; scope tightly in real environments.
* **`destinations`** — whitelist of `{server, namespace}` pairs apps may deploy to. `server` can be `https://kubernetes.default.svc` (in-cluster) or a registered remote cluster URL.
* **`clusterResourceWhitelist` / `clusterResourceBlacklist`** — controls cluster-scoped kinds (e.g., `Namespace`, `ClusterRole`, `CustomResourceDefinition`). Whitelist and blacklist are mutually exclusive per project — pick one style.
* **`namespaceResourceWhitelist` / `namespaceResourceBlacklist`** — same idea, for namespaced kinds (`Deployment`, `Service`, `ConfigMap`, etc.).
* **`roles`** — project-scoped RBAC roles. Each role maps `policies` (casbin-style rules) and/or SSO `groups` to permissions like `get`, `sync`, `override`, `delete` — scoped only to applications in *this* project.
* **`orphanedResources`** *(optional)* — flags resources found in a project's namespaces that aren't managed by any Argo CD `Application` (helps catch drift/rogue manifests).

## Assigning Applications to a Project

Every `Application` must declare which project it belongs to via `spec.project` (defaults to `default` if omitted):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payments-api
  namespace: argocd
spec:
  project: team-payments   # <-- must match an existing AppProject
  source:
    repoURL: https://github.com/my-org/payments-api.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: payments-prod
```

If `payments-api`'s `repoURL` or `destination.namespace` falls outside what `team-payments` allows, Argo CD **rejects the Application at sync time** with a clear permission error — this is the enforcement point.

## Examples in this repo

| File | Demonstrates |
|---|---|
| [teama-teamb-open-projects.yaml](examples/teama-teamb-open-projects.yaml) | Two wide-open projects (`teama`, `teamb`) — baseline "no real restriction" starting point |
| [restrict-source-repo.yaml](examples/restrict-source-repo.yaml) | `sourceRepos` — only one Git repo permitted |
| [restrict-destination.yaml](examples/restrict-destination.yaml) | `destinations` — only one server/namespace permitted |
| [restrict-cluster-resource-whitelist.yaml](examples/restrict-cluster-resource-whitelist.yaml) | `clusterResourceWhitelist` — only `Namespace` allowed as a cluster-scoped kind |
| [restrict-namespace-resource-whitelist.yaml](examples/restrict-namespace-resource-whitelist.yaml) | `namespaceResourceWhitelist` — only `Deployment` allowed as a namespaced kind |
| [restrict-namespace-resource-blacklist.yaml](examples/restrict-namespace-resource-blacklist.yaml) | `namespaceResourceBlacklist` — all namespaced kinds allowed except `NetworkPolicy` |
| [application-using-demo-project.yaml](examples/application-using-demo-project.yaml) | An `Application` assigned to a project via `spec.project` |
| [team-payments-project.yaml](examples/team-payments-project.yaml) | A realistic, fully-restricted project combining repo, destination, resource & RBAC rules |
| [payments-api-application.yaml](examples/payments-api-application.yaml) | A valid `Application` that satisfies `team-payments`'s restrictions |
| [payments-api-bad-repo.yaml](examples/payments-api-bad-repo.yaml) / [payments-api-bad-namespace.yaml](examples/payments-api-bad-namespace.yaml) | Intentionally invalid apps used in the lab to prove enforcement |

Continue to the [lab](lab.md) to configure and test a project hands-on.

