## Directory of YAML Files

Deploy plain Kubernetes manifests directly from a Git folder (no Helm/Kustomize) — Argo CD just applies every YAML file found at `source.path` (optionally recursing into subdirectories via `source.directory.recurse: true`).

See [create-argo-application.md](create-argo-application.md) for the CLI and declarative examples, using the sample apps in [java-app/](java-app/) and [petclinic/](petclinic/).
