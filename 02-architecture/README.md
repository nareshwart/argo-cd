# Argo CD Architecture

```mermaid
flowchart LR
    subgraph Git["Git Repositories"]
        G1[App manifests / Helm charts / Kustomize]
    end

    subgraph EKS["EKS Cluster (argocd namespace)"]
        API["argocd-server (API/Web UI/gRPC)"]
        RC[argocd-repo-server]
        AC[argocd-application-controller]
        DEX["Dex / OIDC provider (optional)"]
        REDIS["Redis cache"]
        NOTIF[argocd-notifications-controller]
        APPSET[argocd-applicationset-controller]
    end

    subgraph Target["Target Clusters / Namespaces"]
        K8S[Kubernetes API]
        WORKLOAD["Deployments, Services, etc."]
    end

    USER["Operator / Developer"] -->|"CLI, UI, kubectl apply Application CR"| API
    G1 -->|"git clone/fetch"| RC
    API --> RC
    API --> AC
    AC -->|"reads rendered manifests"| RC
    AC -->|"diff & apply"| K8S
    K8S --> WORKLOAD
    API --> REDIS
    AC --> REDIS
    API --> DEX
    NOTIF --> AC
    APPSET --> API
```

## High-level flow

1. A user (or CI pipeline) commits Kubernetes manifests / Helm chart changes to a Git repository.
2. Argo CD's **repo-server** periodically (default 3 min, or webhook-triggered) fetches the repo and renders manifests (plain YAML, Helm template, Kustomize build, etc.) into final Kubernetes objects.
3. The **application-controller** compares the rendered *desired state* against the *live state* in the target cluster (via the Kubernetes API), producing:
   - **Sync Status**: `Synced` / `OutOfSync`
   - **Health Status**: `Healthy` / `Progressing` / `Degraded` / `Missing` / `Suspended`
4. Depending on the `Application`'s sync policy:
   - **Manual**: a human clicks "Sync" in UI/CLI.
   - **Automated**: controller applies changes immediately, optionally with `prune` (delete resources removed from Git) and `selfHeal` (revert manual/out-of-band cluster changes).
5. The **API server** exposes gRPC/REST used by the CLI, Web UI, and the `Application`/`AppProject` CRDs stored in the `argocd` namespace via the Kubernetes API — Argo CD itself is "just" a set of controllers watching its own CRDs.

## Single-cluster vs multi-cluster

- **Single cluster mode**: Argo CD installed in the same EKS cluster it manages (`in-cluster` destination). Simplest — what we'll do in the lab.
- **Hub-and-spoke mode**: One "management" EKS cluster runs Argo CD; it manages other clusters registered via `argocd cluster add` (stores a `Secret` with the target cluster's kubeconfig/service account token). Useful for managing dev/stage/prod as separate EKS clusters from one Argo CD instance.

## Reconciliation loop (why it's "GitOps")

```mermaid
sequenceDiagram
    participant Git
    participant RepoServer as repo-server
    participant AppController as application-controller
    participant K8s as EKS API Server

    loop every reconciliation interval / webhook
        AppController->>RepoServer: request rendered manifests for revision
        RepoServer->>Git: git fetch (cache in repo-server)
        Git-->>RepoServer: manifests / chart
        RepoServer-->>AppController: rendered K8s objects (desired state)
        AppController->>K8s: get live state of resources
        K8s-->>AppController: live objects
        AppController->>AppController: diff desired vs live
        alt OutOfSync & auto-sync enabled
            AppController->>K8s: kubectl apply (create/update/prune)
        else Manual
            AppController-->>AppController: mark OutOfSync, wait for user Sync
        end
    end
```

## Architecture 


![Argo-CD-Arch](../img/argocd_architecture.png)