# App of Apps — Managing Many Apps Using One App

* Managing ArgoCD Apps manually using `kubectl`/`argocd app create` one-by-one doesn't scale — this is solved with the **App of Apps** pattern.
* **App of Apps:** create one root ArgoCD `Application` whose only job is to manage *other* `Application` resources (the "child apps"). The root app is synced like any other app, and Argo CD then creates/updates/deletes the child `Application` CRs it finds.
* You can structure App of Apps in a couple of ways:
   * **Directory-based root app** — tracks a Git directory containing one YAML manifest per child `Application`, with recursion enabled so any new file added is picked up automatically.
   * **Helm-based root app** — tracks a Helm chart whose templates render child `Application` manifests. Adding a new app means adding a new template (or a new entry in `values.yaml` if templated), then letting Argo CD sync the chart.
   * (Not covered in these examples, but worth knowing) **`ApplicationSet`** — a generator-driven alternative that creates `Application` resources dynamically from a list, Git directories, clusters, or pull requests, without needing a manually maintained root app.

## Why use App of Apps

| Problem | How App of Apps helps |
|---|---|
| Bootstrapping dozens of apps into a new cluster manually | One `kubectl apply` of the root app deploys everything it manages |
| No single view of "all apps for this team/environment" | The root app's resource tree in the UI shows every child `Application` and its status |
| Promoting a whole environment (dev → stage → prod) | Point the root app at a different branch/folder; all child apps come along |
| Inconsistent onboarding of new microservices | Adding a new child app = adding one file/template to Git, following the existing pattern |

## Examples in this directory

| Path | Pattern | Notes |
|---|---|---|
| [root-app-directory.yaml](root-app-directory.yaml) | Directory-based root app | Points at [directory-of-apps/](directory-of-apps/) |
| [directory-of-apps/](directory-of-apps/) | Child `Application` manifests | [java-app.yaml](directory-of-apps/java-app.yaml), [petclinic-app.yaml](directory-of-apps/petclinic-app.yaml) |
| [root-app-helm.yaml](root-app-helm.yaml) | Helm-based root app | Points at [helm/apps-chart/](helm/apps-chart/) |
| [helm/apps-chart/](helm/apps-chart/) | Helm chart of child `Application` manifests | Templates in [helm/apps-chart/templates/](helm/apps-chart/templates/) |

### 1. Directory-based root app

The root app (`root-app-directory.yaml`) targets `05-app-of-apps/directory-of-apps`, a folder containing one plain YAML file per child `Application` ([java-app.yaml](directory-of-apps/java-app.yaml), [petclinic-app.yaml](directory-of-apps/petclinic-app.yaml)). Each child app in turn points at a real workload path under `04-applications/directory-of-files/...`.

```sh
kubectl apply -f root-app-directory.yaml
argocd app get root-app-directory
argocd app list   # java-app & petclinic should now appear as separate Applications
```

To add a new app: drop a new `Application` YAML file into `directory-of-apps/`, commit & push — the root app picks it up on its next sync.

> **Important:** if you nest child manifests in sub-folders, you must set `source.directory.recurse: true` on the root app, otherwise Argo CD only reads files directly in the target path (not subdirectories).

### 2. Helm-based root app

The root app (`root-app-helm.yaml`) targets `05-app-of-apps/helm/apps-chart`, a Helm chart whose templates ([java-app.yaml](helm/apps-chart/templates/java-app.yaml), [petclinic.yaml](helm/apps-chart/templates/petclinic.yaml)) each render one child `Application`.

```sh
kubectl apply -f root-app-helm.yaml
argocd app get root-app-helm
```

To add a new app: add a new template file under `helm/apps-chart/templates/` (or, better, template the existing files off a `values.yaml` list so new apps only require a values entry — see **Suggested improvement** below).

## Key spec fields used by the root apps

* **`syncPolicy.automated.allowEmpty: true`** — allows the root app to sync even if it currently has zero child manifests (useful when bootstrapping).
* **`syncOptions: [allowEmpty=true, CreateNamespace=true]`** — mirrors the above at the sync-operation level and auto-creates target namespaces for child apps.
* **`ignoreDifferences`** on `kind: Application` / `jsonPointers: [/status]`** — prevents the root app from being marked `OutOfSync` purely because a child `Application`'s `.status` subresource changes (status is written by Argo CD itself, not by Git).
* **`finalizers: [resources-finalizer.argocd.argoproj.io/background]`** — ensures that deleting the root `Application` also cascades and deletes the child apps (and, in turn, their deployed resources) in the background, instead of leaving orphaned resources behind.

## Suggested improvements / things to watch for in these examples

* `helm/apps-chart/templates/*.yaml` are currently static (no `{{ .Values }}` templating) — functionally fine as a demo, but the main benefit of the Helm-based pattern (templating a list of apps from `values.yaml`) isn't yet illustrated. Consider refactoring to loop over a `values.yaml` list, e.g.:
  ```yaml
  {{- range .Values.applications }}
  ---
  apiVersion: argoproj.io/v1alpha1
  kind: Application
  metadata:
    name: {{ .name }}
    namespace: argocd
  spec:
    project: default
    destination:
      namespace: {{ .namespace }}
      server: "https://kubernetes.default.svc"
    source:
      path: {{ .path }}
      repoURL: "https://github.com/nareshwart/argo-cd.git"
      targetRevision: main
    syncPolicy:
      syncOptions:
        - CreateNamespace=true
  {{- end }}
  ```
* `helm/apps-chart/Chart.yaml` has a `descriptions` key — the correct Helm field name is singular `description`.
* `helm/README.md` is currently empty — should at least summarize the pattern shown here (or link back to this README).
* Neither root app sets `source.directory.recurse`; harmless today since `directory-of-apps/` is flat, but worth adding proactively if you expect nested folders later.
* Both root apps use `project: default` and destination `namespace: argocd` — fine for training, but in a real multi-team setup you'd typically scope the root app (and its children) to a dedicated `AppProject` instead of `default`.
