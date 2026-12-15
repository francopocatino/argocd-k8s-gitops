# argocd-k8s-gitops

A personal page served by nginx on Kubernetes, deployed by Argo CD from this repo with plain manifests, Kustomize and Helm.

| Source | Argo CD app and namespace | Service |
|---|---|---|
| `plain/` | `profile-plain` | `profile` |
| `kustomize/overlays/dev/` | `profile-dev` | `profile` |
| `kustomize/overlays/prod/` | `profile-prod` | `profile` |
| `helm/profile/` + `values-dev.yaml` | `profile-helm-dev` | `profile-helm-dev` |
| `helm/profile/` + `values-prod.yaml` | `profile-helm-prod` | `profile-helm-prod` |

`argocd/root.yaml` is the only thing you apply by hand. It syncs `argocd/apps/`:

- `argo-rollouts.yaml` installs the Argo Rollouts controller from its Helm chart.
- `plain.yaml` is a single Application for `plain/`.
- `kustomize.yaml` is an ApplicationSet that creates one app per folder in `kustomize/overlays/`.
- `helm.yaml` is an ApplicationSet that creates one app per environment, each with its own values file.

Every app syncs on its own, deletes what you remove from Git and reverts manual changes in the cluster.

The Helm chart runs the page as an Argo Rollout, scaled by a HorizontalPodAutoscaler and protected by a PodDisruptionBudget. In prod, a new version gets half the pods and waits for you to promote it.

## Run it

You need Docker, minikube, kubectl and Helm.

```bash
minikube start --addons=metrics-server
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --namespace argocd --create-namespace --version 10.19.1
kubectl apply -f argocd/root.yaml
```

Open the Argo CD UI at https://localhost:8080 with user `admin`:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

Open a page at http://localhost:8081:

```bash
kubectl -n profile-helm-prod port-forward svc/profile-helm-prod 8081:80
```

## Change something

Edit, commit and push. Argo CD checks the repo every three minutes, or right away if you click Refresh.

- Helm: `name` and `message` in `helm/profile/values.yaml`; color, replicas and canary steps in `values-dev.yaml` and `values-prod.yaml`.
- Kustomize: `index.html` and the replica count in each overlay. A new folder in `kustomize/overlays/` becomes a new app.
- Plain: the page in `plain/configmap.yaml`, replicas in `plain/deployment.yaml`.

### Canary

Change `color` in `helm/profile/values-prod.yaml` and push. The Rollout moves half the pods to the new version and pauses. Ask the Service a few times and you get both colors:

```bash
kubectl -n profile-helm-prod run curl --rm -i --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8 9 10; do curl -s profile-helm-prod | grep -o "background: #[0-9a-f]*"; done'
```

To promote it, open `profile-helm-prod` in the Argo CD UI, click the Rollout and run the Resume action. A port-forward sticks to a single pod, so the browser shows only one color.

### Autoscaling

Put load on prod and watch the HorizontalPodAutoscaler add pods:

```bash
kubectl -n profile-helm-prod run load --restart=Never --image=busybox -- \
  sh -c 'while true; do wget -qO- profile-helm-prod > /dev/null; done'
kubectl -n profile-helm-prod get hpa -w
kubectl -n profile-helm-prod delete pod load
```

## Fork it

Put your GitHub user and name everywhere, then push:

```bash
git grep -l francopocatino -- ':!README.md' | xargs sed -i '' 's/francopocatino/YOUR_GITHUB_USER/g'
git grep -l "Franco Pocatino" -- ':!README.md' | xargs sed -i '' 's/Franco Pocatino/Your Name/g'
```

On Linux, use `sed -i` instead of `sed -i ''`.
