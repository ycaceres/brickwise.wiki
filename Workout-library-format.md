# Workout library format

To add or tweak workouts, edit only [`data/library.json`](https://github.com/training-bricks/training-bricks.github.io/blob/main/data/library.json); the page reads it on load. The library has two parts:
- each **type** generates one workout per duration in `durations` and per level in `levels`;
- the **featured** workouts (`featured`) are fixed, written step by step.

A type or featured workout with `"sport": "ride"` is a bike workout. Its warm-up and cool-down come from `defaults.ride`.

## Segment (one step), used everywhere

| Field | Example | Meaning |
|---|---|---|
| `dur` | `"2m"`, `"1m30s"`, `"90s"` | duration |
| `pace` | `72`, `[104, 108]` | % of threshold pace (a range is a ramp if `"ramp": true`) |
| | `"Z2"` | profile pace zone |
| | `"12:00"` | fixed pace in min/km (does not depend on the profile) |
| `power` | `65`, `[56, 62]` | bike workouts: % of FTP (a range is a ramp if `"ramp": true`) |
| | `"Z2"` | profile power zone |
| `hr` | `"Z2"` | target HR zone |
| `hrBy` | `"incline"` | the HR target moves the incline instead of the speed |
| `test` | `true` | step of the threshold test ramp |
| `incline` | `5` | incline in % (without it the base incline is used) |
| `lock` | `true` | HR does not change the speed (it is only the goal) |
| `ramp` | `true` | pace (or power) goes from the first to the second value |

## Type

```json
{
  "id": "vo2", "name": "VO2max intervals", "description": "…",
  "sport": "ride",                                               // optional: a bike workout (default: run)
  "hrControl": true,                                             // optional: HR can steer it
  "warmup": { "dur": "10m", "pace": [70, 80], "ramp": true },   // optional; if missing, the one in "defaults"
  "warmup30": { … },                                             // optional, for 30 min
  "cooldown": null,                                              // null = no cooldown
  "levels": { "1": { …recipe… }, "2": { … }, … }
}
```

## Recipes (`kind`)

- **`"continuous"`:** `main` (a segment without `dur`) fills the time. An optional `finish` with `reps`, `work` and `recovery` goes at the end (strides).
- **`"intervals"`:** `work` and `recovery`.
  - Without `reps`, as many as fit (up to `maxReps`); with `reps`, a fixed number.
  - Leftover time lengthens the warm-up and the cooldown.
- **`"incline-ramp"`:** fixed `pace`. The incline goes from `from` to `to`, adding `step` every `every`, and holds at the top until the end. `hr` is the goal (speed does not change).

Options on any recipe:
- **`summary`** replaces the automatic summary ("6 × 3′ at 104–108 % · 2′ easy").
- **`byDuration`** adjusts the level for one duration: `"byDuration": { "30": { "reps": 2, "work": { "dur": "7m" } } }`.

A level can override the type's `hrControl`.

## Featured

Fields:
- `id`, `name`, `description`;
- `type`, `minutes`, `level` (for the filters);
- optional `sport` and `hrControl`;
- `steps`, a list of segments. `"warmup": true` and `"cooldown": true` mark the warm-up and the cooldown.

## Checks

`npm test` checks:
- that every combination lasts what it says;
- that hard work grows with the level in interval sessions;
- that the bike types build for every duration and level.
