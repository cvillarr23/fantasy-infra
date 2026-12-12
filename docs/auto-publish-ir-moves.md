---
title: Unattended IR publication
description: How the AUTO_PUBLISH_IR_MOVES flag is wired, and how to verify, enable and roll it back.
sidebar_position: 12
---

Use this page to confirm unattended IR publication is off, to enable it and to roll it back. With the flag off, a waiver or rumor action that would stash a player on IR is logged as a suggestion and never published. Ordinary waiver swaps are unaffected.

## How is the flag wired?

`league.autoPublishIrMoves` (`false` by default) sets `AUTO_PUBLISH_IR_MOVES` to `"false"` in the `fantasy-league-config` ConfigMap. Three workloads import the ConfigMap through `envFrom`:

| Workload | Kind |
|---|---|
| `waiver-trigger` | Launcher job. Its `core` profile's `league-config` bundle adds the `envFrom`. |
| `rumor-action-trigger` | Launcher job, with the same profile |
| `fantasy-core-pipeline` | The FastAPI Deployment |

Other consumers of the ConfigMap inherit the key but don't read it. `values-draft-day.yaml` inherits the same value.

```mermaid
flowchart LR
    Config[league.autoPublishIrMoves] -->|template annotation| API[New API pods]
    Config -->|envFrom at start| Jobs[New publisher Jobs]
    API --> Guard{IR publishing enabled?}
    Jobs --> Guard
    Guard -->|no| Suggestions[Suggestions only]
    Guard -->|yes| Publisher[Guarded IR planner and publisher]
```

Core reads the flag on each call, strips whitespace and lowercases it. Only `1`, `true` or `yes` enable unattended IR stashes. The weekly waiver evaluator and the rumor-action service share the same guarded planner and publisher.

The chart writes the value into the Deployment's `fantasy-infra/auto-publish-ir-moves` pod-template annotation. A change therefore rolls the API through your sync, because a ConfigMap change alone doesn't refresh a container's environment.

| Pod type | When it sees a new value |
|---|---|
| API (Deployment) | After the rollout the annotation triggers |
| Newly launched Job pods | At start |
| Running Job pods | Never. They keep their original environment until they exit. |

A held add-only claim waits for its parent IR move to verify on ESPN. `ACTIVITY_DEPENDENCY_HOLD_SECONDS` sets the wait. It defaults to 3600 and is read when core starts, so leave it unset unless you have a reason to change it.

## How do I enable it?

1. Set `league.autoPublishIrMoves: true` in your values file.
2. Render the change and check it:

   ```bash
   helm template fantasy charts/fantasy -n <namespace> -f my-values.yaml -f charts/fantasy/values-images.yaml
   ```

3. Apply it with `helm upgrade`, or sync it with your GitOps tool.
4. Run the checks in [Verify the flag](#how-do-i-verify-the-flag).

`tests/test_auto_publish_ir_moves.py` asserts that the rendered `values-production.yaml` keeps the flag `"false"` in the ConfigMap, the Deployment annotation and the launcher jobs. Update its expected value when you enable the flag in your own fork.

## How do I roll back?

1. Set `league.autoPublishIrMoves` back to `false` and apply it.
2. The API rolls again, and newly launched pods load the off value.
3. Inspect older publisher pods that are still active. Their environments don't change when the ConfigMap does.

:::warning[Rollback limits]
Turning the flag off doesn't cancel actions already queued or reverse moves already made on ESPN.
:::

## How do I verify the flag?

```bash
kubectl get configmap fantasy-league-config -n <namespace> -o yaml
kubectl get pods -n <namespace> -l 'fantasy.job in (waiver-trigger,rumor-action-trigger)' -o yaml
kubectl get deployment fantasy-core-pipeline -n <namespace> -o yaml
kubectl get replicasets -n <namespace> -l app=fantasy-core-pipeline -o yaml
kubectl get pods -n <namespace> -l app=fantasy-core-pipeline -o yaml
```

| Check | Expected |
|---|---|
| ConfigMap key | The string `"false"` when off, or `"true"` when on |
| API template and both jobs' launched pods | Import `fantasy-league-config` through `envFrom`, with no explicit override of the flag |
| Deployment template annotation | The same string as the ConfigMap |
| Deployment rollout | `observedGeneration` equals `generation`, and every desired replica is updated and available |
| API pods | Belong to the current ReplicaSet, carry that annotation and started after the ConfigMap changed |
| Older waiver and rumor-action pods | Check their creation times and whether they carry an override. Use `kubectl get jobs` for their owning Jobs. |

After a scheduled run, read the publisher's logs with `kubectl logs -n <namespace> <publisher-pod> -c <container>`. With the flag off, IR candidates are logged as suggestions rather than as published IR moves.

:::note[Evidence limits]
Missing log lines don't prove the flag is off, because a run may have no IR candidates. `kubectl get` and `kubectl logs` can't read a process's environment, so the template, the current ConfigMap and the pod's start time are the configuration evidence. Don't start a publisher to test the flag.
:::

## Related

- [Operations](operations.md)
- [Deployment](deployment.md)
- [Safety model](/overview/safety-model)
