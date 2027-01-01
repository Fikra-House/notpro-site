# Quick Text syntax

Start from the [single routine](https://notpro.app/examples/routine-basic.txt), [grouped routine with varying sets](https://notpro.app/examples/routine-groups-and-nonuniform.txt) or [athletic power routine with per-side targets](https://notpro.app/examples/routine-athletic-power.txt). Use the [exercise names and measurement rules](https://notpro.app/docs/ai/catalog-and-measurements.md) for each exercise.

## Lines and sections

- Begin every Quick Text routine with `Title: <Workout name>` on its own line. Replace the placeholder with the actual name, for example `Title: Lower body`. Repeat this for every routine in a collection and every embedded routine. Never rely on inferred titles or Markdown headings. Keep the enclosing `Program:`, `Template:` and `Modification:` syntax unchanged.
- The default section is main training. Put `Warm-up`, `Main Training` and `Recovery` on separate lines. `Prep`, `Main Workout` and `Cooldown` also work. Headings ignore case and allow a final colon.
- Use a space, hyphen and space between exercise name and target. This preserves digit-leading names. Basic bullets and list numbers are stripped on routine lines. Use plain headings in templates and programs.
- Keep each continuation directly under its exercise. A blank line ends continuations. Use a blank line between exercises, especially before names beginning with metric words. Use `Note:` for a short cue on its own line.

## Uniform sets

Write the count, `x` or `×`, then one target. Use positive fixed amounts with a decimal point where needed. Use whole counts. Append optional side wording, weight, RIR, RPE and rest in that order.

| Part | Accepted form to generate |
|---|---|
| Count | 1–100 sets. A missing count on a main dose needs one-set confirmation unless a group supplies rounds. |
| Reps | `3 x 5 reps`. `steps` and `sequences` use repetition counts with a note. Keep one count unit per row. |
| Duration | `2 x 20 sec per side` or `2 x 2 min`. Use `sec` or `min` up to 86,400 seconds. |
| Distance or contacts | `4 x 20 m` or `4 x 5 contacts`. Use `m` for meters in a target. |
| Resistance | `@ 60 kg`, `@ 25 lb each`, `@ 40 lb/db`, `@ 80 lb total`, `@ 12 kg /kb`, `@ 10 kg added`, `@ 30 kg assisted` or `@ 25 kg nominal` as appropriate. Omit unknown load. |
| Effort | `RIR 2 RPE 8`. Either can appear alone. |
| Exercise rest | `rest 90s`, `rest 2 min` or explicit `rest 0s`. Range 0–86,400 seconds. In a rest phrase, `m` means minutes. |

Put `per side`, `each side` or `/side` on a compatible row. In `10 reps total` the cue describes reps. In `@ 80 lb total` it describes weight. For two dumbbells, `@ 40 lb/db` gives the same combined resistance. See [load and counting conventions](https://notpro.app/docs/ai/catalog-and-measurements.md).

## Varying sets

Put the name alone on the first line. Follow it with an optional `Warm-up set -` and working lines beginning `Set 1 -`, `Set 2 -` and so on. Give each line one target and its own optional load, effort and rest. Source order determines set order. A line number does not repeat a set. For simple varying loads without rest, comma-separated fragments such as `8 @ 95 lb, 6 @ 115 lb, 4 @ 135 lb` also work.

A heading with `N x` prescribes working sets 1 through N. You can put `Warm-up set` lines directly below it. They run before the block. To add working sets, start at N+1 and number consecutively. The [grouped example](https://notpro.app/examples/routine-groups-and-nonuniform.txt) ends with two sets of eight and a heavier `Set 3`. Rest on a mixed heading applies to each repeated set. To change an earlier set, list every set separately under the name alone.

Side conversions require review on individual lines and comma lists too. Keep single and per-side timers on separate rows.

## Extra measurements

`Record reps, box height` selects fields for logging. Defaults remain selected. `Box height - 50 cm` assigns a value to every set on the row. Equivalent values such as `50 cm` and `0.5 m` count once. Conflicting values within one set block import. Separate sets can differ. A metric or Record line alone under a name can create a single set. Give an explicit dose when the source specifies one.

Use the labels and units in the [measurement table](https://notpro.app/docs/ai/catalog-and-measurements.md). Write distance, repetitions, duration and load in the dose. A name recognized by `Record` need not work as a separate value line.

## Supersets and circuits

Use `Superset A - 2 rounds` or `Circuit A (2 rounds)`. Use 1–100 rounds and at least two consecutive main exercises. Rounds supply missing counts. Explicit counts and individual set lines take precedence. Check the resulting counts, since unequal counts can survive import. Avoid nesting.

`Round rest - 60 sec` sets inter-round rest and closes the group. Alternatively add `, rest 60s` to a rounds heading and close with `End Superset` or `End Circuit`. A new group or section also ends the current group. A blank line alone does not.

## Warm-up and recovery

Use a name alone, one whole count or one duration. Zero is explicit. A name alone has no target. Side, step and sequence cues become notes. Move rest, weights, repeated sets, distances, contacts, effort, attempts and `Record` lines to main training. These block checklist import. A warm-up set inside a main exercise stays part of that exercise.

[Collections and modifications](https://notpro.app/docs/ai/routine-exchange.md) · [Planning](https://notpro.app/docs/ai/templates-and-cycles.md) · [Import limits](https://notpro.app/docs/ai/validation-and-errors.md)
