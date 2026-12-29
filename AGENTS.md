# ha-gym-tracker

A Home Assistant **custom integration** (`custom_components/gym_tracker/`) that turns a calendar of workout events into sensors (all-time total sessions, sessions this year, day streak, cost per session, a per-year stats table), plus zone-based auto-detection that creates those calendar events without any manual logging.

## Architecture

Everything is event-driven through a `DataUpdateCoordinator` with `update_interval=None` — there is no polling. A refresh is triggered by:

- The tracked `person` entity entering or leaving a configured gym `zone` (a 5-minute debounce on entry, none on exit — matching the zone-detection automations this integration replaces).
- The configured `calendar` entity's native `calendar.add_event` / `calendar.remove_event` events, so a manually-added calendar entry (a walk, a gym visit typed in by hand) is picked up the same way an auto-detected one is.
- A daily tick just after midnight, so the streak sensor actually decays to 0 the day after a missed day instead of staying frozen until the next calendar change.

Every sensor's actual math lives in `calculations.py`, which has zero Home Assistant imports on purpose — it's what `tests/test_calculations.py` exercises directly, no HA test harness needed.

## Caching

Calendar data older than ~3 months is treated as immutable and folded into a `homeassistant.helpers.storage.Store`-backed cache (`{cutoff, gym_sessions_before_cutoff, gym_sessions_by_year_before_cutoff}`) rather than re-fetched on every refresh. Every refresh only queries `calendar.get_events` for `[cutoff, now]`; the daily tick is what advances `cutoff` forward and folds the newly-immutable window into the cache. The `gym_tracker.rebuild_cache` service resets `cutoff` to the epoch and forces a full recompute — the escape hatch for the one real risk here: editing or deleting a calendar event older than the cutoff silently desyncs the cache otherwise, since nothing else re-checks that range.

## Config vs. options

The config flow (`calendar_entity`, `tracked_person`, `gym_zones`) has no defaults — this is meant to be a generic, shareable integration, not one hardcoded to any specific household's entities. Cost is tracked separately, per month (`entry.options["monthly_costs"]["YYYY-MM"]`), since it's billed monthly and can change mid-year. Every month since tracking began that has no cost entry raises its own fixable issue via `homeassistant.helpers.issue_registry` (see `repairs.py` and `coordinator._sync_missing_cost_issues`/`calculations.months_missing_cost`) rather than just leaving `sensor.gym_cost_per_session` silently unavailable — checking only the current month would let a gap go unnoticed forever the moment the month rolls over, which is exactly what happened before this was added. The fix flow and the options flow share the exact same form (`config_flow.monthly_cost_schema`) so they can't drift apart.

## Where this deploys

This integration's code goes to `/config/custom_components/gym_tracker/` on whatever machine runs Home Assistant, installed as a HACS custom repository (`hacs.json` has no `zip_release` — HACS archives whatever's on `main` directly, no build/release step needed).

## Legacy entity_ids

`sensor.gym_sessions_total`, `sensor.gym_session_streak`, and `sensor.gym_cost_per_session` deliberately match the entity_ids from the AppDaemon apps this integration replaces (`_attr_has_entity_name = False` with a name that slugifies to the same id), so existing dashboards keep working across the migration. `binary_sensor.gym_session_ongoing` is new — it replaces `input_boolean.gym_session_ongoing` from the old zone-detection automations, and carries a `session_start` attribute for a possible future iOS Live Activity automation to use. `sensor.gym_sessions_this_year` is also new — the AppDaemon apps never exposed a year-scoped count, only the all-time total, which is what led dashboards to bind a "this year" tile to `sensor.gym_sessions_total` by mistake.

`sensor.gym_yearly_stats` is a table-shaped sensor: its state is just the number of tracked years, and the real data lives in two attributes, both meant for a dashboard table card such as HACS's `flex-table-card` (its `attr_as_list` column option expands a list-valued attribute into rows). `years` is a list of `{year, sessions, avg_per_week, total_cost, cost_per_session}` dicts, newest year first; per-year `total_cost`/`cost_per_session` come from summing whatever `monthly_costs` entries fall in that year, and are `null` for a year with no cost data at all rather than reporting a misleading `0`. There's no per-year longest-streak column — years older than the cache-fold cutoff are stored as plain counts, not individual dates, so there's nothing to compute a streak from. `payments` is the raw monthly log as a list of `{year, month, cost}` dicts, newest month first -- one row per `monthly_costs` entry, for a payment-history table on the dashboard.

`sensor.gym_weekly_sessions` is the same table-sensor pattern applied to a trend chart instead of a table: its state is the total session count across the window, and its `weeks` attribute is a list of `{week_start, sessions}` dicts (ISO Monday-start weeks, oldest first, `WEEKLY_CHART_WEEKS` of them) for a card like `apexcharts-card`'s `data_generator` to plot. The most recent row is the current, still-in-progress week rather than stopping at the last completed one. It reuses the same in-memory `gym_dates_after_cutoff` set the coordinator already fetches for the streak calculation rather than issuing a separate `calendar.get_events` call -- safe because `WEEKLY_CHART_WEEKS` is kept comfortably under `CACHE_FOLD_AFTER_DAYS / 7`, so that set is guaranteed to already cover the whole window.

## Device grouping

Every entity attaches to one shared "Gym Tracker" device (`GymTrackerCoordinator.device_info`, a `DeviceEntryType.SERVICE` device since nothing here corresponds to physical hardware) so they show up together on one device page instead of a flat, ungrouped entity list. This is safe alongside the legacy entity_id/name matching above: `entity_id` is pinned explicitly per entity regardless of device, while the friendly_name is the device name followed by the entity's own `_attr_name` ("Gym Tracker Gym sessions total"). Home Assistant composes it that way for every entity on a device, including those with `_attr_has_entity_name = False` (both verified in `tests/test_setup.py`). The prefix shows wherever a dashboard card has no name of its own.

## Integration structure

```
custom_components/gym_tracker/
  __init__.py       # entry setup/unload, registers the rebuild_cache service
  manifest.json      # domain, config_flow: true
  const.py           # DOMAIN and shared constants
  calculations.py     # pure logic: streak, date dedup/filtering, cost math -- no HA imports
  coordinator.py      # event-driven DataUpdateCoordinator: zone detection, calendar listening, daily tick, caching
  config_flow.py      # setup form + options flow (monthly cost) + the shared schema repairs.py reuses
  repairs.py          # fix flow for the "missing current month's cost" issue
  sensor.py            # the total/this-year/streak/cost/yearly-stats/weekly-sessions sensors
  binary_sensor.py     # session-ongoing sensor
  services.yaml         # rebuild_cache service definition
```
