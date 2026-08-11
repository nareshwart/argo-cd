# Argo CD Learning Path

A hands-on, module-by-module guide to learning Argo CD — GitOps continuous delivery for Kubernetes.

## Repository Structure

Follow the modules in order:

| # | Module | Description |
|---|--------|-------------|
| 00 | [Pre-requisites](00-pre-req/README.md) | Kubernetes fundamentals required before starting |
| 01 | [Install](01-install/README.md) | Install Argo CD, [CLI commands](01-install/argocd-cli.md), expose the UI, and log in |
| 02 | [Architecture](02-architecture/README.md) | High-level architecture, plus a [components deep-dive](02-architecture/components.md) |
| 03 | [Repositories](03-repos/README.md) | Registering public/private Git & Helm repositories, credential templates |
| 04 | [Applications](04-applications/README.md) | `Application` concepts, with examples for [Helm](04-applications/helm/README.md), [Kustomize](04-applications/kustomization/README.md), [Jsonnet](04-applications/jsonnet/README.md), and a [directory of YAML files](04-applications/directory-of-files/README.md) |
| 05 | [App of Apps](05-app-of-apps/README.md) | Managing many Argo CD applications from one root app (directory-based & Helm-based) |
| 06 | [Deployment Clusters](06-deployment-clusters/README.md) | Deploying applications to local & [remote Kubernetes clusters](06-deployment-clusters/add-remote-cluster.md) |
| 07 | [Projects](07-projects/README.md) | `AppProject` multi-tenancy, segregation benefits, restriction examples, and a [hands-on lab](07-projects/lab.md) |

> Diagrams referenced across modules live in [img/](img/).

Additionally, [training/](training/lab-02-repos-applications.md) contains hands-on lab documents for an instructor-led Argo CD training session.

---

# What is Argo CD & Why Is It Used

## GitOps — the foundation

GitOps is an operating model where:
- **Git is the single source of truth** for the desired state of infrastructure & applications.
- An **automated agent (operator/controller)** continuously reconciles the live state in the cluster to match what's declared in Git.
- All changes go through Git (pull requests, reviews, commit history = audit trail).

Traditional CI/CD ("push" model): pipeline builds → pipeline runs `kubectl apply` / `helm upgrade` directly against the cluster. The pipeline needs cluster credentials, and there's no continuous drift detection.

GitOps ("pull" model): an in-cluster controller watches Git and pulls changes, applying them itself. No external system needs cluster-admin credentials, and drift is auto-detected/corrected.

## What is Argo CD

Argo CD is a **declarative, GitOps continuous delivery tool for Kubernetes**. It is a CNCF graduated project.

- Runs **inside** the Kubernetes cluster (or a hub cluster managing many spoke clusters).
- Watches one or more Git repositories containing Kubernetes manifests (raw YAML, Kustomize, Helm charts, Jsonnet).
- Continuously compares (**diffs**) the desired state (Git) with the live state (cluster) — this is called **Sync Status**.
- Reports **Health Status** of each resource/application (Healthy, Progressing, Degraded, Suspended, Missing).
- Can **auto-sync** (apply changes automatically) or require manual approval — great for controlled promotion across dev/stage/prod.
- Provides a Web UI, CLI (`argocd`), and a Kubernetes-native API (everything is a CRD, so also scriptable via `kubectl`).

## Why Argo CD is used

| Problem without GitOps/Argo CD | How Argo CD solves it |
|---|---|
| Cluster credentials scattered across CI pipelines | Only Argo CD (in-cluster) needs cluster access; CI only needs to push to Git |
| Manual `kubectl apply`, config drift goes unnoticed | Continuous reconciliation loop detects & can auto-heal drift |
| No audit trail for "who changed what in the cluster" | Git history is the audit trail; cluster changes = Git commits |
| Hard to visualize what's running vs. desired | Web UI shows resource tree, diffs, sync/health status per app |
| Promoting across environments is error-prone | Same manifests/Helm chart promoted via Git branches/folders/tags |
| Managing many clusters/apps is unstructured | `AppProject` for multi-tenancy/RBAC; "App of Apps"/ApplicationSets for scaling to hundreds of apps/clusters |
| Rollbacks are manual and slow | One-click rollback to any previous Git-tracked revision |

## Key Argo CD Concepts (preview — detailed later)

- **Application**: CRD describing *what* to deploy (Git repo, path, target revision) and *where* (destination cluster/namespace).
- **AppProject**: Logical grouping of Applications with RBAC boundaries (which repos, clusters, resource kinds are allowed).
- **Sync**: The act of applying the Git-defined manifests to the cluster.
- **Sync Policy**: Manual vs. Automated (with optional `prune` and `selfHeal`).
- **Health Status**: Whether the deployed resource is actually working (e.g., Deployment replicas ready).

