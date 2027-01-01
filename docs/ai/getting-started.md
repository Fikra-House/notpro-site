# Generate a NotPro import

Use this guide to convert a plan from notes, a photo or a conversation into prescriptions the athlete can review. The assistant works outside NotPro. Import and review happen on the device.

**Compatibility** · NotPro 1.0 requires iOS 26.0 or later and accepts Quick Text and training files (versions 1–4). Check exercise names in the [Exercise Library](https://notpro.app/exercises-v21.json). Omit format headers in Quick Text. The catalog version never goes in the native `version` field.

## Choose the object first

| What the athlete wants | Quick Text | Native file |
|---|---|---|
| A reusable workout or a set of independent workouts | [One title per routine](https://notpro.app/docs/ai/routine-exchange.md) | v1 |
| A variation of a base routine | Complete modified prescription | v2 for exact differences |
| A week or repeating rotation with optional workout links | [Template](https://notpro.app/docs/ai/templates-and-cycles.md) | v3 |
| A dated training plan with phases or parallel tracks | [Draft program](https://notpro.app/docs/ai/program-exchange.md) | v4 |
| One calendar appointment, completed workout or imported history | Outside this exchange | Outside this exchange |

Use [native files](https://notpro.app/docs/ai/native-file-format.md) when the source needs a reference load, explicit measurement configuration, planned session minutes or optional status. Choose the version for the enclosing object. A program with modifications still uses v4.

## Instructions to copy into an assistant

Open **Programs → + → Import from Text**. Leave the editor empty and tap **Copy AI Prompt**. Paste the instructions into your assistant and add your request. NotPro copies only the prompt. You choose what else to share.

For a more detailed conversion request, use the following text.

> Convert my source into one NotPro import. Identify whether I need routines, a weekly template, a repeating cycle or a draft program. Use https://notpro.app/llms.txt to find the current catalog and matching format guide. If you cannot open them, ask me to provide them. Preserve exercise identity, order, groups, weeks, dates, links, units and side conventions. Use exact targets. Ask about unreadable or contradictory details, missing required values, ranges, unclear implement counts and ambiguous weights. Keep combined and per-implement loads distinct. Leave unknown optional values out. Never invent measurements, replace unfamiliar exercises, turn results into targets or drop unsupported details without telling me.
>
> Begin every Quick Text routine with `Title: <Workout name>` on its own line. Replace the placeholder with the actual name, for example `Title: Lower body`. Repeat this for every routine in a collection and every embedded routine. Never rely on inferred titles or Markdown headings. Keep the enclosing `Program:`, `Template:` and `Modification:` syntax unchanged.
>
> Return one plain-text block for Quick Text, with any review notes outside. For a requested native file, return one valid UTF-8 JSON document with the correct extension and schema. Check the resolved structure against my source. Flag anything needing a human decision before I import.

If the assistant cannot browse, provide this prompt, the [syntax reference](https://notpro.app/docs/ai/quick-text-syntax.md), the relevant guide and example, and matching Exercise Library entries. Remove personal details before sharing. If no safe mapping exists, request clarification before generating the import.

## Review in NotPro

Paste just the block contents through **Programs → + → Import from Text**. For a `.notprotraining` file use **Programs → + → Import Training File** or open it in Files. Check the [review checklist](https://notpro.app/docs/ai/validation-and-errors.md) before confirming. A single routine continues to the builder. Confirming a template saves a reusable pattern. Applying it to dates is a separate decision. A program imports as a draft.
