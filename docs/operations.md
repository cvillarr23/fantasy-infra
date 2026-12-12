---
title: Operations
description: Runbooks for failed jobs, expired ESPN sessions, stuck queues and deployment rollback.
sidebar_position: 6
---

Use read-only evidence to find the failing layer before you retry anything. A completed Kubernetes Job proves the process finished, not that an ESPN action was applied.

```mermaid
flowchart TD
    Alert[Alert or report] --> Inspect[Inspect the run, pod and application outcome]
    Inspect --> Cause{Failure layer}
    Cause -->|schedule or pod| Run[Investigate a failed job]
    Cause -->|authentication| Session[Recover an expired ESPN session]
    Cause -->|delivery| Queue[Recover a stuck queue]
    Cause -->|release regression| Rollback[Roll back a deploy]
    Run --> Verify[Verify the next run and the ESPN outcome]
    Session --> Verify
    Queue --> Verify
    Rollback --> Verify
```

| Detail runbook | Use it for |
|---|---|
| [Job alerts](cronjob-alerts.md) | Launcher alert meanings and per-job dependencies |
| [Tuesday schedule and refresh horizon](cronjob-schedule-order.md) | Tuesday job ordering and the daily projection refresh |
| [Application outcomes and trade jobs](cronjob-application-outcomes.md) | The rumor-action and IR alerts, the trade scan and the trade inbox |
| [RabbitMQ queues](rabbitmq-queue-rollout.md) | Queue topology, broker replacement and trade-queue provisioning |
| [Unattended IR publication](auto-publish-ir-moves.md) | The IR flag: enable, verify and roll back |
| [Schedules](schedules.md) | The generated inventory of every job |

## Investigate a failed job

1. Find the run. The newest `run_log` row for the job holds its status, `end_reason`, attempt and `summary.log_tail`. Older failures may be irrelevant. While its Kubernetes Job still exists, inspect it:

   ```bash
   kubectl get jobs -n <namespace> -l fantasy.job=<job> --sort-by=.metadata.creationTimestamp
   kubectl describe job <k8s-job-name> -n <namespace>
   kubectl logs -n <namespace> -l fantasy.job=<job> --tail=200
   ```

2. If the container never started, the run ends `failure` with `start_timeout`. Check events for image pulls, missing Secrets, capacity, API and store reachability, and the [job's dependencies](cronjob-alerts.md#what-each-job-depends-on).
3. If the run never started at all, read its `end_reason`: `expired`, `overlap`, `paused` or `dependency_failed`. Or there's no row, after a launcher outage. An `expired` run usually waited on a full pod cap, which active KEDA worker Jobs also fill. See [what covers a missed or hung run](cronjob-alerts.md#what-covers-a-missed-or-hung-run).
4. Fix the dependency, then watch the next scheduled run. Confirm its success and its application outcome in Grafana and Loki.
5. To run a job on demand, send `POST /v1/jobs/<job>/runs` with the trigger API key. It queues through the launcher, so the overlap and pod-cap rules apply.

:::warning[A retry can publish actions]
Check execution records, queue state and the bot's retry rules before you start a replacement run. Rumor-action retries and outgoing trade claims need particular care. A run that took zero actions can be a healthy no-op.
:::

## Recover an expired ESPN session

1. Read the latest `espn-session-healthcheck` run (`kubectl logs -n <namespace> -l fantasy.job=espn-session-healthcheck --tail=200`) and the application's authentication errors. Separate an ESPN or network outage from rejected cookies.
2. Refresh the cookies as [the worker documents](/worker/bots/session-health). Update `espn_s2`, `swid` and, if you use it, the stored browser state together in `<secret-store>`. Never attach them to an issue.
3. Verify that the ExternalSecrets reconciled. Workers prefer stored browser state when it exists, so a stale state file matters even after the cookies change.
4. Refresh the affected consumers, then watch the next healthcheck or an authenticated read. Running Jobs keep their old environment, and a `subPath`-mounted state file needs a new pod.

Verify authentication before you resume publishers. Don't test a login by submitting a lineup, waiver or trade.

## Recover a stuck queue

1. Inspect the scaler, the worker Jobs and the broker:

   ```bash
   kubectl get scaledjob fantasy-browser-worker-scaler -n <namespace> -o yaml
   kubectl get pods -n <namespace> -l app=fantasy-browser-worker
   kubectl get jobs -n <namespace> --sort-by=.metadata.creationTimestamp
   kubectl logs deploy/fantasy-broker -n <namespace> -c render-definitions
   kubectl exec -n <namespace> deploy/fantasy-broker -c rabbitmq -- \
     rabbitmqctl list_queues -p / name messages_ready messages_unacknowledged consumers
   ```

2. Use the counts and consumer status to pick the next check:

   | Evidence | Check |
   |---|---|
   | Ready messages and no workers | The trigger queue exists, KEDA's authentication, scaler events and scheduling capacity |
   | Unacknowledged messages | Worker logs, the ESPN session and downstream timeouts. A delivery may still be in flight. |
   | DLQ messages | The rejection reason and the execution record. Repair the input before you consider a replay. |
   | Broker `NotReady` | The `render-definitions` init container, credential consistency, PVC binding and resource limits |

3. Fix the dependency and watch the ready and unacknowledged counts fall with normal executions. Don't purge queues, reset storage, synthesize messages or replay a DLQ as a diagnostic.

To replace the broker or change its storage, follow [Replace the broker](rabbitmq-queue-rollout.md#how-do-i-replace-the-broker). Once the PVC holds messages, keep it mounted on any rollback.

## Roll back a deploy

1. Identify the failing revision and the running image IDs with [Verify the running digest](deployment.md#how-do-i-verify-the-running-digest). Record the known-good digests, and whether a migration or queued action happened.
2. For an image regression, pause Image Updater for that image in your Application's annotations. Otherwise its tracking of `latest` can overwrite a reverted digest.
3. Revert or pin the digest in `values-images.yaml`, or in your own values file. Check the rendered launcher `CORE_IMAGE` and `WORKER_IMAGE`. An image rollback doesn't reverse database migrations, so keep compatible schema changes and the persistent-store mounts.
4. Apply the change with `helm upgrade`, or merge it and let your GitOps tool sync. With self-heal on, a direct cluster edit is reverted, so a live edit alone isn't a rollback.
5. Verify the synced revision, ready replicas, pod image IDs and the templates of newly created Jobs. Inspect older active Jobs separately, and validate normal reads before you resume publishers.
6. Resume Image Updater tracking once the published `latest` image is safe, and verify its next write-back.

:::warning[External effects survive a rollback]
A rollback doesn't cancel queued actions or undo ESPN moves. Keep `AUTO_PUBLISH_IR_MOVES` off unless you mean it, and follow the [IR rollback checks](auto-publish-ir-moves.md#how-do-i-roll-back) for active publisher pods.
:::

## Related

- [Deployment](deployment.md)
- [Networking](networking.md)
- [Secrets](secrets.md)
