# Design Registry — Patterns This App Reuses

Tier-1 design memory for this project: the deliberate visual / interaction / voice choices that were **made and liked here**, so they're reused consistently across the app instead of re-decided. Read the matching row **before** building related UI; an entry is added at a design-decision seam when a choice is keepable. Full system: `~/.claude/golder-dev-os/DESIGN-CAPTURE-SYSTEM.md` (skill: `design-capture`).

Each entry cites its **canonical implementation** (the component + commit that *is* the pattern) — the registry records and points, it does not refactor code. Patterns that recur across 2+ apps, or are clearly universal, get **promoted** to the global taste library (`<DATA-ROOT>/DESIGN-SYSTEM.md`).

One file per pattern at `docs/design/<area>-<short-title>.md`. This index is the fast lookup — keep one row per pattern.

| Area | Pattern | Canonical impl | Promote? | File |
|---|---|---|---|---|
| _none yet_ | — | — | — | — |

<!--
Row template:
| input | Card / credit-card-style entry field | AddExpense.tsx @ a1b2c3d | seen in a task-management app too → candidate | [link](input-card-field.md) |

Area: input · nav · motion · card · feedback · color · type · voice · layout (free-form — group like patterns)
Promote?: — (app-specific) · candidate (seen in 2+ apps) · universal (promote on sight) · ✅ <ID> (already promoted)

Per-pattern file holds: Pattern (one sentence) · Why (the intent) · Do / Don't · Canonical implementation (file @ commit) · Promote? note.
-->
