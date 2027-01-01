# Routines and modifications

A routine is a reusable prescription. Its title, exercises, targets, groups and checklists can be used again. Importing it creates no dated session. Use a [template](https://notpro.app/docs/ai/templates-and-cycles.md) to place it on a pattern of weekdays.

Find saved routines in **Programs**. If the planner is visible, open **All Routines** below it. Otherwise the collection appears directly in Programs. Choose **Manage routines** in the collection to select several routines for sharing.

## One routine

Use [the basic example](https://notpro.app/examples/routine-basic.txt) and the [Quick Text rules](https://notpro.app/docs/ai/quick-text-syntax.md). Start the first line with `Title: <Workout name>`, for example `Title: Strength and balance`. Follow it with at least one activity. Never rely on inferred titles or Markdown headings. Review any uncertain matches, loads, set counts and side conversions. Continue to the builder and save explicitly. Import inside an existing routine editor is limited to a single routine.

The [grouped example](https://notpro.app/examples/routine-groups-and-nonuniform.txt) ends outside the circuit with three dumbbell bench press sets. The first two use 80 lb total and the third uses 90 lb total.

The [native v1 example](https://notpro.app/examples/native-v1-routine.notprotraining) uses a fictional custom exercise. Its preparation checklist distinguishes an unspecified duration from an explicit zero count. Native files can also carry exact row settings and reference starting loads.

## Multiple routines

Use **Programs → + → Import from Text**. Begin **every** block with its own `Title: <Workout name>` line and use blank lines for readability. The title starts a new routine and resets groups and sections. A blank line alone does not split routines. The [collection example](https://notpro.app/examples/routine-collection.txt) creates two routines, including a two-round circuit in the second.

Use 2–20 routines in a collection. Review the entire batch before confirming. A manual match may also fill compatible unresolved occurrences of the same name. Duplicate titles can cause ambiguity in later name-based links. Choose distinct titles where possible. Native v1 uses `kind` equal to `collection` and one shared activity table.

## Variants of a routine

For [a base with a shorter variant](https://notpro.app/examples/routine-modification.txt), give one named base followed by 1–19 `Modification:` headings. Give each a distinct nonempty name and a complete prescription without another title. The same set, group and checklist syntax applies. All prescriptions share the [document limits](https://notpro.app/docs/ai/validation-and-errors.md).

An omitted base exercise is removed in that variant. The example removes Cable Face Pull and reduces squats to two sets. Review every removal. Unique activity matches can preserve correspondence. Resolve repeated or replaced exercises explicitly.

For exact inheritance, clearing a field, an explicit value equal to its base, or variants of multiple bases, use [native v2](https://notpro.app/examples/native-v2-modification.notprotraining). Its changes refer to the included bases. See [native file rules](https://notpro.app/docs/ai/native-file-format.md).
