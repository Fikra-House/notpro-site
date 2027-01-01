# Check a NotPro import

Compare the preview with the original plan before saving. Check for missing instructions even if the plan opens without errors.

## Limits for one document

| Scope | Quick Text | Native training file |
|---|---|---|
| Encoding and size | 100,000 UTF-8 bytes | 1,048,576 UTF-8 bytes, no NUL bytes, at most 32 container levels |
| Routines | 1–20, or 0 embedded when unnecessary | 1–20 in v1/v2, 0–20 in v3/v4 |
| Activity entries including checklist items | 500 | 500 including modification patches and additions, plus a separate cap of 500 activity definitions |
| Prescribed sets | 1,000 including variants | 1,000 including added and patched sets |
| Variations | One base plus up to 19 complete variants | Up to 20 deltas, at least one in v2 |
| Template | 1–250 sessions, no week heading or 2–12 labeled weeks | v3 requires 1–250 sessions. Omit weeks or use 1–12 labels. |
| Program | 20 phases, 20 tracks, 20 template definitions, 250 references, 250 sessions including reused copies | 20 phases, 20 tracks, 20 owned templates, 250 sessions across them |

For text keep the main prescription within 1,024 characters and the exercise with continuations within 4,096 UTF-8 bytes. Keep each uniform count or group round count within 1–100. Count all embedded routines toward the same document limits. Split oversized imports at complete object boundaries and preserve dependencies.

## Before confirming

1. Compare the number and order of routines, exercises, sets and groups. Check each round count, warm-up set, rest interval, checklist and note. Compare variant removals against the base.
2. Check names and equipment in the [Exercise Library](https://notpro.app/exercises-v21.json). Resolve suggestions explicitly. Confirm kg versus lb, load per implement versus combined weight, and whether counts or durations apply to each side.
3. Check each field and unit against the [measurement table](https://notpro.app/docs/ai/catalog-and-measurements.md). A missing value and zero have different meanings. Use `0–10` with an en dash for native RPE.
4. Check session order, flexible versus fixed times, routine links, standalone activities, empty weeks, period boundaries and template owners. Confirm the planned dates separately when applying a schedule.
5. For native JSON, use the versioned [schemas](https://notpro.app/docs/ai/native-file-format.md) and then the app review. A structurally valid file can still have dangling IDs, incompatible activities or overlapping phases.

## Inputs to correct first

- After `3 x 5 reps`, append `Set 4` or rewrite all sets individually. Overlaps and gaps need correction. Put warm-ups first.
- If two targets for one metric disagree, remove the shared value or correct the conflicting set. Equivalent supported units merge. Keep one round rest per group.
- Keep checklist items to a name, count or duration. Move distance, contacts and other measurements to Main Training.
- Check each side conversion. An odd total cannot split evenly. Separate mixed timing modes or different load modes into distinct rows. Use [equipment counts](https://notpro.app/docs/ai/catalog-and-measurements.md) for variable implements.
- Ask the athlete to resolve ranges, failure targets, AMRAP, EMOM, percentage formulas, drop-set rules, nested groups or progression instructions. There is no structured exchange for those rules. Keep any unresolved detail outside the import and explain it.
- Leave completed attempts, personal records, private identifiers, reminders and live calendar dates out of prescriptions. Some single-routine input recognizes attempts, but they are outside the portable format and block collections and embedded routines. Spreadsheet files and free-form JSON are outside these formats.
