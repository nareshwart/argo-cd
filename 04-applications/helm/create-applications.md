## Create ArgoCD Application 

### Using CLI 
---
#### Step1: login to ArgoCD using CLI 
```sh
## Assuming that you have already install ArgoCD CLI

argocd login <argocd-server-ip(url):port> --username <your-username> --password <your-pass>

# ex: argocd login 10.128.0.2:31738 --username admin --password mypassword
```
#### Step2: create application using Helm 

#### using CLI 
---
```sh 
argocd app create sampleapp --repo https://github.com/nareshwart/argo-cd.git --path 04-applications/helm/sampleapp --dest-server https://kubernetes.default.svc --revision main --release-name sampleapp --dest-namespace sampleapp --sync-option CreateNamespace=true
```
#### Using Declarative YAML 
---
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: sampleapp
  namespace: argocd
spec:
   destination:
     namespace: sampleapp
     server: "https://kubernetes.default.svc"
   project: default
   source:
     path: 04-applications/helm/sampleapp
     repoURL: "https://github.com/nareshwart/argo-cd.git"
     targetRevision: HEAD
     helm:
       releaseName: sampleapp
   syncPolicy:
     syncOptions:
       - CreateNamespace=true
```

#### Overriding Helm values

You can override chart values inline or via a values file instead of relying solely on the chart's defaults:
```yaml
     helm:
       releaseName: sampleapp
       values: |
         replicaCount: 2
         image:
           tag: latest
       # or reference a values file checked into the same path:
       # valueFiles:
       #   - values-prod.yaml
```