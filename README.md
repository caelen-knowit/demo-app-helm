# demo-app-helm

Helm chart for `demo-app`, intended to be pulled by the ArgoCD `cluster-fleet`
ApplicationSet.

## Layout

- `Chart.yaml` — chart metadata
- `values.yaml` — default configuration (placeholder `nginx` image; swap
  `image.repository`/`image.tag` for the real app image)
- `templates/` — Deployment, Service, Ingress (disabled by default),
  ServiceAccount, HorizontalPodAutoscaler (disabled by default)

## Local verification

```sh
helm lint .
helm template demo-app . | less
```

## ArgoCD

No `Application`/`ApplicationSet` manifest lives in this repo — the
`cluster-fleet` ApplicationSet (defined elsewhere) points its `source` at this
repo/path and generates one `Application` per target cluster, optionally
layering per-cluster `values` via `helm.valuesObject`/`valueFiles` in its
template.
