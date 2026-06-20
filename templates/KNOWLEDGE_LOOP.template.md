# KNOWLEDGE_LOOP — how published material becomes durable knowledge

> Publishing is fast. Trust is slow. Only the strongest published items should become long-term knowledge.

## Human rating (applied after publication)

| Rating | Meaning | Knowledge action |
|---|---|---|
| 🔥 Excellent | reusable, toolkit-grade | promote to `notes/` |
| Good | useful for the channel | keep in channel only |
| Normal | routine, not public-worthy | file or archive |
| Trash | noise or failure | drop / improve the gates |

## Promotion rules

- Only **Excellent** items enter `notes/<topic_bucket>/`.
- `notes/` is the **evidence** layer (raw, by topic). It is not the truth layer.
- Toolkits are **never** auto-generated. They are built by deliberate human-led synthesis from accumulated notes.

## Paths

```text
notes_path: "notes/<topic_bucket>/"
toolkit_path: "knowledge-base/toolkits/"
```

## Toolkit refresh trigger

A toolkit is rebuilt **deliberately, by a human — never on a schedule and never automatically.** In the reference system the trigger is one of:

- a topic bucket has accumulated enough strong (🔥 Excellent) notes that a re-synthesis would meaningfully improve the assembled toolkit;
- a release or shift makes the current toolkit stale (names, capabilities, or recommended practice have moved);
- a broad corpus review surfaces deltas the toolkit should absorb.

Synthesis is **fail-closed**: a note's bucket is validated against the canonical taxonomy before promotion, so an orphan folder is never created, and a refresh either snapshots the previous pack or patches in place — it does not silently overwrite history.

Define the trigger explicitly so the knowledge base grows on purpose, not by reflex — and never becomes a landfill of everything the system ever touched.
