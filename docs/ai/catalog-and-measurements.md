# Exercise Library and measurements

[Download the Exercise Library (JSON)](https://notpro.app/exercises-v21.json) · 652 exercises and 611 alternate names. The file contains `catalogVersion` and `exercises`. Use it as a lookup table. Import only the activities needed by the prescription.

## Match a movement

- **Quick Text** uses the exercise `name` or a listed alias. Prefer the canonical name and preserve unfamiliar movements for review. Matching normalizes case, accents, punctuation, some plurals and abbreviations such as DB, KB, BB and RDL. A unique exact match can resolve automatically. Local custom exercises may introduce ambiguity. Suggestions need confirmation.
- **Native JSON** uses one copy of the matching record plus a unique positive integer `id` assigned within the document, starting at 1. Keep `catalogID` unchanged. Use the integer in exercise rows and linked checklist items. Never use the array position as a stable identity.
- Preserve the ordered `trackingMetrics`, `convention`, equipment and `unilateral` exactly. An absent `unilateral` means unspecified. Keep the authored `contexts` (main, warmup, recovery), tags and optional metric and equipment fields. Import checks the default metric order, convention, effective equipment configuration and unilateral value for equality. The recipient must support all requested activity metrics and contexts.
- Exercise categories are `strength`, `core`, `power`, `plyometrics`, `speed`, `mobility`, `cardio`, `durability` and `recovery`. Only custom activities can also use `uncategorized`. [Session categories](https://notpro.app/docs/ai/templates-and-cycles.md) are a separate list.

## Athletic power and stability

For **Kettlebell Alternating Rotational Lunge**, use one kettlebell and count each leg separately. Example

```text
Kettlebell Alternating Rotational Lunge - 2 x 6 reps per side @ 8 kg /kb
```

The [athletic example](https://notpro.app/examples/routine-athletic-power.txt) includes four exercises. Each target applies to each side.

| Exercise | How to read the example |
|---|---|
| Explosive Plank to Single-Arm Medicine Ball Hold | Count repetitions. The ball supports the hand, so omit its weight. |
| Half-Kneeling Rotational Medicine Ball Slam | Use the mass of the ball as the load. The standing variation has a different identity. |
| Single-Leg Kettlebell RDL to Knee Drive | Use `/kb` for the weight of the single kettlebell. |
| Single-Arm High Plank Hold | Use `15 sec per side` for two timed sides in one set. |

For example, the alias `Kettlebell RDL Knee Drive` matches the kettlebell row. The bodyweight and dumbbell versions have different catalog IDs. `Standing Rotational Medicine Ball Slam` maps to the existing `Rotational Medicine Ball Slam`.

## Select measurements

`trackingMetrics` gives the ordered defaults. The available list starts with these, appends other `supportedMetrics` in order, then adds `rpe` and `rir` if missing. If `supportedMetrics` is absent, use the registry below in table order for the extra keys. Remove duplicates while preserving order. Availability alone does not establish that a measurement makes sense for this movement.

Quick Text adds recognized metrics to defaults. Prefer default reps or duration. If the exercise supports one of these through the registry fallback alone, explicitly request it with `Record reps` or `Record duration`. Each set contributes its requested metrics. Native `selectedMetrics` replaces the default selection when present. Include every measured key.

| Native key | Exact canonical unit | Quick Text dose or continuation |
|---|---|---|
| `load` | `kg` | Append `@` and mass in kg or lb |
| `reps` | `count` | Whole reps, steps or sequences |
| `assistance` | `kg` | Append a mass with `assisted` |
| `duration` | `seconds` | Duration in sec or min |
| `boxHeight` | `m` | `Box height - 50 cm` |
| `rpe` | `0–10` | `RPE 8` inline or `RPE - 8` |
| `rir` | `count` | `RIR 2` inline or `RIR - 2` |
| `distance` | `m` | Dose or `Distance - 20 m` in m, km, ft, yd or mi |
| `jumpHeight` | `m` | `Jump height - 40 cm` |
| `groundContactTime` | `seconds` | `Ground contact time - 180 ms` or seconds |
| `sprintTime` | `seconds` | `Sprint time - 5 s` |
| `contacts` | `count` | Whole contacts or `Contacts - 5` |
| `RSI` | `m/s` | `RSI - 2.1 m/s` |
| `jumpDistance` | `m` | `Jump distance - 2 m` |
| `throwDistance` | `m` | `Throw distance - 2 m` |
| `speed` | `m/s` | `Speed - 18 km/h`, m/s, kph or mph |
| `power` | `W` | `Power - 350 W` |

Use m, cm, ft or in for box, jump and throw measurements. Native values must be finite and nonnegative. Counts are whole numbers. RPE is at most 10 and its unit contains an en dash (U+2013). Preserve the uppercase `RSI` key. Omit unknown values. A zero load or zero rest is explicit.

## Weight and equipment

Read `convention.weight` and `convention.implements` together. `implements` counts implements moving together. A variable `equipmentConfiguration` lists allowed counts. A fixed one gives one count. If absent, dumbbell and kettlebell conventions use the fixed convention count. Other conventions have no implement selector by default.

| Weight convention | How to give the load |
|---|---|
| `none` | Omit resistance. |
| `total` | Give the whole external weight, e.g. `@ 60 kg`. |
| `dumbbell` or `kettlebell` | Use `/db` or `/kb` for one implement, or `total` for the combined mass. `each`, `per hand` and `/hand` also give the individual weight. |
| `displayed` | Give the machine or cable reading. |
| `nominal` | Give bar plus plates with `nominal`. |
| `added` | Use `added` for external weight or `assisted` for compatible assistance. Never prescribe both positive in one set. |
| `assistance` | Give assistance weight with `assisted`. |

**Two dumbbells** · `Dumbbell Bench Press - 3 x 8 reps @ 40 lb/db` and `Dumbbell Bench Press - 3 x 8 reps @ 80 lb total` give the same resistance. NotPro keeps the stated load in its chosen mode, converting lb to kg. In a [native configuration](https://notpro.app/docs/ai/native-file-format.md) set `implementCount` to 2 and use `perImplement` for the individual kg value or `totalExternal` for the combined kg value. Keep the catalog definition unchanged.

**Equipment count** · For a variable exercise give the count after the qualifier, such as `Dumbbell Bulgarian Split Squat - 2 x 5 reps per side @ 30 kg total (2 db)` or `@ 30 kg/db (1 db)`. Use `(1 kb)` or `(2 kb)` for kettlebells. A variable combined weight requires the count. A per-implement value defaults to the catalog count. For a fixed single implement, `total` alone needs confirmation. Use `total (1 db)` when one dumbbell is certain. Keep the same mode and count on every loaded set in a row. Ask before choosing an unclear mode or count.

## Counting and timed sides

Use `convention.counting` to interpret the target. `standard` uses the stated count, `perSide` applies it to each side, `alternatingTotal` counts both sides together and `separate` represents one side per set. The unilateral flag alone cannot select a count.

On uniform targets, numbered sets and comma lists, `per side` on an alternating-total movement or an even `total` on a per-side movement requires confirmation to double or halve the count. Odd totals cannot split evenly. Review each proposed change. For Dead Bug, sets of 8 and 5 reps per side become 16 and 10 alternating reps after confirmation. Counts already in the correct convention stay unchanged.

For paired timing, use an exercise with per-side counting and a duration target followed by `per side`. One set covers both sides. Omitting the cue on a plain timed target requests one duration. For explicit native paired timing use `perSide` with `bothSidesInOneSet` and `origin` set to `importedConfirmed` after confirmation. A checklist item records the cue as text.
