---
title: RabbitMQ queues
description: How the broker defines its queues, how to replace it without losing messages, and how trade queues and live trade submission are set up.
sidebar_position: 11
---

Use this page to check how the broker owns its queue topology, to replace the broker safely and to provision the trade queues.

## How are the queues defined?

The broker owns the durable topology for `lineup_updates`, `waiver_actions` and `draft_targets`. It also predeclares durable `trade_submissions` and `trade_responses` with empty arguments for the trade consumers.

```mermaid
flowchart LR
    Template[Queue definitions] --> Render[render-definitions init container]
    Secret[Broker credentials] --> Render
    Render -->|definitions and user| Broker[RabbitMQ]
    Broker -->|persistent messages| PVC[fantasy-broker-data PVC]
    Broker -->|rejected source messages| DLX[dlx exchange]
    DLX -->|original routing key| DLQ[Matching DLQ]
```

| Queue | Declared by | Dead-letter handling |
|---|---|---|
| `lineup_updates`, `waiver_actions`, `draft_targets` | Broker definitions. Producers and consumers check that the queue exists without redeclaring its arguments. | The `fantasy-dead-letter` policy sends rejected messages to the `dlx` exchange. The queue's routing key selects its `.dlq`. |
| `trade_submissions`, `trade_responses` | Broker definitions, also asserted durable by the worker. Arguments stay empty. | None. They have no DLQ and aren't in the policy. |

:::note[Hardcoded arguments win]
RabbitMQ gives a queue's own dead-letter arguments precedence over a policy, so an existing queue that declares them keeps using them.
:::

## What does the launcher add?

The [job launcher](/overview/job-launcher) uses two more queues and an exchange, all in the broker definitions.

| Name | Declared as | Notes |
|---|---|---|
| `job_runs` | Durable queue | Launcher commands. The `fantasy-job-runs` policy sets a 6-hour message TTL and dead-letters to `dlx`. |
| `job_runs.dlq` | Durable queue | Bound to `dlx` with routing key `job_runs`. It has no TTL, and a depth above 0 alerts. |
| `job_events` | Durable topic exchange | Facts such as `rumor.signal_created` and `trade.offer_received`. The launcher declares its own durable `job_events.launcher` queue at startup. |

