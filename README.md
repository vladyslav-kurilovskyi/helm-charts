# helm-charts

Helm chart for the nextjs-version-app image. The chart passes its own name and version to the
container as `HELM_CHART_NAME` and `HELM_CHART_VERSION`, so `/api/version` reports which chart
release is running.

## Install

```bash
helm install web oci://ghcr.io/vladyslav-kurilovskyi/charts/nextjs-version-app \
  --version 0.0.1 -n dev --create-namespace
kubectl -n dev port-forward svc/web-nextjs-version-app 8080:80
curl http://127.0.0.1:8080/api/version
```

## Values

| Key | Default | Notes |
|-----|---------|-------|
| `image.repository` | `ghcr.io/vladyslav-kurilovskyi/nextjs-version-app` | |
| `image.tag` | `""` | empty means the chart `appVersion` |
| `replicaCount` | `1` | |
| `service.type` / `service.port` | `ClusterIP` / `80` | targets container port 3000 |
| `ingress.enabled` | `false` | |
| `ingress.className` | `""` | empty means the cluster default class |
| `ingress.host` | `""` | empty matches all hosts |
| `ingress.path` | `/` | `Prefix` match |

`values.schema.json` rejects unknown keys, so typos fail at install time.

## Local checks

```bash
helm lint charts/nextjs-version-app
helm template web charts/nextjs-version-app
```

## Releases

Push a tag `nextjs-version-app-X.Y.Z` where `X.Y.Z` equals `version` in `Chart.yaml`. The release
workflow packages the chart and pushes it to `oci://ghcr.io/vladyslav-kurilovskyi/charts`. It
fails on a tag that does not match the chart version and never overwrites a published version,
so every change needs a new chart version.

## Related repos

- [nextjs-version-app](https://github.com/vladyslav-kurilovskyi/nextjs-version-app): the app and
  its container image.
- [infra](https://github.com/vladyslav-kurilovskyi/infra): Terraform that deploys version `0.0.1`
  of this chart to namespace `dev` on a local k3s cluster.
