# petsafe-smart-feed

A Viam module for PetSafe Smart Feed automatic pet feeders. Wraps the
[petsafe-api](https://github.com/ThomasHFWright/petsafe-api) library so
you can dispense food and read battery / food-level status from any
Viam machine.

Exposes a single Generic component (`viam:petsafe:smart-feed`) that
accepts commands via `do_command`.

Tested against the PetSafe Smart Feed 2nd generation (PFD00-16828). The
underlying library also supports ScoopFree and Smart Door devices;
this module currently exposes only the feeder.

Schedules are stored in a local state file on the Pi. A background
loop ticks once a minute and fires schedules whose time has arrived,
using PetSafe's ad-hoc `feed()` API to dispense. If the Pi is offline
at a scheduled fire time, the meal is missed (up to `catch_up_within_min`).

## Prerequisites

1. A PetSafe Smart Feed linked to a PetSafe account.
2. A machine (e.g. a Raspberry Pi) running `viam-server`.
3. Access tokens for your PetSafe account — see below.

## Getting tokens (one-time)

PetSafe's cloud API uses AWS Cognito with an email-code login flow.
Run this once on any machine with Python (your laptop is fine). On
macOS with Homebrew Python, use a throwaway venv to sidestep PEP 668:

```bash
python3 -m venv /tmp/petsafe-venv
/tmp/petsafe-venv/bin/pip install petsafe-api
/tmp/petsafe-venv/bin/python -m petsafe your.email@example.com
# Check your email for a 6-digit code, paste it in.
# The command prints id_token, refresh_token, access_token.
```

Copy the three tokens — they go directly into the component config
below. You can delete the venv when you're done.

## Configuration

```json
{
  "name": "feeder",
  "type": "generic",
  "model": "viam:petsafe:smart-feed",
  "attributes": {
    "email": "your.email@example.com",
    "tokens": {
      "id_token": "...",
      "refresh_token": "...",
      "access_token": "..."
    },
    "feeder_id": "optional-specific-feeder-id",
    "target_meal_cups": 1.25,
    "grams_per_cup": 113,
    "catch_up_within_min": 30,
    "state_path": "~/.viam/petsafe-smart-feed-state.json"
  }
}
```

- `feeder_id` — optional. Omit if you only have one feeder on the
  account (module picks the first).
- `target_meal_cups` — the amount `feed_now` dispenses when no `cups`
  is passed. Without it, `feed_now` requires `cups`.
- `grams_per_cup` — optional. Weight of one cup of your kibble, echoed
  in `status` so dashboards can show estimated grams next to cups.
  Measure it by weighing one dispense: grams ÷ cups.
- `catch_up_within_min` (default 30) — after a scheduled fire time, how
  many minutes late we'll still fire the meal. Past that, we log a
  missed feed and move on.
- `state_path` (default `~/.viam/petsafe-smart-feed-state.json`) —
  where schedules and pause state persist.

On first boot of v2+, the module deletes any pre-existing schedules
from PetSafe's cloud and stamps the state file with `schema_version: 2`.
Local schedules start empty; re-add through the dashboard once `status`
reports `migrated: true`.

## Commands

All commands are dispatched via `do_command`.

### Feed

```json
{ "command": "feed", "cups": 0.5, "slow": false }
```

`cups` is in cup units. PetSafe internally rounds to 1/8-cup increments;
the smallest possible dispense is 0.125 cups.

`slow` is optional. Omit it (or pass `null`) to defer to the feeder's
own `slow_feed` setting. Pass `true` or `false` to override for this
one call only.

### Feed now

```json
{ "command": "feed_now", "cups": 1.5 }
```

Dispenses `cups` immediately, or `target_meal_cups` when `cups` is
omitted, honoring the feeder's slow-feed setting. `cups` is rounded to
the nearest 1/8 cup (minimum 0.125), and the response's `fed_cups` is
the rounded amount. Refuses if a feed was recorded in the last 15
minutes.

### Status

```json
{ "command": "status" }
```

Response includes the feeder state plus the local schedule list and
pause state:

```json
{
  "food_state": 0,
  "food_low_status": 0,
  "battery_pct": 87,
  "is_connected": true,
  "target_meal_cups": 1.25,
  "is_slow_feed": true,
  "paused": false,
  "grams_per_cup": 113,
  "schedules": [ ... ],
  "pause_until": null,
  "migrated": true,
  "cached": false
}
```

### Schedule list

```json
{ "command": "schedule" }
```

Returns the local schedule list:

```json
{
  "schedules": [
    {
      "id": "a1b2c3d4",
      "name": "Breakfast",
      "time": "07:00",
      "cups": 1.25,
      "days_of_week": [0, 1, 2, 3, 4],
      "enabled": true,
      "skip_next_fire": false,
      "delayed_until": null,
      "last_processed_at": "2026-09-18T11:00:03+00:00",
      "last_fired_at": "2026-09-18T11:00:03+00:00"
    }
  ]
}
```

### Add schedule

```json
{
  "command": "add_schedule",
  "schedule": {
    "name": "Breakfast",
    "time": "07:00",
    "cups": 1.25,
    "days_of_week": [0, 1, 2, 3, 4],
    "enabled": true
  }
}
```

`days_of_week` is a list of integers 0..6 (Mon..Sun). Empty or omitted
= every day.

### Modify schedule

```json
{
  "command": "modify_schedule",
  "schedule": { "id": "a1b2c3d4", "cups": 1.5 }
}
```

Any subset of fields; missing ones are preserved.

### Delete schedule

```json
{ "command": "delete_schedule", "id": "a1b2c3d4" }
```

### Enable / disable a schedule

```json
{ "command": "set_schedule_enabled", "id": "a1b2c3d4", "enabled": false }
```

Disabled schedules don't fire.

### Skip the next fire

```json
{ "command": "skip_next" }
```

Sets `skip_next_fire: true` on whichever schedule is up next. That
schedule's next fire is a no-op; the flag then clears.

Or target a specific schedule:

```json
{ "command": "set_skip_next", "id": "a1b2c3d4", "skip": true }
```

### Delay the next fire

```json
{ "command": "delay_next", "hours": 1 }
```

Sets `delayed_until` on the next schedule. Fires once at the new
time, then the flag clears.

### Pause / resume all schedules

```json
{ "command": "pause_schedule", "paused": true }
```

Global pause. No schedules fire while paused. `feed_now` still works.

### Pause until

```json
{ "command": "pause_until", "until": "2026-09-25T12:00:00" }
```

Naive datetimes are interpreted as machine local time. The background
loop clears the pause automatically once the time passes.

### Last feeding

```json
{ "command": "last_feeding" }
```

Returns the most recent `FEED_DONE` event from PetSafe's message log.
Cached for 5 minutes.

## Rate limiting

PetSafe locks your account if you make data reads more than once per
5 minutes. Read responses (`status`, `schedule`, `last_feeding`) are
cached to stay under that limit. Writes are not rate-limited.

## Development

```bash
make setup           # create venv, install deps
make lint            # ruff
make module          # build module.tar.gz for upload
```

## Releases

`main` auto-releases: every merge to `main` bumps the patch version
(`v0.0.N` → `v0.0.N+1`), tags the commit, and uploads the tarball to
the Viam module registry.
