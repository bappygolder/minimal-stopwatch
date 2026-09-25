# Decisions Pending — choices the agent parked for you

> The fast-decision lane of the Operator Queue. An autonomous / batch agent drops here every choice it **couldn't safely make itself** — UI, usability, functionality, naming, "which approach?". Each is a quick **yes/no/pick-one** so you can rip through the whole list in one short window: decide, the agent executes next run. Canonical system: `~/.claude/golder-dev-os/REVIEW-SYSTEM.md`. Nothing here blocks the agent — it parked the work and moved on.

**⚖️ Open decisions: 0**  ·  _Last decided: —_

> **How to use:** read top-to-bottom, write your call in **Decision**, leave **Status** `⬜`→`✅`. Don't implement anything — just decide. The agent picks these up on its next run and runs the parked work.

---

## ⬜ Awaiting your call

| # | Question (the parked choice) | Options / default | Where it's staged | Your decision | Status |
|---|---|---|---|---|---|
| _(none yet — the agent appends fast yes/no/pick-one decisions here)_ | | | | | |

## ✅ Decided (recent — agent will execute / has executed)

| # | Question | Your decision | Executed in |
|---|---|---|---|
| _(answered items move here; prune periodically)_ | | | |

---

### Anatomy of a good parked decision (what the agent writes)

**Write every row for a 5-second decision** (canonical: `~/.claude/golder-dev-os/REVIEW-SYSTEM.md` → "Written for a 5-second decision"). Plain English, the choice first, **no jargon / code / file paths** in the question itself — say what it changes *for the user*, not how it's built. If it can't be said that simply, it isn't decision-ready yet.

- **Question** — one line, answerable in one breath: *"Delete confirmation — inline undo toast, or a confirm dialog?"*
- **Options / default** — 2–3 concrete options with the agent's **recommended default bolded**, so "yes, your default" is a valid one-word answer.
- **Where it's staged** — the branch + how far the surrounding work is already done (e.g. `feat/delete-flow @ 80% — both paths scaffolded, just needs the pick`), so deciding unblocks something already mostly built. (Technical detail lives here / in the linked file — never in the question.)
