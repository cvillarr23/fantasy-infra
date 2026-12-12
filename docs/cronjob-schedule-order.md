---
title: Tuesday schedule and refresh horizon
description: How the tuesday-weekly chain orders the Tuesday jobs, when the other recurring jobs run, and how the projection and VORP refresh fans out by week.
sidebar_position: 9
---

Use this page to see the dependency order of the Tuesday jobs, when the trade jobs and refreshes run, and how the projection and VORP refresh behaves when a week fails. For triage, start at [Job alerts](cronjob-alerts.md).

## How do the Tuesday jobs run?

The launcher's `tuesday-weekly` chain (`charts/fantasy/files/catalog.yaml`) starts at 16:00 America/Chicago each regular-season Tuesday, which is 21:00 UTC in daylight saving time and 22:00 UTC in standard time. Each step starts when its parent ends, so a slow step delays the rest instead of overlapping them. The generated [schedule inventory](schedules.md#chain-tuesday-weekly) draws the chain from the catalog.

```mermaid
flowchart LR
    A[sync-league<br/>16:00] -->|success| B[metrics-extractor]
    A -->|finish| H[espn-ownership-sync]
    B -->|success| C[sync-actual-scores]
    C -->|finish| D[projections-refresh]
    H -->|finish| D
    D -->|finish| E[lineup-optimizer<br/>by 19:15]
    E -->|finish| F[waiver-trigger<br/>by 20:30]
    F -->|finish| G[rumor-action-trigger<br/>by 21:45]
```

| Edge | Behavior |
|---|---|
| `success` | Data steps. The step runs only if its parent succeeded. Otherwise it's skipped (`dependency_failed`), and so is every `success` step after it. |
| `finish` | The refresh and the acting steps. The step runs once its parent ends, whatever its status. A failed ingestion still refreshes projections and still sets the lineup. |
| `latest` | Lineup, waivers and rumor actions start by 19:15, 20:30 and 21:45 even if their parent is still running. |

The chain ends after 8 hours (`max_duration`) and skips any step that hasn't started. On Tuesday, the refresh's own 18:00 slot and the rumor action's 21:45 slot are skipped (`chain_step`) while the chain covers them. If the chain skipped the refresh, the 18:00 slot still runs it. `rumor-action-trigger` has a 15-minute deadline.

## When do the other recurring jobs run?

All times are America/Chicago.

