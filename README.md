# slurm-web-chart

Helm chart for [Slurm-web](https://slurm-web.com/), connected to an existing slurmrestd.

## Install

```bash
helm install slurm-web https://github.com/heigvd-software-engineering/slurm-web-chart/releases/download/v<version>/slurm-web-<version>.tgz -n <namespace> -f values.yaml
```

## Release

Set `version` in `slurm-web/Chart.yaml`, commit, then:

```bash
git tag v<version>
git push origin v<version>
```
