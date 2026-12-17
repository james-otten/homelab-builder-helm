# homelab-builder-helm

Unofficial helm chart for the [HLBuilder](https://github.com/Butterski/homelab-builder) application.

## Downloading the Chart
The charts are hosted at https://homelab-builder-helm.jamesotten.com. You can add the Helm repo with:
```
helm repo add homelab-builder https://homelab-builder-helm.jamesotten.com
```

## Docs

See [README.md](./charts/homelab-builder/README.md)

## Development

Pull requests are linted and installed on a kind cluster with [chart-testing](https://github.com/helm/chart-testing), once for each file in [charts/homelab-builder/ci](./charts/homelab-builder/ci). Bump `version` in `Chart.yaml` with every chart change, the lint fails otherwise.

Merging to `main` publishes the chart with [chart-releaser](https://github.com/helm/chart-releaser-action) to the `gh-pages` branch, which serves the Helm repo. That needs, once:

- a `gh-pages` branch containing a `CNAME` file with the repo's hostname, with GitHub Pages enabled for it
- a `GH_TOKEN` repository secret that can push to the repo

The chart README is generated from `values.yaml` and `README.md.gotmpl` with `make doc`; regenerate it after changing either.
