# Draft programs, phases and tracks

Use a program for a training plan with inclusive dates. The [text example](https://notpro.app/examples/program-with-track.txt) links one strength template to a phase and a separate tennis template to an open-ended track. The import creates a new draft, independent tracks and unapplied templates. Activation and calendar scheduling require separate decisions.

## Write the text in this order

Place each template reference under its owner, before starting another section.

1. Start with `Program:` and a name. Supply `Start:` and `End:` as valid `YYYY-MM-DD` dates. The end can equal the start.
2. Add up to 20 ordered `Phase:` sections. Give each a name and either both dates or `Duration:` followed by a positive whole number and `day`, `days`, `week` or `weeks`. The maximum is 36,400 days or 5,200 weeks. A duration begins at program start or the day after the prior phase ends. Keep phases inside the program in strict order without overlaps. Explicit dates may leave gaps.
3. Add up to 20 `Track:` sections. Each needs a name, `Start:` and a finite `End:` on or after the start or `End: Open`. Independent tracks can overlap and extend outside program dates. Do not use a duration for a track.
4. Link owners using `Use template #1` or `Use template: Foundation week`. Without phases the program can own templates. With phases put those references on phases. Tracks can have their own references.
5. If used, place `Templates:` after the owners, followed by up to 20 [template definitions](https://notpro.app/docs/ai/templates-and-cycles.md). Finish with a single shared `Routines:` section if needed. Omit empty definition sections.

Numbers refer to definition order starting at 1. Use distinct definitions within each owner. Resolve ambiguous names explicitly. Reference every template. Reusing a definition across owners creates independent copies. Quick Text allows up to 250 references and 250 sessions across definitions and again after copying. Shared routine definitions keep one identity across the links.

## When to use native v4

The [native example](https://notpro.app/examples/native-v4-program.notprotraining) assigns a routine directly to the program and phase and applies a modification to the program assignment. It also contains two owned templates. Use v4 for direct assignments, exact changes, objectives, focus, planning notes or richer session options. It allows up to 20 actual templates and 250 sessions in total. See [native ownership and date rules](https://notpro.app/docs/ai/native-file-format.md).

There is no separate `Plan:` format, standalone phase or track document, or import of active calendar events. Use an undated [weekly template](https://notpro.app/docs/ai/templates-and-cycles.md) when dates are unknown.
