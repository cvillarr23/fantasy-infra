---
title: Networking
description: Service ports, access paths, authentication boundaries and how queues scale browser workers.
sidebar_position: 3
---

The UI is reachable through oauth2-proxy, and optionally through a private-network ingress. The API and database Services stay inside the cluster, and browser workers make outbound requests to ESPN. Use this page to find a Service's port, see who can reach what, and check how queue length starts workers.

```mermaid
flowchart LR
    Browser[Browser] -->|HTTPS| Ingress[Ingress controller]
    Ingress -->|:4180| OAuth[oauth2-proxy]
    OAuth -->|approved Google identity| UI[fantasy-web-ui :80]
    Private[Private-network device] -->|Tailscale ingress| UI
    Private -->|Tailscale ingress| MQ[fantasy-broker :15672]
    UI -->|same-origin /v1 proxy| API[fantasy-core-pipeline :8000]
    API -->|AMQP :5672| MQ
    MQ -->|queue length| KEDA[KEDA]
    KEDA -->|creates Jobs| Worker[Browser worker]
```

## What services and ports exist?

All resources use the release namespace.

| Service | Type | Port | Exposure and use |
|---|---|---|---|
| `fantasy-web-ui` | ClusterIP | 80/TCP | The UI and its same-origin `/v1/*` proxy. `webUi.service.clusterIP` pins its address. |
| `oauth2-proxy` | ClusterIP, or NodePort with `oauth2Proxy.service.type` | 4180/TCP | The sign-in gate. The optional Ingress `fantasy` routes to it. |
| `fantasy-core-pipeline` | ClusterIP | 8000/TCP | The internal API. UI requests reach it through the UI's nginx. |
| `fantasy-db` | Headless | 5432/TCP | PostgreSQL/TimescaleDB, internal only |
| `fantasy-cache` | ClusterIP | 6379/TCP | Redis, internal only |
| `fantasy-broker` | ClusterIP | 5672 and 15672/TCP | AMQP, plus the management UI |

The chart creates no ingress for port 8000. With `ingress.enabled: true`, the Ingress `fantasy` sends every path, including `/v1/*`, to oauth2-proxy. With `tailscale.enabled: true`, two more Ingresses use the `tailscale` class: `fantasy-draft` for the UI and `fantasy-broker` for the RabbitMQ management UI. Both need the Tailscale operator in your cluster.

:::warning[Internal is a routing boundary]
This chart defines no NetworkPolicies, so ClusterIP and headless Services don't isolate workloads from each other. Restrict access to a NodePort at your network boundary.
:::

## Who authenticates each path?

| Path | Authentication |
|---|---|
| Ingress → oauth2-proxy → UI | Google OIDC, the approved-email file and a secure cookie |
| Private-network ingress → UI | Your private network's membership and access policy. oauth2-proxy is bypassed. |
| Private-network ingress → broker management | The same network policy, plus the RabbitMQ login |

oauth2-proxy fronts both the UI and its proxied API. Keep its redirect URL, cookie domain, Google client registration and DNS aligned. It runs with `--reverse-proxy=true`, so it trusts forwarded-protocol headers from the proxy that terminates TLS. Admission uses the email file alone; see [private deployment values](deployment.md#supply-private-deployment-values).

If something outside cluster DNS routes to the UI by IP, such as a tunnel on the host network, set `webUi.service.clusterIP` and update that route whenever you change it.

## Which DNS names matter?

| Name class | Resolved by | Check |
|---|---|---|
| `<service>.<namespace>.svc.cluster.local` | Cluster DNS | The Service exists, its endpoints are ready and the workload's DNS policy is correct |
| `fantasy.<your-domain>` | Your public DNS and ingress | The DNS target, TLS and backend route agree |
| `<private-ui>.<private-network>` | Your private-network DNS | The operator's Ingress status and device membership |

Use Service names, not public domains, for traffic inside the cluster.

## How do queues start workers?

The ScaledJob `fantasy-browser-worker-scaler` polls RabbitMQ every 10 seconds and requests one worker Job per queued message, up to `worker.maxReplicaCount` (3 by default). A worker exits after `worker.idleExitSeconds` without a message (45 by default). `values-draft-day.yaml` keeps one worker warm and disables the idle exit.

| Trigger queues | Provisioning |
|---|---|
| `lineup_updates`, `waiver_actions`, `draft_targets` | Broker definitions, with a dead-letter policy to `dlx` and a matching `.dlq` |
| `trade_responses` | Broker definitions and worker declarations, with no dead-letter policy |
| `trade_evaluations`, `trade_negotiations`, `llm_requests` | The worker declares durable queues. A fresh scaler can report missing queues until a worker first starts. |

KEDA reads the broker's `amqp-url` from `rabbitmq-credentials` through the TriggerAuthentication `rabbitmq-trigger-auth`. Workers use the same Secret. Queue existence and authentication must succeed even when no worker is running.

## Related

- [Recover a stuck queue](operations.md#recover-a-stuck-queue)
- [RabbitMQ queues](rabbitmq-queue-rollout.md)
- [Secrets](secrets.md)
