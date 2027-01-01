# Weekly templates and repeating cycles

A template is a reusable pattern. Saving it leaves the calendar unchanged. Use **Review & schedule** separately to choose an effective date and apply the pattern.

## One week

Start with `Template:` and a name. Follow the [weekly example](https://notpro.app/examples/weekly-template.txt). Use full English weekday headings, optionally ending in a colon, at most once per week. Use one session per line in the intended order. For a day off, omit the day, leave it empty or use `Rest` alone once. Rest creates no session.

Write the session title, then an optional local time, then optional bracketed qualifiers. Omit the time for a flexible session. Use `at 7 am`, `at 5:15 pm` or `at 18:00`. Use a single time without a zone. Bare hours such as `at 6` and ranges are ambiguous.

| Qualifier | Meaning |
|---|---|
| `[routine #1]` | Link to the first embedded routine. Numbers start at 1 and ignore saved routines. |
| `[routine: Strength]` | Resolve a saved or embedded routine by name. Missing or multiple matches need review. |
| `[no routine]` | Keep the session standalone even if a routine shares its name. |
| `[category: sport]` | Set one session category explicitly. |

Use at most one routine qualifier and one category. Valid categories are `strength`, `plyometrics`, `sprint`, `sport`, `conditioning`, `mobility`, `recovery` and `other`.

Without a routine qualifier the title can match a unique saved or embedded routine. A linked session defaults to `strength`. A standalone session needs a category or a recognized suggestion such as Tennis → `sport`. Prefer an explicit category and `[no routine]` for standalone sessions. These are labeled slots. They do not carry a separate exercise prescription, checklist or dated appointment.

Put `Routines:` once at the end when embedding [named routines](https://notpro.app/docs/ai/routine-exchange.md). Use only needed routines and reference each by number to prevent collisions. Confirming saves the included routines with the template.

## Repeating cycle

For [a repeating rotation](https://notpro.app/examples/repeating-cycle.txt), put 2–12 nonempty `Week:` labels in order. Every weekday must follow a week heading. Weekday headings may recur in different weeks. An empty labeled week retains its position. Use 1–250 sessions across the entire template. Omit the week heading for a single week.

## Native v3

Use [the v3 cycle](https://notpro.app/examples/native-v3-cycle.notprotraining) for exact week positions and routine references. Native sessions can also include planned minutes, optional status, notes and a modification of the linked routine. See [native fields](https://notpro.app/docs/ai/native-file-format.md). A calendar start, reminder or applied schedule cannot be imported through these files.
