Flux GitOps monorepo scaffold

This repository is a scaffold for a Flux v2 GitOps setup. It contains:

- `flux-system/` - Flux toolkit manifests (GitRepository + Kustomizations) that point Flux at the rest of the repo.
- `infrastructure/` - infra manifests including HelmRelease for ingress-nginx and Image Automation resources.
- `apps/` - application manifests for `backend` and `frontend` with `base` and `overlays` for `acc` and `prod`.

Notes:
- Replace the placeholder `spec.url` in `flux-system/gitrepo.yaml` with your repo git URL.
- Bootstrap Flux in your cluster (see Flux docs). After Flux is running it will apply the Kustomizations.
