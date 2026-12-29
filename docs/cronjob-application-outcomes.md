---
title: Application outcomes and trade jobs
description: Respond to the rumor-action and IR-occupant alerts, and check how the trade scan and trade inbox jobs behave.
sidebar_position: 10
---

Use this page when the rumor-action or IR-occupant alert fires, or when you need the schedule and safety settings of `trade-scan` and `trade-inbox`. For launcher run alerts, see [Job alerts](cronjob-alerts.md).

## Rumor-action application outcome

**Rumor action incomplete or failed processing** (`rumor-action-trigger-failure`) complements the launcher's run-failed alert. The launcher runs `python -m src.services.rumor_action_service` daily at 21:45, as the last step of Tuesday's `tuesday-weekly` chain, and after each digest on `rumor.signal_created`. Each run that evaluates signals records an `execution_log` row with transaction type `rumor_action_trigger` and bot `rumor_action_service`, which holds the outcome details. The service's HTTP route records the same row. Every launcher run also records a row with transaction type `cron_job` and bot `rumor-action-service`, which holds only the job's status, duration and trace ID.

| Property | Value |
|---|---|
| Rule file | `charts/fantasy/files/telemetry/rumor-action-outcome-alert.yaml` |
| Evaluation | Every 5 minutes |
| Fires | At once, when any `failure` or `partial_failure` was recorded in the last 26 hours |
| Dashboard | **Fantasy → Fantasy Execution Log Overview → Rumor Action Outcomes** (panel 6) |

The rule counts every failure in its window, not only the latest run, so a recovered retry stays visible until the original failure ages out. The count is per invocation, and it includes HTTP invocations. It's an observation window, not proof that the error is still unresolved.

| Healthy | Alerts |
|---|---|
| No new signals after a successful fetch | Missing identity mappings for proposed actions |
| Low-confidence or non-actionable signals | Incomplete accounting |
| Superseded signals | Evaluation failures |
| No beneficial move | Publish failures |
| Already-queued actions | |

Signals and actions have separate counts, because one signal can produce several actions. "Accepted" means the core API queued the action, not that ESPN applied it.

### Investigate

1. Open panel 6 and read `reason` and the signal reasons.
2. Check the proposed, accepted, duplicate, missing and failed counts.
3. Check the watermark range and `error_message`.
4. Use `job_name` to find the pod logs.
5. If PostgreSQL logging failed, search Loki for `rumor_action_outcome`.

| Situation | What the rule does |
|---|---|
| The query returns no rows | Reports zero |
| The database query errors | Goes to Grafana's Error state |
| A run couldn't persist its outcome | The rule can't see it. Check the log fallback and the launcher's run-failed alert. |
| A run never started | Not covered here. The launcher's run-failed alert reports skipped slots. |

