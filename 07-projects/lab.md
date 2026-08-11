# Lab — Implement & Test Argo CD Projects

**Goal:** Progressively build up project restrictions — starting from a wide-open project, then locking down source repos, destinations, and resource kinds — and prove each guardrail with a passing and a failing test case. Finish with a realistic, fully-restricted project and project-scoped RBAC.

## Prerequisites

* Argo CD installed and reachable (`argocd login ...`) — see [01-install](../01-install/README.md).
* `kubectl` access to the cluster running Argo CD.

All manifests referenced below live in [examples/](examples/).

---

## Part 1 — Baseline: wide-open projects

```sh
kubectl apply -f 07-projects/examples/teama-teamb-open-projects.yaml
argocd proj list
argocd proj get teama
```

Note that `teama`/`teamb` allow `sourceRepos: '*'`, `destinations: '*'/'*'`, and whitelist all cluster/namespace resource kinds — i.e., no real segregation yet. This is the "default project"-equivalent starting point most teams begin with.

Assign an app to a project explicitly:
```sh
kubectl apply -f 07-projects/examples/application-using-demo-project.yaml
argocd app get guestbook
```

**Discussion:** with `teama`/`teamb` this wide open, what stops `guestbook` from being repointed at any repo or any namespace? Nothing — that's the problem Parts 2–4 fix.

## Part 2 — Restrict source repos

```sh
kubectl apply -f 07-projects/examples/restrict-source-repo.yaml
argocd proj get specific-src-repo-prj
```

Only `https://github.com/mabusaa/argocd-example-apps.git` is permitted. Test it:
```sh
kubectl apply -f 07-projects/examples/payments-api-bad-repo.yaml   # edit spec.project to specific-src-repo-prj first
argocd app get payments-api-bad-repo
```
Expected: a permission error. Since `specific-src-repo-prj` also only allows the `ns-1` destination namespace, and `payments-api-bad-repo` targets `payments-dev`, Argo CD may report the destination violation, the repo violation, or both — either way the app is rejected. To isolate just the repo check, also edit `spec.destination.namespace` to `ns-1` before applying.

## Part 3 — Restrict destinations

```sh
kubectl apply -f 07-projects/examples/restrict-destination.yaml
argocd proj get specific-dest-prj
```

Only `https://kubernetes.default.svc` / `ns-1` is permitted. Test it:
```sh
kubectl apply -f 07-projects/examples/payments-api-bad-namespace.yaml   # edit spec.project to specific-dest-prj first
argocd app get payments-api-bad-namespace
```
Expected: a permission error — `kube-system` isn't an allowed destination namespace. (This app's repo is already this repo's own URL, which `specific-dest-prj` allows via `sourceRepos: '*'`, so this cleanly isolates the destination check.)

## Part 4 — Restrict resource kinds

**Cluster-scoped resources** — only `Namespace` may be created cluster-wide:
```sh
kubectl apply -f 07-projects/examples/restrict-cluster-resource-whitelist.yaml
argocd proj get allow-only-ns-res-prj
```

**Namespaced resources (allow-list)** — only `Deployment` may be created in-namespace:
```sh
kubectl apply -f 07-projects/examples/restrict-namespace-resource-whitelist.yaml
argocd proj get project-4
```

**Namespaced resources (deny-list)** — everything allowed except `NetworkPolicy`:
```sh
kubectl apply -f 07-projects/examples/restrict-namespace-resource-blacklist.yaml
argocd proj get bl-ns-res-prj
```

**Discussion:** whitelist vs. blacklist — a whitelist is safer by default (deny anything not explicitly listed) but requires more upkeep as apps need new resource kinds; a blacklist is more permissive but only good for blocking a small number of known-risky kinds.

## Part 5 — Put it all together: a realistic project

```sh
kubectl apply -f 07-projects/examples/team-payments-project.yaml
argocd proj get team-payments
```

`team-payments` combines everything from Parts 2–4 in one project: restricted `sourceRepos`, a `payments-*` namespace glob, a cluster-resource whitelist, a namespace-resource blacklist, and two RBAC roles (`read-only`, `deployer`).

Deploy the valid app:
```sh
kubectl apply -f 07-projects/examples/payments-api-application.yaml
argocd app sync payments-api
kubectl get all -n payments-dev
```

Re-run the two negative tests against this project (repo & namespace restrictions both apply here too):
```sh
kubectl apply -f 07-projects/examples/payments-api-bad-repo.yaml
kubectl apply -f 07-projects/examples/payments-api-bad-namespace.yaml
argocd app get payments-api-bad-repo
argocd app get payments-api-bad-namespace
```
Both should fail with permission errors. Clean up:
```sh
kubectl delete -f 07-projects/examples/payments-api-bad-repo.yaml
kubectl delete -f 07-projects/examples/payments-api-bad-namespace.yaml
```

## Part 6 — Project-scoped RBAC (optional, requires SSO/local users)

1. Ensure `argocd-rbac-cm` references the project roles (via SSO group claims matching `AppProject.spec.roles[].groups`, or local policy rules).
2. Generate a project-scoped token for CI use (no full admin credentials needed):
   ```sh
   argocd proj role create-token team-payments deployer
   ```
3. Use the returned JWT with `argocd login --sso` or as a Bearer token in API calls, then confirm it can only `get`/`sync` apps inside `team-payments` — not apps in other projects.

## Part 7 — Cleanup

```sh
argocd app delete guestbook payments-api --cascade
kubectl delete -f 07-projects/examples/teama-teamb-open-projects.yaml
kubectl delete -f 07-projects/examples/restrict-source-repo.yaml
kubectl delete -f 07-projects/examples/restrict-destination.yaml
kubectl delete -f 07-projects/examples/restrict-cluster-resource-whitelist.yaml
kubectl delete -f 07-projects/examples/restrict-namespace-resource-whitelist.yaml
kubectl delete -f 07-projects/examples/restrict-namespace-resource-blacklist.yaml
kubectl delete -f 07-projects/examples/team-payments-project.yaml
```

## Checkpoint questions

* What happens to an `Application` already running when you tighten its project's `destinations` list to exclude its current namespace?
* Why is `namespaceResourceBlacklist` (deny-list) sometimes preferable to `namespaceResourceWhitelist` (allow-list), and vice versa?
* How would you give a team read-only visibility into their apps without letting them trigger a sync?
* If two projects both allow `sourceRepos: '*'`, what real segregation benefit remains? (Hint: think about destinations and resource whitelists, not just repos.)
* Why must `clusterResourceWhitelist`/`clusterResourceBlacklist` be considered separately from `namespaceResourceWhitelist`/`namespaceResourceBlacklist`?
