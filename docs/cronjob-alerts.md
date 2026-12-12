---
title: Job alerts
description: Triage launcher alerts from run_log and find what each scheduled job depends on.
sidebar_position: 8
---

The job launcher starts every scheduled job and records each run in Postgres. The alerts read those tables, not Kubernetes metrics. Use this page to triage an alert, find what a job depends on and run read-only checks.

The rules are ConfigMaps in `charts/fantasy/files/telemetry/`, labeled `grafana_alert: "1"` so a Grafana alert sidecar loads them into the **Fantasy** folder. They query `run_log` and `launcher_heartbeat` through a Grafana datasource with the UID `FantasyFootballDB`. Enable them with `telemetry.alerts.enabled`. They read columns (`status`, `job_name`, `end_reason`, `attempt`, `chain_root_id`, `finished_at`), never keys inside `run_log.trigger`.

```mermaid
flowchart LR
    Launcher[Job launcher] -->|run and heartbeat rows| DB[(Postgres)]
    Pods[Launched pods] -->|run outcomes| DB
    Outcome[Application outcomes] -->|execution_log| DB
    DB -->|FantasyFootballDB reader| Grafana[Grafana alert rules]
    Grafana --> Contact[Your contact point]
```

## Which alert fired?

The generated [schedule inventory](schedules.md) lists every job, command and timezone. Use its schedule fields, not an assumed UTC offset, for local run times.

