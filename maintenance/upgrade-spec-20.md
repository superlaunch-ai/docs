# Upgrade to spec 20 (operators)

This page is for the operator who deploys the spec 20 Launcher change. It is not
published (`maintenance/` is in `.mintignore`). Spec 20 removes template versions,
Destination revisions, retry, replacement, promotion, the hold status and the
"new content" Lane trigger. The migrations convert the stored data one time.

## Before the deploy

1. Release `superlaunch-core`. Bump it in `api`, `mcp`, `rules-engine-workers` and
   `launcher-workers` (the Launcher workers have their own repository since 2026-12-08).
2. Let running launches finish. The migration cancels each launch that is still
   scheduled, held, preparing, blocked or running (code `cancelled_by_upgrade`).
3. Pause the dispatcher for the time of the migration.
4. Terminate the open Temporal workflows of the old shape (namespace `rules`):
   - `launcher:<id>`
   - `launcher:<id>:resume:<v>`
   - `launcher-close:<id>:<v>`
   - `launcher-launcher_*` and `launcher-supply:*`
   - `launcher-lane:<id>-run`

## Deploy

1. Run the migrations `20261208_01`, `20261208_02` and `20261208_03`, in this order.
   Only the database owner runs them.
2. Deploy the worker.
3. Delete the pending outbox rows of kind `launcher_lane_supply`.
4. Make the Lane schedules again. Do one of these:
   - Write one `launcher_lane_schedule` outbox row per Lane. The payload is
     `team_id`, `account_id` and `lane_id`. The key is
     `launcher-lane:{id}:{lock_version}`.
   - Or delete all `launcher-lane:*` Temporal Schedules and save each Lane again.
5. Start the dispatcher again.

The Launcher workers now use their own Temporal namespace, `launcher` (AutoRules keeps
`rules`). Create it with a retention of 168 hours. Then run
`superlaunch-launcher-migrate-namespace --dry-run` and `--apply` from the Launcher
workers image before the workers start. It moves the Lane schedules and the waiting
launches from `rules` to `launcher`. The deployment runbook (`LAUNCHER.md`, "Own Temporal
namespace") has the commands, the checks and the way back.

On QA, write the Lane schedule outbox rows after the migration. While the worker and
the dispatcher stay stopped, the rows only wait in the queue.

## What the migrations change

- Launches: `completed`, `failed` and `cancelled` keep their status. `skipped` and
  `draft` launches are deleted. `scheduled`, `on_hold`, `preparing`, `blocked` and
  `running` become `cancelled` with code `cancelled_by_upgrade`.
  `reconciliation_needed` becomes `failed` with code `cleanup_failed`. No converted
  launch has a plan. `launcher_launched_objects` is filled from the confirmed create
  entries in Activity.
- Templates: each template keeps one row with the config of its latest version. The
  identity (Page and Instagram account) comes from the newest Lane or launch that used
  the template. A template with no such Lane or launch is archived with the Page
  "unknown", and it cannot be restored until somebody chooses a Page. The history
  gets one entry "Migrated from version N".
- Destinations: each Destination keeps one row. Its old revisions become history
  entries.
- Lanes: the `calendar` trigger becomes `schedule`. `manual` stays `manual`. A Lane
  with the `supply` trigger becomes `manual` and `paused`, with a history entry
  "Trigger 'new content' removed". `starts_from` is empty (all matching content), and
  "Exclude already launched" is on when the Lane did not allow its own repeats.
- Conversion fields (`adset.conversion`) are removed from templates, launches and
  Lanes.

## For MCP clients

The removed tools disappear from the tool list: template versions, retry,
replacement candidates, promotion sources, targets, source details, run operations and
results content. The docs tool catalog is already updated.

## Checks after the deploy

1. A new launch from a template reaches `completed`, and its Activity entry lists the
   Meta objects with Ads Manager links.
2. A Lane with "On a schedule" has `next_run_at` set.
3. "Run now" on a Lane makes one launch, or one Lane run entry with "Nothing to
   launch".
