---
title: Secrets
description: How credentials reach the fantasy workloads, how to verify delivery and how to rotate them safely.
sidebar_position: 7
---

The chart's workloads read credentials from Kubernetes Secrets. With `secrets.provider: existing` you create the Secrets yourself. With `secrets.provider: externalSecrets`, External Secrets Operator fills them from `<secret-store>`. The chart's [README](https://github.com/cvillarr23/fantasy-infra/blob/main/charts/fantasy/README.md#secrets) lists every Secret name, key and property.

```mermaid
flowchart LR
    Operator[You] -->|write credentials| Store[(<secret-store>)]
    Store -->|ClusterSecretStore| ESO[External Secrets Operator]
    ESO -->|periodic reconciliation| KS[Kubernetes Secrets]
    KS -->|env and mounted files| Workloads[API, Jobs and oauth2-proxy]
    KS -->|git write-back credentials| Updater[Image Updater]
```

## What credential groups exist?

| Group | Consumers |
|---|---|
| Postgres writer and reader | API and Jobs; the read-only role Job and Grafana |
| RabbitMQ | Producers, consumers, broker startup rendering and KEDA |
| ESPN cookie pair, league and team IDs, optional browser state | API ingestion, the session healthcheck and browser workloads |
| Trigger API key | The UI's API proxy and callers of `/v1/trigger/*` |
| LLM provider keys (Groq, Gemini) | The API, and the digest and trade scan jobs |
| OAuth client and cookie credentials | oauth2-proxy |
| Allow-list, redirect URL and cookie domain | oauth2-proxy. See [private deployment values](deployment.md#supply-private-deployment-values). |
| Registry pull and git write-back credentials | Private image pulls and Image Updater |

With `externalSecrets`, set each store path under `secrets.externalSecrets.remoteKeys` and point `secrets.externalSecrets.storeRef` at your store. An empty path skips that ExternalSecret. The Image Updater's git credentials are an ExternalSecret in the `argocd` namespace.

## How do I verify delivery?

```bash
kubectl get externalsecrets -n <namespace>
kubectl get externalsecrets -n argocd
kubectl get clustersecretstore <secret-store>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

Read the Ready status and the sanitized error reasons. Never paste Secret YAML, decoded values, cookies, browser state or environment variables into issues or logs.

| Symptom | Check |
|---|---|
| An ExternalSecret isn't Ready | Store readiness, the operator's authentication and permissions, and that each source property exists |
| A pod can't start | The Secret exists in the pod's namespace and has the key the pod references |
| A credential changed but the process uses the old value | The pod's creation time. Environment variables refresh only in new pods. |
| The broker rejects credentials | The `render-definitions` init container and the readiness probes; see [RabbitMQ queues](rabbitmq-queue-rollout.md#how-does-the-broker-user-start) |

## How do I rotate a credential?

1. Replace the credential at its issuer, then update `<secret-store>`.
2. Wait for the ExternalSecret to synchronize. Check its status without printing the Secret.
3. Refresh the consumers. New Job pods read new environment values, and running pods keep the old ones. Mounted files follow Kubernetes' refresh rules, and `subPath` mounts never update.
4. Verify authentication with normal read-only traffic.

Two credentials need an extra step. The broker loads its definitions at startup, so restart it after changing its user. The read-only database role Job doesn't rerun after a reader-password change, and the Postgres initialization variables don't rotate an existing role. See [RabbitMQ queues](rabbitmq-queue-rollout.md) and [Databases](databases.md#how-do-i-maintain-the-read-only-role).

## Related

- [Operations](operations.md)
- [Databases](databases.md)
- [Deployment](deployment.md)