| Alert | Fires when | First check |
|---|---|---|
| Job launcher heartbeat stale | `launcher_heartbeat.at` is older than 5 minutes, or there is no row | [Heartbeat stale](#launcher-heartbeat-stale) |
| Job launcher dead-letter queue not empty | `queue_depths->>'job_runs.dlq'` is above 0 | [DLQ not empty](#launcher-dlq-not-empty) |
| Job launcher cannot read its queues | The heartbeat is fresh but the `job_runs` or `job_runs.dlq` depth is null, for 2 minutes | [Queue depth unknown](#launcher-queue-depth-unknown) |
| Job launcher job_runs backlog | `job_runs` depth stays above 0 for 15 minutes | [Backlog](#launcher-job-runs-backlog) |
| Launcher run failed (critical and warning jobs) | In the last 10 minutes, a job at that `alert` level had a run end `failure` or `timeout` on its last attempt, or end `skipped` for a reason that needs a person. One series per job. | [Run failed](#launcher-run-failed) |
| Job launcher chain ran past max_duration | A chain root ended `timeout` with `end_reason = 'max_duration'` in the last 10 minutes | [Chain past max duration](#launcher-chain-past-max-duration) |
| Rumor action incomplete or failed processing | A `failure` or `partial_failure` was recorded in the last 26 hours | [Application outcome](cronjob-application-outcomes.md#rumor-action-application-outcome) |
| IR slot holds an ineligible or unmatched player | Your IR slot holds a player ESPN no longer lists as `OUT` or `INJURY_RESERVE` | [IR slot](cronjob-application-outcomes.md#ir-slot-holds-an-ineligible-player) |

### What covers a missed or hung run?

There is no per-job missed-schedule rule.

| Situation | What you see |
|---|---|
| The launcher is down | The heartbeat alert. When it returns, a slot still inside its `catch_up` window fires late. |
| A scheduled slot can't start inside its `catch_up` window because the pod cap is full | `skipped (expired)`, reported by the run-failed rule |
| A service job's scheduled start finds it already running | No alert. The schedule only makes sure the job is running. |
| An event run finds its job busy, or can't start in time | No alert for a job that also has a schedule, a kickoff start or a chain step, because the next event or scheduled start covers it. A job with `on_event` and none of those alerts, because nothing else would run it. An event run behind another event run waits instead of skipping, and ends `skipped (expired)` only if it can't start within its debounce window. |
| The launcher was down longer than a slot's window | The slot never fires and leaves no `run_log` row. Compare `run_log` with the [schedule inventory](schedules.md) after an outage. |
| A run hangs | It ends `timeout` at its `deadline`, reported by the run-failed rule on its last attempt |
| A run succeeds but did nothing useful | No alert. Check the job's logs and its [application outcome](cronjob-application-outcomes.md). |

## Launcher alerts

### Launcher heartbeat stale

The launcher keeps one `launcher_heartbeat` row current. A stale row means the process is down or stalled, or it can't reach the database. Nothing scheduled or on-demand starts meanwhile, and catch-up windows cover short outages.

```bash
kubectl get deploy,pod -l app=fantasy-job-launcher -n <namespace>
kubectl logs deploy/fantasy-job-launcher -n <namespace> --tail=100
```

A launcher that refuses to start logs `Job catalog is not usable`. Fix the catalog or the environment variable it names. The chart runs two launcher replicas that elect a leader through the `fantasy-job-launcher` Lease, and only the leader acts.

### Launcher DLQ not empty

`job_runs.dlq` holds run commands the broker dead-lettered, such as a message that waited past the 6-hour TTL while the launcher was down. Inspect the queue without consuming it:

```bash
kubectl exec -n <namespace> deploy/fantasy-broker -c rabbitmq -- \
  rabbitmqctl list_queues -p / name messages_ready messages_unacknowledged
```

Decide with the job's owner whether each run is still wanted before you replay or purge it. Don't purge to silence the alert.

### Launcher queue depth unknown

The heartbeat arrives, but the launcher couldn't read a queue depth. Either `job_runs` or `job_runs.dlq` is missing because the broker definitions didn't load, or the broker is unreachable from the launcher. The launcher can't consume either way. Run `rabbitmqctl list_queues` as above and look in the launcher log for `Launcher queue depths unavailable`.

### Launcher job runs backlog

`job_runs` has held messages for 15 minutes, although the launcher normally takes them promptly. The heartbeat thread is alive, but the consumer is stalled or blocked. Check the launcher log and the `run_log` rows stuck in `queued`.

### Launcher run failed

The critical and warning rules are generated from `charts/fantasy/files/catalog.yaml`, because `run_log` doesn't record a job's `alert` level. Each rule lists the job names and `max_attempts` at that level. Jobs with `alert: none` never alert. After you edit the catalog, run `python3 scripts/generate-launcher-alerts.py` and commit the result. CI fails on a stale rule.

Each rule returns one series per job, so the page names the job, and carries a `severity` label (`critical` or `warning`) to route on.

| Counts as an alert | Doesn't alert |
|---|---|
| A `failure` or `timeout` on the job's last attempt (`attempt >= max_attempts`) | A failure the watcher will still retry |
| A failure or timeout of a chain step whose root has already ended, since it can no longer retry | A fan-out parent's `failure (fan_out_failed)`, since the failed child's own row alerts |
| A skip that needs a person, such as `overlap`, `expired` or `dependency_failed` on a schedule or chain run | Skips with `end_reason` `paused`, `chain_step`, `max_duration`, `chain_ended`, `fan_out_ended`, `dismissed` or `superseded` |
| An `expired` skip of a launched run that never started | An approval run (`executor = 'approval'`) that expires unanswered, or a `waiting` approval |
| An event-triggered skip for a job nothing else runs | An event run's `overlap` or `expired` skip for a job with a schedule, kickoff start or chain step |
| | A service job's (`class: service`) scheduled `overlap` skip |

A `skipped` run with `end_reason` `overlap` means the previous run, or its retry, was still going at the next slot. `expired` means the run couldn't start inside its schedule's `catch_up` window, a chain step couldn't start in time after its `latest` time, or an event run couldn't start within its debounce window. `dependency_failed` means a chain step's `on: success` parent didn't succeed. Fix that parent first, since the skip is only its consequence.

To inspect a run, query `run_log` by `job_name` and `finished_at`, then read `summary.log_tail`. While its Kubernetes Job exists:

```bash
kubectl get jobs -n <namespace> -l fantasy.job=<job> --sort-by=.metadata.creationTimestamp
kubectl logs -n <namespace> -l fantasy.job=<job> --tail=200
```

#### What each job depends on

Retries are per job. A run of a job with `max_attempts: 1` is never retried automatically.

| Job | Schedule and attempts | Check first |
|---|---|---|
| `sync-league` | Daily 07:30 in the regular season, and the first `tuesday-weekly` step. 2 attempts. | ESPN cookies in `espn-session-secrets` (`espn_s2`, `swid`), league configuration and Postgres. If it fails, `metrics-extractor` and `sync-actual-scores` skip with `dependency_failed` and the rest of the chain still runs. |
| `metrics-extractor` | Chain step after `sync-league` succeeds. 2 attempts. | The external play-by-play source and Postgres. It refreshes historical metrics and doesn't replace the projection refresh. |
| `sync-actual-scores` | Chain step after `metrics-extractor` succeeds, and Friday 10:00 to reconcile. 2 attempts, 30-minute deadline. | ESPN cookies and `ESPN_LEAGUE_ID`, the public NFL scoreboard, Postgres and Redis. See [score sync failures](#score-sync-failures). |
| `espn-ownership-sync` | Daily 17:45, and a chain step after `sync-league` finishes. 2 attempts. | ESPN cookies and Postgres. It writes the ownership snapshot for the upcoming week. A failure blocks nothing but leaves a day missing from the history. |
| `projections-refresh` | Daily 18:00, and a chain step after `sync-actual-scores` and `espn-ownership-sync` finish. | Sleeper projections, ESPN kicker and defense projections (needs the ESPN cookies), then VORP, per week. It fans out one child run for each of the upcoming week and the three after it. Each child has one attempt and its own `run_log` row. See the [refresh horizon](cronjob-schedule-order.md#projection-and-vorp-refresh-horizon). |
| `lineup-optimizer` | Critical. 3 attempts. In Tuesday's chain after the refresh, by 19:15. Also Thursday 10:30 and 18:30, Saturday 10:45, Sunday 07:00, 10:45, 14:15 and 18:30, and Monday 18:30 (regular season). | Roster and weekly-stat rows, target-week VORP, Postgres, the core API and the trigger API key. Zero swaps is success: the dashboard's log panel distinguishes `Lineup already optimal` from `Published N lineup swap(s)`. Missing input fails the run. |
| `waiver-trigger` | Critical. 3 attempts. In Tuesday's chain after lineup, by 20:30. | Exact-week bench and free-agent pools from the refresh, Postgres, the core API and trigger API key, then RabbitMQ and the browser worker for the claims. It has no prior-week fallback, so empty pools fail the run. |
| `rumor-action-trigger` | Daily 21:45, a chain step after waivers by 21:45, and on `rumor.signal_created` (one run per 30-minute window). 3 attempts, 15-minute deadline. | The rumor sync and the 11:00 digest, `rumor_signals` rows, team and season configuration, Postgres, Redis and the core API. The slot, the chain step and a later event wait for an event run in flight, which is safe because the second pass finds nothing new past the watermark. A manual run started while any run is in flight returns 409. A successful run doesn't prove complete processing; see [application outcome](cronjob-application-outcomes.md#rumor-action-application-outcome). |
| `espn-session-healthcheck` | Monday 06:00 UTC. 2 attempts. | ESPN reachability, the cookies, league configuration and Postgres. Expired cookies need a manual refresh; see [recover an expired ESPN session](operations.md#recover-an-expired-espn-session). |
| `rapid-status-syncer` | Every 10 minutes on Thursday, Sunday and Monday. Runs inline in the launcher. 2 attempts. | The player-status source, Postgres, Redis and RabbitMQ. |
| `rumor-digest-bot` | Daily 11:00. 2 attempts. | Rumor inputs in Postgres, the database and execution-log credentials, and the Groq and Gemini keys. No ESPN cookies or browser. It emits `rumor.signal_created` per stored signal, which starts `rumor-action-trigger`. Signals that need fresh VORP wait for the 21:45 run. |
| `rumor-syncer` | Every 30 minutes. Runs inline. 2 attempts. | External rumor sources, Postgres and Redis. Ingestion feeds the digest and action path. |
| `draft-listener`, `draft-connector` | Critical. Services that the draft API starts and cancels, with no schedule. 6-hour deadline. | A failure or deadline timeout means the live listener or room connector died mid-draft. Read `GET /v1/draft/logs`, then restart with `POST /v1/draft/start`. The listener needs Postgres, Redis and the core API. The connector needs `espn-session-secrets` and Redis. |
| `practice-draft-listener`, `practice-draft-connector` | No alert. Practice-room services with a 3-hour deadline. | The watcher retires both as `timeout`/`unhealthy` once the connector's `draft:{league_id}:health` key has lapsed and the run is over 10 minutes old. |
| `live-games` | Regular season. A service job started 20 minutes before each distinct kickoff in the nflverse schedule, on any weekday. | The scheduler rereads kickoff times hourly, so a flexed game moves its start. A failed reread keeps the last good copy. With no copy, or on the day of a game with no time set, it starts every 30 minutes. A start missed in a launcher outage still fires within 3 hours. A start that finds a run going is `skipped (overlap)` and doesn't alert. The 16-hour deadline spans a London morning through the night game. The poller exits when no game is live or due within 30 minutes, so an early `success` is normal. The watcher retires a run as `timeout`/`unhealthy` once `live:health` has lapsed and the run is over 10 minutes old. It needs Postgres, Redis and ESPN league cookies, and the launcher needs the nflverse schedule download. A failed tick only logs, so a run failure means the loop died. |
| `injury-sync` | Daily 06:45, and Wednesday and Friday 12:15, ahead of each `trade-candidates` slot. 2 attempts. | ESPN's public injuries feed (no credentials) and Postgres. It replaces `player_injuries`, which supplies return dates for trade scoring. A failed fetch keeps the previous snapshot. |
| `ros-projections-refresh` | Daily 04:30. 1 attempt, 90-minute deadline. | `ESPN_LEAGUE_ID` from `espn-session-secrets`, and exits 1 without it. Until `sync-league` has stored `playoff_settings`, it logs "No synced playoff settings" and exits 0. The next daily run repeats it. |
| `trade-candidates` | Daily 07:00, and Wednesday and Friday 12:30. 1 attempt, 25-minute deadline. | The core API's startup migrations must have created the candidate tables. League, team and season configuration, week resolution, trade context, refreshed projections and VORP, Postgres and the ESPN secrets. An unresolved week or unavailable context fails the run. See [trade-candidate schedule](cronjob-schedule-order.md#trade-candidate-schedule-and-verification). |
| `trade-scan` | Wednesday and Friday 13:00. 1 attempt, 16-minute deadline. | The stored ESPN session or cookies, the Groq and Gemini keys, league and team configuration, Postgres claims and the core trade routes. Inspect `trade_scan` logs and `execution_log` claims before any recovery; see [outgoing trade scan](cronjob-application-outcomes.md#outgoing-trade-scan). |
| `trade-submit` | No schedule. Core's approve route starts one run per approved offer, with its `offer_key`. 1 attempt, 10-minute deadline. | It runs `trade_builder.js` under the `espn-session` group and sends the offer to ESPN: the `worker-submit` profile's `trade-arming` bundle sets `TRADE_DRY_RUN=false` and `TRADE_SUBMIT_ENABLED=true`. A send whose ESPN outcome is unknown is never retried, so check the team's pending trades on ESPN and the offer's `execution_log` row before you send it again. An `expired` skip means the run waited behind the group past its queue window and nothing was sent. |
| `trade-inbox` | Every two hours, 08:00 through 22:00. 1 attempt, 11-minute deadline. | The stored ESPN session or cookies, league and team configuration, Postgres inbox logging and core's `POST /v1/trade/score`. No LLM keys. A successful run can still contain unavailable or stale scores. |

#### Score sync failures

Each `sync-actual-scores` run reprocesses every completed week. A week ESPN hasn't finished fails the run with a reason such as `ESPN professional statistics are not official` or `NFL games are missing or not final`. Earlier weeks stay committed.

- Wait for the next scheduled run. Friday's run catches a Tuesday miss. On Tuesday the failed step doesn't hold up the chain, so the projection refresh, lineup, waivers and rumor actions still run.
- Don't force a week with `--week`. It applies the same completeness checks.
- A success that logs no `Persisted ... week=N` for the week that just finished means ESPN hadn't rolled its scoring period yet.

### Launcher chain past max duration

The scheduler ended a chain run because it outlasted the chain's `max_duration` (8 hours for `tuesday-weekly`), and skipped its unstarted steps. Look at the chain's `run_log` rows (`chain_root_id` equals the root's `id`) for the step that was slow or never started.

## How do I check the launcher live?

```bash
kubectl logs deploy/fantasy-job-launcher -n <namespace> --tail=100
kubectl get jobs -n <namespace> -l fantasy.job --sort-by=.metadata.creationTimestamp
kubectl logs -n <namespace> -l fantasy.job=<job> --tail=200
```

`GET /v1/jobs` lists the catalog with each job's latest run and any pause. `GET /v1/launcher/health` reports the heartbeat and queue depths. `GET /v1/activity/runs/<run id>` shows one run. Launched Kubernetes Jobs are removed a day after they finish, so use `run_log` and Loki (`{namespace="<namespace>", pod=~"<job>-.*"}`) for older runs.

After you change the catalog or the rules:

1. Apply the change, then check the launcher log for `Launcher started with <n> jobs`. A changed catalog rolls the launcher through the hashed ConfigMap.
2. Check that Grafana lists the launcher rules and none of the UIDs in `delete-orphaned-alert-rules.yaml`.
3. Compare `run_log` with the [schedule inventory](schedules.md) over the next scheduled slots.

## How do I test and extend the alerts?

Removing a rule's file doesn't remove the rule: Grafana keeps a provisioned rule until a `deleteRules` entry names its UID. List the UID in `charts/fantasy/files/telemetry/delete-orphaned-alert-rules.yaml` in the same change that drops the rule, or it keeps firing on no data.

- `./tests/launcher_alerts/run.sh` loads the committed SQL into a disposable `postgres:16` container and asserts fire and no-fire cases for every rule, including the generated ones rendered from a fixture catalog. It needs Python with PyYAML and Docker.
- `python3 -m unittest tests.test_generate_launcher_alerts` checks that the committed rules match the catalog.
- The `Job catalog` workflow replays `live-games` inside the pinned core image against the season in `tests/fixtures/nfl-schedule-2026.csv`. It fails on a game not watched from kickoff, a start on a day without games, a gap while a kickoff time is unknown, or a run that reaches its deadline. `scripts/replay-live-games.py` documents the command that regenerates the fixture and the local run.

To add a job:

1. Add it to `charts/fantasy/files/catalog.yaml`.
2. Run `python3 scripts/generate-launcher-alerts.py` and `python3 scripts/generate-schedules.py`, and commit the result. CI fails on a stale rule or inventory.
3. Add its row to [What each job depends on](#what-each-job-depends-on).

## Related

- [Tuesday schedule and refresh horizon](cronjob-schedule-order.md)
- [Application outcomes and trade jobs](cronjob-application-outcomes.md)
- [Schedules](schedules.md)
- [Job launcher](/overview/job-launcher)
