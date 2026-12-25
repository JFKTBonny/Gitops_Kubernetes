# Gitops_Kubernetes

A small Flask app deployed to Kubernetes with Helm and Kustomize, plus notes on GitOps with Argo CD and Flux.

## Repo map

| Path | Contents |
|---|---|
| [`app/`](app) | Flask app and its Dockerfile |
| [`Helm/`](Helm) | Helm chart for the app |
| [`Kustomize/`](Kustomize) | Kustomize base, with development and staging overlays |
| [`Argo-CD/`](Argo-CD) | Ingress for the Argo CD UI |
| [`docs/`](docs/README.md) | Notes and command references for GitOps, Argo CD, Flux, Helm and Kustomize |
| [`.github/workflows/`](.github/workflows) | CI: builds the image and publishes it to GHCR from `main` |

## Quick start

Run these from the repo root. The image `ghcr.io/jfktbonny/gitops-k8s-app` must be published and public first.

With Helm:

```sh
helm upgrade --install gitops-k8s-deployments-helm ./Helm -n gitops-kubernetes --create-namespace
```

With Kustomize (development overlay):

```sh
kubectl create namespace gitops-k8s-kustomize-dev
kubectl apply -k Kustomize/overlays/development
```

## Releasing a new version

1. Set the new version in both `appVersion` in `Helm/Chart.yaml` and `newTag` in `Kustomize/base/kustomization.yaml`.
2. Merge to `main`. CI publishes the image with that tag, and never overwrites an existing one.

## Moved folders

| Old path | New path |
|---|---|
| `VCS/` | `app/` |
| `gitops-k8s-deployments-kustomize/` | `Kustomize/` |
| `Helm/gitops-k8s-deployments-helm/` | `Helm/` |
| Notes in the root, `Notes/`, `Argo-CD/`, `Helm/` and `Kustomize/` | `docs/` |
