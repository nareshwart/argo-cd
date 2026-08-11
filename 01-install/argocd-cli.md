## ArogCD CLI 

#### You can interact with Argo CD via 
* CLI 
* WEB UI
* Rest/gRPC API 

#### CLI is useful when you need to interact with ArgoCD in CI Pipelines 

## ArogCD CLI - Commands 

#### You can manage everything using CLI
* Manage Applications 
* Manage Repos 
* Maanage Clusters 
* Admin tasks 
* Manage Projects 
* etc...


## Install ArgoCD CLI 

#### Install Argo CD CLI on your machine.
#### Follow official docs for your preferred platform (linux or mac or  windows)
* https://argo-cd.readthedocs.io/en/stable/cli_installation/
#### Expose Argo CD Server whether using NodePort or port forward or ingress or load balancer service.

## ArgoCD CLI - Login 

#### You need to login to ArogCD Server before using any command 
```sh
argocd login <ArgoCD_Server_IP:PORT>/<URL>
```

#### After successful login you can try using commands 
```sh
argocd cluster list 
```

## Useful ArgoCD CLI Commands

### Application Management
```sh
argocd app list                                  # list all applications
argocd app get <app-name>                        # show app details, sync/health status
argocd app create <app-name> --repo <repo-url> --path <path> --dest-server <cluster> --dest-namespace <ns>
argocd app sync <app-name>                        # trigger a sync
argocd app sync <app-name> --prune                # sync and remove resources no longer in git
argocd app diff <app-name>                        # show diff between live & desired state
argocd app history <app-name>                     # show sync/deployment history
argocd app rollback <app-name> <revision-id>       # rollback to a previous revision
argocd app set <app-name> --sync-policy automated --self-heal --auto-prune
argocd app unset <app-name> --sync-policy          # revert to manual sync
argocd app delete <app-name>                       # delete an application
argocd app wait <app-name>                         # wait until app is Synced & Healthy
argocd app manifests <app-name>                    # print rendered manifests
argocd app logs <app-name>                         # tail logs of app's pods
argocd app resources <app-name>                    # list managed k8s resources
```

### Repository Management
```sh
argocd repo list                                   # list registered repos
argocd repo add <repo-url>                         # add a public repo
argocd repo add <repo-url> --username <u> --password <p>   # add a private HTTPS repo
argocd repo add <repo-url> --ssh-private-key-path ~/.ssh/id_rsa   # add via SSH
argocd repo rm <repo-url>                          # remove a registered repo
```

### Cluster Management
```sh
argocd cluster list                                # list registered clusters
argocd cluster add <kube-context-name>             # register a cluster using local kubeconfig context
argocd cluster get <cluster-server-url>             # show cluster details
argocd cluster rm <cluster-server-url>              # remove a registered cluster
```

### Project Management
```sh
argocd proj list                                   # list projects
argocd proj get <project-name>                     # show project details
argocd proj create <project-name>                   # create a new project
argocd proj add-source <project-name> <repo-url>    # allow a repo in the project
argocd proj add-destination <project-name> <server> <namespace>  # allow a destination
argocd proj delete <project-name>                   # delete a project
```

### Account & Auth
```sh
argocd account list                                 # list local accounts
argocd account update-password                      # change current user's password
argocd account generate-token --account <name>       # generate an API token (useful for CI pipelines)
argocd logout <server>                               # log out of a server context
```

### Admin & Troubleshooting
```sh
argocd admin app get <app-name> -o yaml              # inspect app resource as yaml (offline, no server needed)
argocd admin initial-password -n argocd              # fetch the initial admin password
argocd version                                       # show client & server version
argocd context                                       # list/switch between logged-in argocd contexts
argocd context <server>                               # switch active context
```

> **Tip:** Add `-o json` or `-o yaml` to most `get`/`list` commands for scripting in CI pipelines.

