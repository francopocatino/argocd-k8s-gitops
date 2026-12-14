# argocd-k8s-gitops

A personal page served by nginx on Kubernetes, deployed by Argo CD from this repo in three ways: plain manifests, Kustomize and Helm.

| Folder | Argo CD app and namespace | Service |
|---|---|---|
| `plain/` | `profile-plain` | `profile` |
| `kustomize/overlays/dev/` | `profile-dev` | `profile` |
| `kustomize/overlays/prod/` | `profile-prod` | `profile` |
| `helm/profile/` | `profile-helm` | `profile-helm` |

`argocd/` has one Argo CD `Application` per folder. Each one syncs on its own, deletes what you remove from Git and reverts manual changes in the cluster.

## Run it

You need Docker, minikube, kubectl and Helm.

```bash
minikube start
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --namespace argocd --create-namespace --version 10.19.1
kubectl apply -f argocd/
```

Open a page at http://localhost:8081:

```bash
kubectl -n profile-helm port-forward svc/profile-helm 8081:80
```

Open the Argo CD UI at https://localhost:8080 with user `admin`:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

## Change something

Edit, commit and push. Argo CD checks the repo every three minutes, or right away if you click Refresh. A page change can take another minute to show up.

- Helm: `name`, `message`, `color` and `replicaCount` in `helm/profile/values.yaml`.
- Kustomize: `index.html` and the replica count in each overlay.
- Plain: the page in `plain/configmap.yaml`, replicas in `plain/deployment.yaml`.

## Fork it

Put your GitHub user and name everywhere, then push:

```bash
git grep -l francopocatino -- ':!README.md' | xargs sed -i '' 's/francopocatino/YOUR_GITHUB_USER/g'
git grep -l "Franco Pocatino" -- ':!README.md' | xargs sed -i '' 's/Franco Pocatino/Your Name/g'
```

On Linux, use `sed -i` instead of `sed -i ''`.
