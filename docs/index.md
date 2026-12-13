---
title: Infrastructure
description: Install, connect to and operate the fantasy platform on Kubernetes with the fantasy Helm chart.
sidebar_position: 1
slug: /
---

The `fantasy` Helm chart installs every service and store into one namespace. Start here to deploy it, understand its access boundaries or investigate a scheduled job.

```mermaid
flowchart LR
    Chart[fantasy Helm chart] -->|helm install, or a GitOps tool| K8s[Kubernetes namespace]
    Values[/Your values file/] --> Chart
    Store[(<secret-store>)] -.->|External Secrets Operator, optional| Secrets[Kubernetes Secrets]
    K8s --> Apps[API, UI and launcher]
    K8s --> Jobs[Launched Jobs and KEDA workers]
    Secrets -->|credentials| Apps
    Secrets -->|credentials| Jobs
    Apps -->|data and actions| Stores[(Postgres, Redis, RabbitMQ)]
    Jobs -->|data and actions| Stores
```

| You need to… | Read |
|---|---|
| Install, configure your values and verify image digests | [Deployment](deployment.md) |
| Find ports, authentication boundaries and queue scaling | [Networking](networking.md) |
| Back up, restore or inspect database access | [Databases](databases.md) |
| Look up every scheduled job | [Schedules](schedules.md) |
| Understand the Tuesday chain and the projection refresh | [Tuesday schedule and refresh horizon](cronjob-schedule-order.md) |
| Recover a failed job, session, queue or release | [Operations](operations.md) |
| Triage a launcher alert | [Job alerts](cronjob-alerts.md) |
| Respond to a rumor-action or IR alert, or check the trade jobs | [Application outcomes and trade jobs](cronjob-application-outcomes.md) |
| Check or migrate broker queues | [RabbitMQ queues](rabbitmq-queue-rollout.md) |
| Turn unattended IR publication on or off | [Unattended IR publication](auto-publish-ir-moves.md) |
| Understand credential delivery and rotation | [Secrets](secrets.md) |

For how jobs start, see [Job launcher](/overview/job-launcher). The chart's values and Secrets are in the [chart README](https://github.com/cvillarr23/fantasy-infra/blob/main/charts/fantasy/README.md).

:::note[Scope]
This repository owns the application workloads, stores, Secret references, dashboards and alert definitions. Cluster-wide controllers, DNS, edge routing and the Grafana, Loki, Tempo and Prometheus services are yours to provide.
:::
