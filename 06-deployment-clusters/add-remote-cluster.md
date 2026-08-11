# Add a Remote Cluster to Argo CD

## Pre-requisites

Ensure the target Kubernetes cluster is created & running, then obtain:
* Cluster CA data
* Bearer token for authentication
* Necessary authorization for the token used for authentication

## Configure the Target Cluster

### 1. Create a service account

```yaml
# sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: argocd-deployments
  namespace: kube-system
```
```sh
kubectl apply -f sa.yaml
```

### 2. Create a secret

Create a secret and reference the service account name via annotation:

```yaml
# argocd-deployments-token.yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-deployments-token
  namespace: kube-system
  annotations:
    kubernetes.io/service-account.name: argocd-deployments
type: kubernetes.io/service-account-token
```
```sh
kubectl apply -f argocd-deployments-token.yaml
```

### 3. Create a ClusterRole & ClusterRoleBinding

Grant the service account the privileges it needs:

```yaml
# token-authorization.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: argocd-deployments-cr
rules:
  - apiGroups:
      - '*'
    resources:
      - '*'
    verbs:
      - '*'
  - nonResourceURLs:
      - '*'
    verbs:
      - '*'
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: argocd-deployments-cr-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: argocd-deployments-cr
subjects:
  - kind: ServiceAccount
    name: argocd-deployments
    namespace: kube-system
```
```sh
kubectl apply -f token-authorization.yaml
```

> **Note:** Granting `'*'`/`'*'` (cluster-admin-equivalent) is shown here for simplicity. In production, scope the `ClusterRole` rules down to only the API groups/resources Argo CD actually needs to manage in that cluster.

### 4. Extract the required values from the secret

```sh
# CA cert (base64)
kubectl -n kube-system get secret/argocd-deployments-token -o jsonpath='{.data.ca\.crt}'; echo
```
```sh
# bearer token
kubectl -n kube-system get secret/argocd-deployments-token -o jsonpath='{.data.token}' | base64 -d
```
```sh
# namespace
kubectl -n kube-system get secret/argocd-deployments-token -o jsonpath='{.data.namespace}' | base64 -d; echo
```

## Register the Target Cluster with Argo CD (Declarative YAML)

> Run this against the cluster where Argo CD is installed, with `kubectl` access to it.

```yaml
# stag-cluster.yaml
apiVersion: v1
kind: Secret
metadata:
  name: stag-cluster
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
stringData:
  name: stag-cluster
  server: https://<TARGET_CLUSTER_API_SERVER>:6443
  config: |
    {
      "bearerToken": "<BEARER_TOKEN_FROM_STEP_4>",
      "tlsClientConfig": {
        "insecure": false,
        "caData": "<BASE64_CA_DATA_FROM_STEP_4>"
      }
    }
```
```sh
kubectl apply -f stag-cluster.yaml
```

## Validate

```sh
argocd cluster list
```
```
SERVER                          NAME          VERSION  STATUS   MESSAGE                                                  PROJECT
https://10.128.0.7:6443         stag-cluster           Unknown
https://kubernetes.default.svc  in-cluster             Unknown  Cluster has no applications and is not being monitored.
```

