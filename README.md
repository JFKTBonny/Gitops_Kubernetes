# Gitops_Kubernetes

A small Flask app deployed to Kubernetes with Helm and Kustomize, plus notes on GitOps with Argo CD and Flux.

## Repo map

| Path | Contents |
|---|---|
| [`app/`](app) | Flask app and its Dockerfile |
| [`Helm/`](Helm) | Helm chart for the app |
| [`Kustomize/`](Kustomize) | Kustomize base, with development and staging overlays |
| [`Argo-CD/`](Argo-CD) | Ingress for the Argo CD UI, plus two optional ways to deploy the apps: [app of apps or ApplicationSet](docs/argo-cd/app-patterns.txt) |
| [`docs/`](docs/README.md) | Notes and command references for GitOps, Argo CD, Flux, Helm and Kustomize |
| [`.github/workflows/`](.github/workflows) | CI: builds the image and publishes it to GHCR from `main` |

## The app

| Route | Response |
|---|---|
| `/` | `Hello, World!` |
| `/name/<name>` | `Hello, <name>` |
| `/datetime` | Current date and time |

Run it locally with Docker, then open http://localhost:8080:

```sh
docker build . -f app/Dockerfile -t gitops-k8s-app
docker run --rm -p 8080:80 gitops-k8s-app
```

## Deploy to Kubernetes

Run these from the repo root. The image `ghcr.io/jfktbonny/gitops-k8s-app` must be published and public first.

### With GitOps

Argo CD or Flux deploys what is on `main` and keeps the cluster in sync with it. Use only one of them:

- **Argo CD:** [install it](docs/argo-cd/installation.txt), then choose [app of apps or ApplicationSet](docs/argo-cd/app-patterns.txt).
- **Flux:** follow the [installation guide](docs/flux/installation.txt), which also deploys this repo.

### By hand

With Helm:

```sh
helm upgrade --install gitops-k8s-deployments-helm ./Helm -n gitops-kubernetes --create-namespace
kubectl port-forward -n gitops-kubernetes svc/gitops-k8s-deployments-helm 8080:80
```

With Kustomize (development overlay):

```sh
kubectl create namespace gitops-k8s-kustomize-dev
kubectl apply -k Kustomize/overlays/development
kubectl port-forward -n gitops-k8s-kustomize-dev svc/gitops-k8s-kustomize 8080:80
```

Then open http://localhost:8080.

## Releasing a new version

1. Set the new version in both `appVersion` in `Helm/Chart.yaml` and `newTag` in `Kustomize/base/kustomization.yaml`.
2. Merge to `main`. CI publishes the image with that tag, and never overwrites an existing one.

If Argo CD or Flux syncs before CI finishes, pods show `ImagePullBackOff` until the image is published, then recover on their own.
