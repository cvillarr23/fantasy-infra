# fantasy-infra

The Helm chart that installs the fantasy platform on Kubernetes: the core API and job launcher, the KEDA-scaled browser worker, the web UI behind oauth2-proxy, and the Postgres/TimescaleDB, Redis and RabbitMQ stores they share. It also ships the job catalog, Grafana dashboards and alert rules.

This project is unofficial and not affiliated with ESPN or Disney. Read the [disclaimer and scope](https://github.com/cvillarr23/fantasy-project/blob/main/DISCLAIMER.md).

## Where it fits

```mermaid
flowchart LR
    ci[Service repo CI] -->|images| reg[(ghcr.io)]
    reg --> chart["fantasy-infra<br/>Helm chart"]
    values[/Your values file/] --> chart
    chart -->|helm install| k8s[Kubernetes namespace]
    k8s --> svc["core-pipeline, web-ui,<br/>browser-worker, launcher"]
    k8s --> stores[("Postgres, Redis, RabbitMQ")]
```

The chart installs images from [fantasy-core-pipeline](https://github.com/cvillarr23/fantasy-core-pipeline), [fantasy-browser-worker](https://github.com/cvillarr23/fantasy-browser-worker) and [fantasy-web-ui](https://github.com/cvillarr23/fantasy-web-ui). See the [architecture overview](https://github.com/cvillarr23/fantasy-project/blob/main/docs/overview/architecture.md) for how the services work together.

## Quick start

You need Kubernetes 1.27 or later, [KEDA](https://keda.sh/docs/latest/deploy/), Helm 3, and the Secrets listed in the [chart README](charts/fantasy/README.md#secrets) created in the target namespace.

```bash
helm install fantasy oci://ghcr.io/cvillarr23/charts/fantasy \
  --namespace fantasy --create-namespace -f my-values.yaml
```

The defaults keep every write to ESPN off. The step-by-step guide is [Self-host on Kubernetes](https://github.com/cvillarr23/fantasy-project/blob/main/docs/installation/kubernetes.md).

## Configuration

Pass a values file with `-f`. These keys matter most:

| Key | Default | Purpose |
|---|---|---|
| `league.currentYear` | `"2026"` | The season you play |
| `league.dryRun` | `"true"` | Every bot dry-runs until you set it to `null` |
| `ingress.enabled`, `ingress.host` | off | An Ingress to oauth2-proxy |
| `images.<core\|worker\|webUi>.digest` | empty | Pin an image digest |
| `secrets.provider` | `existing` | `externalSecrets` fills the Secrets from `<secret-store>` |

`values.yaml` documents every key, and `values.schema.json` rejects unknown ones. The full list of Secrets and values is in the [chart README](charts/fantasy/README.md).

## Development

Run these from the repository root:

```bash
helm lint charts/fantasy -f charts/fantasy/values-production.yaml -f charts/fantasy/values-images.yaml
helm template fantasy charts/fantasy -n fantasy > /dev/null
python3 scripts/generate-schedules.py --check
python3 scripts/generate-launcher-alerts.py --check
python3 -m unittest discover tests
./tests/launcher_alerts/run.sh
```

`scripts/generate-schedules.py` rewrites the schedule inventory in `docs/schedules.md` from the job catalog, and `scripts/generate-launcher-alerts.py` rewrites the launcher alert rules. Omit `--check` to regenerate after you edit `charts/fantasy/files/catalog.yaml`. `tests/launcher_alerts/run.sh` needs Docker.

## Documentation

Read the [infrastructure docs](docs/index.md): deployment, networking, databases, secrets, schedules and runbooks.

## License

Code, configuration and documentation are licensed under the [MIT License](LICENSE). Third-party dependencies retain their own licenses.
