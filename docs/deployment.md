---
title: Deployment
description: Install and update the fantasy chart, supply deployment-specific values, and verify the images your workloads run.
sidebar_position: 2
---

Use this page to find what the chart ships, supply the values that identify your league and domain, and confirm that pods run the image digests you expect. For a first install, follow [Self-host on Kubernetes](/installation/kubernetes). The chart's keys and Secrets are in its [README](https://github.com/cvillarr23/fantasy-infra/blob/main/charts/fantasy/README.md).

```mermaid
flowchart LR
    CI[Service repo CI] -->|publishes latest| Registry[ghcr.io]
    Registry -->|digest of latest| Updater[Argo CD Image Updater<br/>optional]
    Updater -->|git write-back| Images[values-images.yaml]
    Values[/Your values file/] --> Chart[fantasy chart]
    Images --> Chart
    Chart -->|helm install, or a GitOps sync| Pods[Deployments and launched Jobs]
```

## What does the repository ship?

| Path | Purpose |
|---|---|
| `charts/fantasy/templates/` | The databases, API, UI, oauth2-proxy, job launcher, worker scaler, telemetry and Image Updater resources |
| `charts/fantasy/files/` | Files the chart ships verbatim: the job catalog, Grafana alerts and dashboards, and the Image Updater manifests |
| `charts/fantasy/values.yaml` | Self-host defaults. See the chart [README](https://github.com/cvillarr23/fantasy-infra/blob/main/charts/fantasy/README.md). |
| `charts/fantasy/values-production.yaml` | A complete example with External Secrets, ingress and telemetry turned on |
| `charts/fantasy/values-draft-day.yaml` | Draft-window overrides: more API resources, larger Postgres buffers and 50 connections, and one warm worker with no idle exit |
| `charts/fantasy/values-images.yaml` | Image digest pins. Only Image Updater writes it, and each write re-encodes the whole file. |

## How do I pin image versions?

Set `images.<core|worker|webUi>.digest` in your values file, or set `tag` to `latest@sha256:<digest>`. The chart renders both as `repository@digest` in every `image:` field, including the job launcher and the worker ScaledJob.

The launcher's `CORE_IMAGE` and `WORKER_IMAGE` come from the same values. It starts every pod it launches, including the draft listener and room connector, from those two images.

With `imageUpdater.enabled: true`, the chart installs Argo CD Image Updater into the `argocd` namespace. It resolves the digest of each `latest` image and commits it to `values-images.yaml`. To run one update cycle now, run `scripts/sync-images-now.sh`. It reads `ARGOCD_NS` (default `argocd`), `APP` (default `fantasy-infra`) and `WAIT_SECS` (default `120`), then waits for Argo CD to reconcile.

:::warning[Existing Jobs keep their image]
A catalog, image or ScaledJob template change affects future Jobs only. Inspect active Jobs separately: a healthy deployment doesn't prove every workload uses the new digest.
:::

## Supply private deployment values

Your league and sign-in settings live in your secret store, not in values files. With `secrets.provider: externalSecrets`, External Secrets Operator reads two paths and writes them to Kubernetes Secrets.

```mermaid
flowchart LR
    Store[(<secret-store>)] -->|fantasy/deployment| ESO[External Secrets Operator]
    Store -->|fantasy/oauth2-proxy-deployment| ESO
    ESO -->|league and team IDs| ESPN[espn-session-secrets]
    ESO -->|allow-list, redirect URL, cookie domain| OAuth[oauth2-proxy-deployment-config]
    ESPN -->|env| Jobs[API and launched Jobs]
    OAuth -->|env and mounted file| Proxy[oauth2-proxy]
```

| Store path | Properties | Kubernetes target |
|---|---|---|
| `<secret-store>/fantasy/deployment` | `ESPN_LEAGUE_ID`, `ESPN_TEAM_ID` (strings) | `espn-session-secrets`, beside the cookie keys |
| `<secret-store>/fantasy/oauth2-proxy-deployment` | `authenticated-emails-list` (one email per line), `redirect-url`, `cookie-domain` | `oauth2-proxy-deployment-config` |

The paths are the `secrets.externalSecrets.remoteKeys.deployment` and `.oauth2ProxyDeployment` values. Your ESPN cookies stay in the `espn` path, which holds `espn_s2` and `swid`.

Use `https://fantasy.<your-domain>/oauth2/callback` as the redirect URL and `fantasy.<your-domain>` as the cookie domain. Register the exact callback with Google, and keep the cookie domain, TLS route and DNS aligned. oauth2-proxy admits only the emails in the allow-list file. It has no `--email-domain` flag, so a whole domain is never admitted.

The `fantasy-league-config` ConfigMap holds `CURRENT_YEAR`, `SPORT_TYPE`, `AUTO_PUBLISH_IR_MOVES`, `ESPN_MARKET_WEIGHT`, `NEWS_BLUESKY_HANDLES` and, unless `league.dryRun` is `null`, `DRY_RUN`. `NEWS_BLUESKY_HANDLES` (`league.newsBlueskyHandles`) lists the Bluesky accounts whose posts core stores as display-only player news.

:::warning[Create both paths before the first sync]
Missing properties make the ExternalSecrets fail to reconcile, and new pods fail to start. Make sure your store's policy lets External Secrets Operator read both paths.
:::

After you change an ID or OAuth setting, wait for the Secret to reconcile, then restart the API and oauth2-proxy Deployments. Environment variables refresh only in new pods. Jobs that are already running keep their original environment, so let them finish before you change the league identity.

## How do I add the draft-day window?

Add `values-draft-day.yaml` after your own values file and before `values-images.yaml`:

```bash
helm upgrade fantasy oci://ghcr.io/cvillarr23/charts/fantasy -n <namespace> \
  -f my-values.yaml -f charts/fantasy/values-draft-day.yaml
```

With a GitOps tool, add the file to the Application's `helm.valueFiles` in the same position. Remove it after the window. Merging a change to the file alone applies nothing.

## How do I check a change before applying it?

1. Render the chart locally with your values:

   ```bash
   helm lint charts/fantasy -f my-values.yaml -f charts/fantasy/values-images.yaml
   helm template fantasy charts/fantasy -n <namespace> \
     -f my-values.yaml -f charts/fantasy/values-images.yaml > /tmp/fantasy.yaml
   ```

2. Review the rendered images, the launcher's `CORE_IMAGE` and `WORKER_IMAGE`, and any resource changes. Rendered output holds Secret references only. Keep live Secret values out of review logs.
3. Apply the change with `helm upgrade`, or let your GitOps tool sync it.

## How do I verify the running digest?

```bash
kubectl rollout status deployment/fantasy-core-pipeline -n <namespace>
kubectl rollout status deployment/fantasy-web-ui -n <namespace>
kubectl get pods -n <namespace> \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.name}{"="}{.imageID}{" "}{end}{"\n"}{end}'
```

With Argo CD, also read the Application's reconciled revision and health:

```bash
kubectl get application <application> -n argocd \
  -o jsonpath='{.status.sync.revision}{"\n"}{.status.sync.status}{"\n"}{.status.health.status}{"\n"}'
```

Compare the revision's `values-images.yaml` with each pod's `imageID`. For multi-platform images, the runtime platform digest can differ from the pinned index digest. Resolve its registry manifest before you call that a mismatch.

To investigate stale draft code, check the launcher Deployment's `CORE_IMAGE` and `WORKER_IMAGE`, then the image of the actual draft Job pod.

| Symptom | Check |
|---|---|
| No image update after a merge | The service repo's CI publish, registry access, Image Updater logs, and the Application's update annotations and git credentials |
| Sync fails | Application conditions and events, render errors, and missing CRDs or Secrets |
| The API updated but a draft Job runs old code | The launcher's `CORE_IMAGE` and `WORKER_IMAGE`, the active Job's creation time and its pod image ID |

## Related

- [Operations](operations.md#roll-back-a-deploy)
- [Secrets](secrets.md)
- [Self-host on Kubernetes](/installation/kubernetes)