| Job | When | Notes |
|---|---|---|
| `sync-league` | Daily 07:30 in the regular season, and first in Tuesday's chain | The only scheduled place rosters refresh after a draft, trade or waiver |
| `espn-ownership-sync` | Daily 17:45, and in the chain after `sync-league` | Stores ESPN's current-only ownership snapshot for the upcoming week, so each day's 18:00 refresh sees same-day ownership. It uses `finish` edges, so a failed fetch blocks nothing. |
| `sync-actual-scores` | In the chain, and Friday 10:00 | Mirrors ESPN player actuals into existing `weekly_stats` rows. Friday stores any week Tuesday couldn't (stats not official, a postponed game) and ESPN's stat corrections. With its 1-hour `catch_up` and both attempts, it ends by 12:00, before Friday's trade jobs. |
| `ros-projections-refresh` | Daily 04:30 | Runs `draft_prep_refresh --rest-of-season`: every week from four weeks ahead through the last fantasy playoff week, in sequence, with a 90-minute deadline and a 30-minute `catch_up`. It ends by 06:30 at the latest, before the 07:00 trade candidates. It needs `ESPN_LEAGUE_ID` and exits 1 without it. Until `sync-league` has stored `playoff_settings`, it logs "No synced playoff settings" and exits 0. |
| `injury-sync` | Daily 06:45, and Wednesday and Friday 12:15 | Runs ahead of every `trade-candidates` slot |
| `trade-candidates` | Daily 07:00, and Wednesday and Friday 12:30 | See [the schedule below](#trade-candidate-schedule-and-verification) |
| `trade-scan` | Wednesday and Friday 13:00 | Follows the previous evening's refresh and the 12:30 candidate run |
| `lineup-optimizer` | Thursday 10:30 and 18:30, Saturday 10:45, Sunday 07:00, 10:45, 14:15 and 18:30, Monday 18:30 | Re-checks the lineup before each game window. None on Tuesday, where the chain step runs it. See the [weekly order](schedules.md#read-the-weekly-order). |
| `projections-refresh`, `rumor-action-trigger` | Daily 18:00 and 21:45 | Also run on other days. Rumor actions also run after each digest, on `rumor.signal_created`, and the chain step waits for an event run still in flight. |

## Trade-candidate schedule and verification

`trade-candidates` runs `python -m src.jobs.trade_candidates` on two schedules: daily at 07:00 and Wednesday and Friday at 12:30, both America/Chicago across DST. It resolves the upcoming week from the configured season and takes no week argument. The core API image must contain the trade-candidate module, and its startup migrations must have created `trade_candidate_runs` and `trade_candidates`. The job uses `CORE_IMAGE`, the digest the API Deployment runs.

| Setting | Value |
|---|---|
| Overlap | `forbid`, shared by both slots |
| Deadline | 25 minutes |
| Retries | None, so the league-wide scoring is never replayed near a scan |
| 12:30 slot | Allows 2 minutes of start delay, including time queued behind the pod cap. That leaves 3 minutes of headroom before 13:00. |
| 07:00 slot | Allows an hour, since nothing depends on its exact start |
| A slot that can't start in time | Ends `skipped (expired)` |

Scheduling provides spacing, not a success dependency: a failed refresh or candidate run doesn't stop the scan.

To verify a run, read the pod logs (`kubectl logs -n <namespace> -l fantasy.job=trade-candidates --tail=200`) and the `trade-candidates` row in `run_log`. Check that a fresh stored candidate run for the upcoming week lands before each scan. An unresolved week or unavailable trade context exits 1 and fires the [run-failed alert](cronjob-alerts.md#launcher-run-failed). The offseason exits successfully without writing candidates. The alert doesn't guarantee candidates are ready by 13:00.

## Projection and VORP refresh horizon

`projections-refresh` runs daily at 18:00 and in Tuesday's chain. It fans out into one child run for each of the upcoming week and the three weeks after it (`week_offset` 0 to 3), each in its own pod. See [Fan-out](/overview/job-launcher#fan-out).

```mermaid
flowchart LR
    P[projections-refresh<br/>parent] --> C0[child week_offset=0]
    P --> C1[child week_offset=1]
    P --> C2[child week_offset=2]
    P --> C3[child week_offset=3]
    C0 --> R[Parent result]
    C1 --> R
    C2 --> R
    C3 --> R
```

| Case | Behavior |
|---|---|
| Concurrency | Children are ordinary runs, so the pod cap bounds how many run at once |
| Retries | `max_attempts` is 1 for each child. The next daily run refreshes every week again. |
| Deadline | 1 hour per child |
| A child fails | The other children still run. The parent ends `failure` with `fan_out_failed` once none is pending. |
| Alert | The failed child's own `run_log` row reports through the [run-failed alert](cronjob-alerts.md#launcher-run-failed). The parent's `fan_out_failed` is quiet. |
| In the chain | The parent is the step, so lineup waits for every child to end, up to 19:15 |

Writes from a completed week stay committed and usable even when another week fails. Steps commit independently, so a failed week can keep partial writes. To recover, investigate the failed child and let the next daily run refresh the horizon.

### What to read in the logs and dashboard

- Each child is a row in `run_log` with the parent as `parent_run_id`, so its status shows which week failed.
- The parent's status covers the whole horizon, not individual-week readiness.

### Future-week data

Future-week rows feed two consumers when they exist: the lineup optimizer's target-week source (when rostered non-kicker, non-defense VORP exists) and the waiver service's exact-week pools. They refresh daily, but a failed refresh can leave older rows in place.

- An empty upstream response is a successful no-op. It isn't permission to copy another week's VORP or invent projections.
- A week with no rows stays unscored by the trade scorer.
- Sleeper ingestion doesn't remove previously written skill-player rows when a later response is empty.
- ESPN ingestion deletes matched kicker and defense rows for the target week whose projections are no longer present.

### Verify a change

| Check | How |
|---|---|
| Chain edges, `latest` times, roster-sync placement and DST coverage | `python3 -m unittest tests.test_launcher_manifests tests.test_weekly_schedules` |
| A scheduled run, read-only | Check that the target week completes before the Tuesday consumers, compare each week's ingestion and VORP counts, and inspect the scorer's per-week coverage |
| Provider availability | Check for nonempty Sleeper `stats.pts_ppr` and ESPN `kona_player_info` projected stats for the target period, not player counts alone |

:::warning[Use read-only provider requests]
Ingestion commands write to the database. When you investigate provider availability, print counts and week identifiers only, never session credentials.
:::

## Limitations

- A successful but partial ingestion isn't retried. A later correction needs another VORP rebuild before decisions that depend on it use the corrected data.
- The launcher's run-failed alert doesn't detect a successful partial ingestion. Check ingestion counts and the refresher's logs before you trust a run's data.

## Related

- [Job alerts](cronjob-alerts.md)
- [Schedules](schedules.md)
- [Job launcher](/overview/job-launcher)