The launcher checks `job_runs` and `job_events` passively, so they must exist before it starts. Definitions load only when the broker boots, so a broker restart creates them. Treat that restart like any other: follow [Replace the broker](#how-do-i-replace-the-broker).

## How do I replace the broker?

The chart mounts a `fantasy-broker-data` PVC (`rabbitmq.storage`, 2Gi by default) and runs the broker with the `Recreate` strategy, so ordinary rollouts keep persistent messages. Replacing a broker that has no data volume, such as one from an older install, discards every message still in it. This gate applies to that case and to any other broker replacement.

:::warning[Check the queues before you replace the broker]
Don't sync the change until the queues are empty. Never reuse an earlier empty-queue observation for a new replacement.
:::

1. Pause all AMQP publishers and consumers: the core API, the job launcher and the browser-worker Jobs. Wait for active Jobs and deliveries to finish, and keep everything paused through the replacement.
2. Run the first command in [Verify the broker](#how-do-i-verify-the-broker) twice, at least a minute apart. Include every queue it returns, `.dlq` queues too. Every `messages_ready` and `messages_unacknowledged` value must be zero.
3. If any value is nonzero, stop and leave the current pod running. Drain or transfer those messages with a procedure you've agreed, then repeat the check. Don't delete queues or reset broker data.
4. Apply the change. The `Recreate` strategy starts one broker against the `fantasy-broker-data` PVC, with a stable Erlang node hostname. Wait for the PVC to bind and the pod to become ready.
5. Verify the policies, queues, DLQs, bindings and PVC.
6. Resume consumers, then publishers.

If verification fails, keep publishers paused. A rollback must keep mounting the PVC once it holds messages.

## How do I verify the broker?

```bash
kubectl exec -n <namespace> deploy/fantasy-broker -c rabbitmq -- \
  rabbitmqctl list_queues -p / name messages_ready messages_unacknowledged
kubectl get pvc fantasy-broker-data -n <namespace>
kubectl exec -n <namespace> deploy/fantasy-broker -c rabbitmq -- \
  rabbitmqctl list_policies -p /
kubectl exec -n <namespace> deploy/fantasy-broker -c rabbitmq -- \
  rabbitmqctl list_bindings -p / source_name destination_name routing_key
```

<details>
<summary>Local broker contract test</summary>

`tests/broker_contract.py` uses disposable Docker brokers with the real Python producer and Node consumer. It covers a fresh definitions import, and existing queues both with and without hardcoded dead-letter arguments. Each existing queue carries a persistent message before the policy import.

Run it from this repository after you install the core-pipeline and browser-worker dependencies:

```bash
FANTASY_CORE_ROOT=/path/to/fantasy-core-pipeline \
FANTASY_WORKER_ROOT=/path/to/fantasy-browser-worker \
  /path/to/fantasy-core-pipeline/.venv/bin/python tests/broker_contract.py
```

The test starts and stops its own containers and never connects to a live broker.

</details>

## How does the broker user start?

`RABBITMQ_DEFAULT_USER` and `RABBITMQ_DEFAULT_PASS` don't create a user on this image once `management.load_definitions` is active. The `render-definitions` init container creates the user instead, from the `rabbitmq-credentials` Secret.

The broker's startup and readiness probes run `rabbitmqctl authenticate_user` with the Secret's credentials. If the user is missing or its password has drifted, the pod stays `NotReady` instead of silently refusing connections.

## How are the trade queues provisioned?

KEDA watches `trade_responses`, `trade_evaluations` and `trade_negotiations`, along with `lineup_updates`, `waiver_actions`, `draft_targets` and `llm_requests`. There is no `trade_submissions` trigger: core's approve route starts a `trade-submit` run instead, and the queue stays predeclared for the worker's consumer.

:::info[Definitions load only at boot]
Updating the definitions ConfigMap doesn't import definitions into a running broker. The rendered file and the configuration are mounted with `subPath` and read at boot.
:::

| Broker state | What happens |
|---|---|
| Existing broker | The next ordinary worker start declares any missing queue. The other KEDA triggers keep working meanwhile. |
| Fresh broker | It declares the predeclared queues before workers start. |
| Queue still absent | You decide when to restart a worker or the broker. Don't publish a synthetic message or restart production resources to create it. |

After a sync, read the ScaledJob's trigger names and status:

```bash
kubectl get scaledjob fantasy-browser-worker-scaler -n <namespace> -o yaml
```

Confirm each queue exists in the broker's queue list or your telemetry.

:::danger[No test trade responses]
An empty or absent queue is no reason to enqueue a test trade response. Keep `TRADE_RESPONSE_ENABLED` unset and `DRY_RUN` at its default, which is dry run. Adding a scaler trigger authorizes no response.
:::

## How are live trade submissions armed?

The queue worker's container (the `fantasy-browser-worker-scaler` ScaledJob) takes `TRADE_DRY_RUN` and `TRADE_SUBMIT_ENABLED` from `worker.tradeDryRun` and `worker.tradeSubmitEnabled`. The defaults are `"true"` and `"false"`, which keep submission dry. Only the trade builder reads `TRADE_DRY_RUN`, so `DRY_RUN` stays unset and the waiver sniper, draft clicker and trade responses stay dry. A message on `trade_submissions` sends nothing unless it carries a human approval that matches the offer, and the worker's selector and counter-linkage locks still apply.

The launcher's `trade-submit` job is armed separately. Its `worker-submit` profile alone names core's `trade-arming` bundle, which sets both variables as literal pod environment. A `trade-submit` run sends for real, and core starts one only after a person approves the offer. The launcher's `trade-scan` and `trade-inbox` jobs and the shared `fantasy-league-config` ConfigMap set neither variable, so scans keep dry-filling.

A worker image that predates `TRADE_DRY_RUN` ignores it and stays dry.

## Related

- [Networking](networking.md#how-do-queues-start-workers)
- [Operations](operations.md#recover-a-stuck-queue)
- [Job alerts](cronjob-alerts.md)
