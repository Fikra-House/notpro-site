# Native Training File Specification (`.notprotraining`, Versions 1–4)

Save one UTF-8 JSON document with the `.notprotraining` extension. Use the schema for its version, then check references and review the import in NotPro.

Use these Draft 2020-12 schemas.
- [schemas/native-common.schema.json](https://notpro.app/schemas/native-common.schema.json)
- [schemas/native-v1.schema.json](https://notpro.app/schemas/native-v1.schema.json)
- [schemas/native-v2.schema.json](https://notpro.app/schemas/native-v2.schema.json)
- [schemas/native-v3.schema.json](https://notpro.app/schemas/native-v3.schema.json)
- [schemas/native-v4.schema.json](https://notpro.app/schemas/native-v4.schema.json)

Keep all five schema files together for relative `$ref` links. Supply all required arrays and strings, even when a permitted array or notes field is empty. Use the lowest version that carries the complete prescription.

---

## 1. Root envelope and versions

| Version | `kind` | Root required keys | Optional root keys | Scope |
|---|---|---|---|---|
| `1` | `"routine"` (1 routine) or `"collection"` (2–20 routines) | `format`, `version`, `kind`, `activities`, `routines` | *(none)* | Routines only |
| `2` | `"routine"` (1) or `"collection"` (2–20) | `format`, `version`, `kind`, `activities`, `routines`, `modifications` (1–20) | *(none)* | Routines + exact modification deltas |
| `3` | `"template"` | `format`, `version`, `kind`, `activities`, `routines` (0–20), `template` | `modifications` (0–20) | One weekly template or repeating cycle |
| `4` | `"program"` | `format`, `version`, `kind`, `activities`, `routines` (0–20), `program` | `modifications` (0–20) | One draft program with phases, tracks, and templates |

- `format` is always `"notpro.training"`.
- Version numbering is independent of the exercise catalog version.
- Canonical authoring should omit absent optional fields (except when an explicit clear is intended inside an override wrapper). Do not add private or vendor extension fields expecting preservation.

---

## 2. Document-wide tables and reference scopes

### Document IDs
- `activities[].id`, `routines[].id`, and `modifications[].id` are **positive integers** (`>= 1`) unique within their respective top-level arrays. For reproducible round trips, number each table from 1 within each file. Order activities by first use across routine rows, then checklist-only links and variant-only references. Sparse IDs can resolve on import but fail an exact re-encoding check.
- Every activity defined in `activities` **must be referenced** at least once (by a routine exercise row, a checklist item, or a modification replacement/addition/checklist), and every activity reference must point to an existing entry in `activities`. Unused or dangling activity definitions are rejected.
- `catalogID` values across `activities` must be unique (a bundled catalog activity cannot appear twice).

### Activity record (`activities[]`)

Include `id`, `name`, `aliases`, `category`, `equipment`, `primaryMuscles`, `secondaryMuscles`, `movementPatterns`, `trackingMetrics`.

Optional fields include `catalogID`, `contexts`, `tags`, `unilateral`, `supportedMetrics`, `convention`, `equipmentConfiguration`, `instructions`.

- **Bundled official activity** · Copy one exercise object from the [Exercise Library](https://notpro.app/exercises-v21.json) and add a positive document `id`. Keep its `catalogID`. Omit `instructions`. Automatic matching on import succeeds only when the recipient's catalog entry has the same `catalogID` and compatible `trackingMetrics`, `supportedMetrics`, `convention`, `equipmentConfiguration`, `unilateral`, and `contexts`.
- **Custom activity** · Omit `catalogID`. The athlete must supply the custom definition. It may include `instructions` (string). During import review, the athlete chooses to match an existing compatible local activity or create a new local custom activity.
- Tag fields (`equipment`, `primaryMuscles`, `secondaryMuscles`, `movementPatterns`, and `catalogID`) must match `^[a-z][a-z0-9]*(?:_[a-z0-9]+)*$`.

### Routine record (`routines[]`)

Include `id`, `name` (no leading/trailing whitespace), `notes`, `exercises`, `groups`.

Optional fields include `warmup`, `recovery`.

- **Exercise row (`exercises[]`)**
  - Include `activity` (document activity ID), `notes`, `sets`.
  - Optional fields include `restSeconds` (nonnegative seconds), `group` (routine-local group ID), `selectedMetrics` and `measurementConfig`. Supply distinct supported metric keys or omit the selection to inherit `trackingMetrics`.
- **Target set (`sets[]`)**
  - Include `kind` (`"working"` or `"warmUp"`), `measurements` (array of `{ "key", "value", "canonicalUnit", "isReference"? }`).
  - Optional fields include `restSeconds` (nonnegative seconds).
  - For a reference starting load use `isReference` set to `true` on that measurement. Omit the flag for ordinary prescribed targets. Never substitute a past result. Each measurement key must be unique in its set and included in the active metrics. Canonical units are mandatory and validated against each metric key (see [Catalog and Measurement Reference](https://notpro.app/docs/ai/catalog-and-measurements.md)).
- **Group (`groups[]`)**
  - Include `id` (positive integer unique within this routine).
  - Optional fields include `kind` (`"superset"` or `"circuit"`), `name`, `roundRestSeconds`, `acceptedUnequalCounts`, `classificationUnknown`.
  - Every group ID must be referenced by **at least 2** exercise rows in the same routine, and every row `group` must exist in `groups`. An ID-only group (with `kind` and all other optional fields omitted) represents a legacy superset.
- **Checklist (`warmup` / `recovery`)**
  - Include `name`, `description`, `category`, `notes`, `activities` (non-empty array).
  - Optional fields include `role` (defaults to `"warmup"`, specify `"recovery"` for recovery), `targetDuration` (nonnegative seconds).
  - Each item requires `name`, `kind` (`"checklist"`, `"repetitions"`, or `"duration"`), `notes`, and optionally `activity` (document activity ID), `repetitions` (integer `>= 0`, only when `kind == "repetitions"`), and `duration` (number `>= 0` seconds, only when `kind == "duration"`). Omitting `repetitions` or `duration` on a `repetitions`/`duration` item leaves the target optional. `0` is explicit.

### Adaptive measurement configuration (`measurementConfig`)
This optional object can appear on an exercise row or inside a modification override.
- `implementCount` (optional) · `1` or `2`.
- `resistanceEntryMode` (required) · `"perImplement"`, `"totalExternal"`, `"displayed"`, `"nominal"`, `"addedOnly"`, `"assistance"`, `"unknown"`, `"none"`.
- `repetitionConvention` (required) · `"standard"`, `"perSide"`, `"alternatingTotal"`, `"separateSide"`, `"unknown"`.
- `sideExecution` (required) · `"bothSidesInOneSet"`, `"separateSets"`, `"notApplicable"`, `"unknown"`.
- `origin` (required) · `"explicitAthlete"`, `"inheritedModification"`, `"inheritedRoutine"`, `"inheritedExerciseDefault"`, `"importedConfirmed"`, `"legacyAssumed"`, `"unknown"`.

Use compatible combinations.
- `standard` cannot pair with `bothSidesInOneSet` or `separateSets`.
- `perSide` cannot pair with `separateSets` or `notApplicable`.
- `separateSide` cannot pair with `bothSidesInOneSet` or `notApplicable`.
- `alternatingTotal` cannot pair with `separateSets`.

For a two-dumbbell row, preserve the catalog definition and set `implementCount` to 2. Use `perImplement` for the kg value of one dumbbell and `totalExternal` for the combined kg value. Use the confirmed counting and side settings. Configuration validation alone cannot establish what the athlete intended.

## 3. Version 2 — Reusable modifications

Version 2 requires a non-empty `modifications` array (1–20 deltas). Each patch must reference its own base.
- Include `id` (unique positive int), `base` (document routine ID), `name`, `icon` (`"slider.horizontal.3"`, `"bolt"`, `"leaf"`, `"clock"`, `"suitcase"`, `"dumbbell"`), `exercises` (patches), `additions` (new rows).
- Optional fields include `order` (array of row ordinals), `warmup` (override), `recovery` (override), `groups` (override).

An exercise patch needs `row`, `omitted`, `addedSets` and `sets`. A changed base set needs `set` and a `measurements` dictionary keyed by metric. Each new set needs a fresh `id` and its `target`. See the shared schema for optional changes.

### Override wrapper semantics (`{"value": ...}`)
Fields that distinguish **inherit** from **explicit clear** use an override wrapper.
- **Omit the property** -> inherit from the base routine.
- **`{"value": null}`** -> explicitly clear the inherited value (for example, `"rest": { "value": null }` clears a 90-second base rest).
- **`{"value": <newValue>}`** -> explicitly override with `<newValue>`.
- Setting `"rest": null` (without the wrapper) does **not** encode an explicit clear. It is treated as absent/inherited.

### Delta ordinal scoping
Count positions within each modification delta.
- **Base row ordinals** · `1...N` following the base routine's `exercises` array order. New rows in `additions` must use ordinals `> N` (unique).
- **Base set ordinals** · `1...S` running sequentially across all base `exercises[].sets[]`. New sets in `addedSets` and `additions[].sets` must use ordinals `> S` (unique).
- **Group ordinals** · `1...G` following the base routine's `groups` array order. New groups introduced by the modification use ordinals `> G`.
- Each `ExercisePatch.row` must target a base row (`1...N`), and each `SetPatch.set` must target a base set belonging to that specific row.

---

## 4. Version 3 — Weekly templates and repeating cycles

Version 3 (`"kind": "template"`) adds a `template` object.
- Include `name`, `summary`, `notes`, `sessions` (1–250 items for standalone v3).
- Omit `weeks` for a single week. The decoder accepts 1–12 labels. Use 2–12 for a repeating cycle.
- For each session in `sessions[]`
  - Include `weekday` (`1` = Sunday ... `7` = Saturday), `title`, `category` (`strength`, `plyometrics`, `sprint`, `sport`, `conditioning`, `mobility`, `recovery`, `other`), `notes`.
  - Omit `minuteOfDay` for flexible time. Omit `routine` and `modification` for a standalone session. Only `optional` set to true marks a session optional.
  - Optional fields include `week` (1-based index into `weeks`, **must be present if and only if `weeks` is present**), `minuteOfDay` (`0–1439` local wall time, no UTC offset), `plannedMinutes` (`0–1440`), `optional` (`true`/`false`), `routine` (document routine ID), `modification` (document modification ID belonging to that `routine`).
- Every entry in top-level `routines` and `modifications` must be referenced by at least one session in standalone v3.

---

## 5. Version 4 — Training programs

Version 4 (`"kind": "program"`) adds `"program"` with these fields.
- `program` (single `Period` object) and `phases` (0–20 ordered `Period` objects)
  - Include `name`, `dates`, `summary`, `objective`, `notes`, `focus` (distinct array from `strength`, `power`, `speed`, `conditioning`, `durability`, `mobility`, `skill`, `recovery`, `competitionPreparation`).
  - Optional fields include `routine` (document routine ID), `modification` (document modification ID belonging to that `routine`).
  - Use a `dates` object for each period.
    - Always include `weeks` (integer 1–5,200) even in dates mode. Use civil dates with integer year, month and day.
    - `"dates"` mode requires `start` and `target` (`target >= start`).
    - `"weeks"` mode computes inclusive end as `start + weeks * 7 - 1` days (`target` must be omitted).
    - Because programs and owned phases require finite bounds during draft validation, always supply `start` and set `mode` to `"dates"` or `"weeks"`. The schema also lists `"open"`, which fails draft review.
    - Phases must fall within the program's bounds and cannot overlap.
- `tracks` (0–20 `Track` objects)
  - Include `name`, `start` (civil date), `notes`.
  - Optional fields include `end` (civil date `>= start`). Omit it for an open-ended track.
- `templates` (0–20 `ProgramTemplate` objects)
  - Choose exactly one owner key, `"period"` (`1` = program, `2..N+1` = phase `1..N`) **or** `"track"` (`1..M` = track `1..M`).
  - Use `prescription` for the v3 template object. Embedded templates may have zero sessions. The total across templates cannot exceed 250.
- Every entry in top-level `routines` and `modifications` must be referenced by at least one period or template session.

---

## 6. Document limits

| Limit | Maximum |
|---|---|
| File size | 1 MiB (`1,048,576` bytes), UTF-8, no embedded NUL (`0x00`) bytes |
| JSON container nesting depth | 32 levels |
| Routines | 20 |
| Activities table (`activities[]`) | 500 |
| Aggregate prescription entries (routine rows + checklist items + modification patches + additions) | 500 |
| Aggregate prescribed sets (routine sets + modification added/patched sets) | 1,000 |
| Modifications | 20 |
| Standalone v3 sessions / v4 aggregate sessions | 250 |
| v4 phases / tracks / templates | 20 each |

Keep files limited to prescriptions. Exclude results, private data, local identifiers, artwork, reminders and applied schedules.

---

## 7. Validated examples

- [examples/native-v1-routine.notprotraining](https://notpro.app/examples/native-v1-routine.notprotraining)
- [examples/native-v2-modification.notprotraining](https://notpro.app/examples/native-v2-modification.notprotraining)
- [examples/native-v3-cycle.notprotraining](https://notpro.app/examples/native-v3-cycle.notprotraining)
- [examples/native-v4-program.notprotraining](https://notpro.app/examples/native-v4-program.notprotraining)
