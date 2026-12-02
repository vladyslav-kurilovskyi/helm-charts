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

## Release flow

The `release` workflow runs on two triggers:

- an `app-released` event from
  [nextjs-version-app](https://github.com/vladyslav-kurilovskyi/nextjs-version-app) with a new app
  version, which it writes to `appVersion`;
- a push to `main` that changes `charts/**`, which keeps `appVersion` as is.

In both cases it bumps the patch `version` in `Chart.yaml`, commits as `github-actions[bot]`
(`chore(release): nextjs-version-app X.Y.Z [skip ci]`), pushes the chart to
`oci://ghcr.io/vladyslav-kurilovskyi/charts`, tags the commit `nextjs-version-app-X.Y.Z`, and sends a
`chart-released` event to [infra](https://github.com/vladyslav-kurilovskyi/infra), where Argo CD
deploys it to namespace `dev`.

Do not edit `version` by hand. A version that is not tagged yet was left by a failed run; the next
run releases it instead of bumping again. A published version is never pushed twice.

The event to `infra` needs the repository secret `GITOPS_TOKEN`: a fine-grained token with
`Contents: Read and write` on `helm-charts` and `infra`. Everything else uses the built-in
`GITHUB_TOKEN`.

## Related repos

- [nextjs-version-app](https://github.com/vladyslav-kurilovskyi/nextjs-version-app): the app and
  its container image.
- [infra](https://github.com/vladyslav-kurilovskyi/infra): Argo CD bootstrap and the manifest that
  pins the version of this chart running in namespace `dev`.
