# Install Argo CD

> **Prereq:** An EKS/kubernetes cluster must already exist and your `kubectl` context must point to it.

## Prerequisites check

```bash
kubectl version --client
kubectl get nodes
helm version
```

## Install Argo CD — Method A: Plain manifests (recommended for learning internals)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Watch components come up
```bash
kubectl get pods -n argocd -w
```

Expected pods: `argocd-server`, `argocd-repo-server`, `argocd-application-controller`, `argocd-dex-server`, `argocd-redis`, `argocd-applicationset-controller`, `argocd-notifications-controller`.

## Install Argo CD — Method B: Helm (alternative, show but don't have to run both)

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  --set server.service.type=ClusterIP
```

**Discussion:** Helm install gives you a single `values.yaml` to manage HA, ingress, resource limits, IRSA annotations — preferred for production/repeatable installs.

## Expose the Argo CD UI (NodePort)

Edit the `argocd-server` Service to use `NodePort` so it's reachable directly on each EKS worker node's IP:

```bash
kubectl edit svc argocd-server -n argocd
```

Change `spec.type` from `ClusterIP` to `NodePort`, then save & exit. Or patch it directly:
```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
```

Get the assigned NodePort (for the `https`/443 target port):
```bash
kubectl get svc argocd-server -n argocd -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}'; echo
```

Get a worker node's public/external IP (ensure the node's security group allows inbound access on the NodePort range, e.g. 30000-32767, from your IP):
```bash
kubectl get nodes -o wide
# or, for the public IP specifically:
aws ec2 describe-instances \
  --filters "Name=tag:eks:cluster-name,Values=<your-cluster-name>" "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].PublicIpAddress' --output table
```

Browse to `https://<node-public-ip>:<node-port>`.

> **Note:** If your worker nodes only have private IPs (common for production-style clusters), use a bastion/VPN, or fall back to `kubectl port-forward svc/argocd-server -n argocd 8080:443` for this training session, or expose via an AWS Load Balancer + Ingress instead.

## Retrieve the initial admin password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Login via UI with `admin` / (password above).

## Install & log in via CLI

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64   # Amazon Linux
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

argocd login <node-public-ip>:<node-port> --username admin --password <PASSWORD_FROM_ABOVE> --insecure
argocd account list
```

## Change the admin password (best practice)

```bash
argocd account update-password
```

## Verify

```bash
argocd version
kubectl get all -n argocd
```