:::danger[Don't rerun blindly]
A retry can repeat or skip work around the watermark. Resolve unmatched ESPN identities or bad input data before you retry.
:::

To test the committed SQL on an isolated PostgreSQL 16, run `./tests/rumor_action_alert/run.sh` (needs Python with PyYAML and Docker). It covers:

- no data and a healthy no-op
- total and partial failure, and failure then success
- unrelated rows and legacy rows
- exact window boundaries

The launcher's own rules are tested by `./tests/launcher_alerts/run.sh`.

## IR slot holds an ineligible player

**IR slot holds an ineligible or unmatched player** (`ir-ineligible-occupant`) fires when your IR slot holds a player whose ESPN status is no longer `OUT` or `INJURY_RESERVE`, or an occupant core couldn't match to a player. ESPN's frontend disables trade proposals in that state, and it may reject other moves. Core only suggests activating the player (`activate_from_ir` on the matchup roster). With `AUTO_PUBLISH_IR_MOVES` off, nothing else reports it.

| Property | Value |
|---|---|
| Rule file | `charts/fantasy/files/telemetry/ir-ineligible-occupant-alert.yaml` |
| Evaluation | Every 5 minutes, firing at once (`for: 0m`). `sync-league` writes rosters in one transaction, so a refresh never shows a half-written slot. |
| Freshness | The rows change only when `sync-league` runs: daily at 07:30 America/Chicago in the regular season, as Tuesday's first chain step, and when the UI or API refreshes stale rosters. The alert can trail ESPN by up to a day, both when it fires and when it clears. |
| Counts | Your `league_rosters` IR rows with another or no ESPN status (case-insensitive), plus any `league_teams.ir_slots_used` beyond those rows (unmatched occupants) |
| Your team | The league and `our_team_id` of the latest `trade_candidate_runs` row. The rule doesn't name `ESPN_TEAM_ID`, which is a Secret. Rows from prior seasons count, so only a database with no candidate run reads 0. A manual `trade_candidates --team-id N` run for another team switches the alert to that team until the next scheduled run. |

### Respond

1. Activate the player from IR on ESPN, or use the UI's activate suggestion. On a full roster the activation needs a drop, which is the manager's call.
2. Queue `sync-league` with `POST /v1/jobs/sync-league/runs` (see [Operations](operations.md#investigate-a-failed-job)) so the alert clears now instead of after the next daily run.
3. Check that the alert resolves at its next evaluation.

To test the committed SQL, run `./tests/ir_ineligible_alert/run.sh` (needs Python with PyYAML and Docker).

## Outgoing trade scan

`trade-scan` runs in the worker image and stages proposals for separate human approval only.

| Setting | Value |
|---|---|
| Schedule | Wednesday and Friday 13:00 America/Chicago |
| Attempts | One per league, team and Chicago calendar date |
| Run deadline | 16 minutes, above the scan's own 15-minute bound |
| Late start | Up to 30 minutes (`catch_up`), counting time queued behind the pod cap |
| Retries | None: `max_attempts` is 1 |
| Profile | `worker-scan`: the worker secrets and config, plus the LLM keys |
| Group | `espn-session`, which lets one browser-session job run at a time |
| Image | `WORKER_IMAGE`, the digest the ScaledJob runs |

- Off-season, duplicate and no-target outcomes are successful no-ops.
- A failure has no automatic retry. Inspect `trade_scan` logs and `execution_log` claims before you recover.
- Only scheduled runs take the daily claim (`RUN_TRIGGER=schedule`). A manual run skips it, which is why the catalog marks the job `acts: true` and the UI confirms first.
- After your league's trade deadline, pause the job with `PUT /v1/jobs/trade-scan/pause`. Paused slots end `skipped (paused)` and don't alert. `DELETE` the same path to resume.
- The worker documentation covers read-only checks, claim retention and failure recovery for the scan.

## Incoming trade inbox

`trade-inbox` runs `node src/bots/trade_inbox.js --refresh`. It only reads ESPN, stores incoming offers in Postgres, and publishes `trade.offer_received` to `job_events` for each new offer. No catalog job subscribes to that event.

| Setting | Value |
|---|---|
| Schedule | Eight times daily, 08:00 through 22:00 America/Chicago |
| Group | `espn-session`, shared with `trade-scan` and `trade-submit` |
| Bounds | An 11-minute run deadline and a 30-minute late-start allowance (`catch_up`) |
| Concurrency | `overlap: forbid` and no automatic retry (`max_attempts` is 1) |
| Events | `AMQP_URL` comes from the `amqp` bundle (`rabbitmq-credentials`), for `trade.offer_received` |

Each active-season refresh:

- reads pending transactions once
- optionally reads history for offers that vanished
- makes at most ten sequential core score calls, and reuses unchanged successful scores

Core can read ESPN for cold scoring context. Offseason runs are successful no-ops.

:::warning[Responses stay off]
`TRADE_RESPONSE_ENABLED` and both shadow thresholds stay unset, and an unset `DRY_RUN` means dry run, so no accept, decline or counter is sent. The launcher's `trade-scan` and `trade-inbox` jobs set neither `TRADE_DRY_RUN` nor `TRADE_SUBMIT_ENABLED`, so scans keep dry-filling. Live trade submission is armed only on the queue worker (the `fantasy-browser-worker-scaler` ScaledJob) and on the `trade-submit` job, whose `worker-submit` profile alone names the `trade-arming` bundle. Both still need a matching human approval.
:::

### Verify

1. After the next slot, read the run: `kubectl logs -n <namespace> -l fantasy.job=trade-inbox --tail=200`, and its `run_log` row with `job_name = 'trade-inbox'`.
2. Confirm the image, command, deadline and the `Refreshed` outcome, including the score calls and exits.
3. A failed run or a `skipped (expired)` slot reports through the [run-failed alert](cronjob-alerts.md#launcher-run-failed). The overnight gap is by design.

Don't start a manual refresh or send test queue messages to verify.

## Related

- [Job alerts](cronjob-alerts.md)
- [Tuesday schedule and refresh horizon](cronjob-schedule-order.md)
- [RabbitMQ queues](rabbitmq-queue-rollout.md#how-are-live-trade-submissions-armed)
