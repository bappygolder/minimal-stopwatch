<!-- SYNC SIBLINGS: when you edit this file, also edit the matching CLAUDE.md / GEMINI.md / AGENTS.md in templates/. Drift is treated as a bug. See DOC-MAINTENANCE.md → "Template synchronization rule". -->

# AGENTS.md — Minimal Stopwatch

Read this file at the start of every session in this project directory.

---

## YOU ARE HERE

This is **Minimal Stopwatch** running under the **Golder Dev OS** framework.

You are reading this because you are **Codex CLI** or **GitHub Copilot CLI**. Other AI tools on this project read sibling files:

- `CLAUDE.md` → Claude Code
- `GEMINI.md` → Gemini CLI
- `AGENTS.md` → Codex / Copilot CLI (this file)

All three files point at the **same** framework at `~/.claude/golder-dev-os/`. Pick the one matching your tool; ignore the others. They are kept in sync by the `use-dev-os` skill — do not edit one without updating the others.

If you're new to this project: read `~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md` first, then come back to the sections below.

---

## QUICK ORIENTATION

**At the start of every session**, read `docs/PROJECT-STATE.md` first. It contains:
- What this project is and its current phase
- What was worked on most recently
- The next steps to continue from
- Any open blockers

If `docs/PROJECT-STATE.md` does not exist yet, invoke the `project-state` skill to create it. (Codex CLI has its own native skills — `SKILL.md` folders discovered from `.agents/skills` scan paths, per OpenAI's Codex skills docs — but it does **not** scan Claude's `~/.claude/skills/`, so Dev OS skills won't auto-load here; Copilot CLI skill discovery is untested. Read `~/.claude/skills/project-state/SKILL.md` directly and follow its procedure — `~/.claude/golder-dev-os/SKILLS-ROUTING.md` is the switchboard.)

**After every `git commit`**, update `docs/PROJECT-STATE.md`:
- Prepend a row to the Session Log with today's date and a 10-15 word summary of what was committed
- Update Active Work and Next Steps to reflect the new state

---

## WHAT THIS PROJECT IS

**Minimal Stopwatch** — a keyboard-first multi-stopwatch for deep work: several named timers, Focus + Zen modes, a compact view, and state that survives a reload. Live on the web at [stopwatch.olab.com.au](https://stopwatch.olab.com.au). The next direction is a sleek desktop widget (macOS first, then Windows) that shares the web codebase — see `docs/plans/minimal-stopwatch-desktop-deep-dive.md`.

**Owner**: Bappy Golder (oLab)
**Stack**: Next.js 16 (App Router, fully static — no server features used) + React 18 + TypeScript + Tailwind CSS 3 + lucide-react. `localStorage` persistence; no backend yet.
**`PROJECT_SLUG`**: `minimal-stopwatch` ← used as the filename prefix for every plan, temp, and project-scoped file (see `~/.claude/golder-dev-os/NAMING-CONVENTIONS.md`).

---

## MODEL RECOMMENDATIONS

See `~/.claude/golder-dev-os/MODEL-GUIDE.md` for cross-tool guidance.

| Task | Model | Model ID |
|---|---|---|
| Architecture decisions, hard bugs | GPT-5.6 Sol (high reasoning) | `gpt-5.6-sol` |
| Feature implementation (default) | GPT-5.6 Terra | `gpt-5.6-terra` |
| Small edits, quick lookups | GPT-5.6 Luna | `gpt-5.6-luna` |

Switch via the CLI's model selector. If the user asks for "Opus", "Sonnet", or "Haiku", they're naming Claude tiers — translate to the equivalent OpenAI tier above.

**Reasoning knobs.** Set the **reasoning effort** (Low / Medium / High / Extra High), the **speed** (Faster / Standard), and turn **Goals on** and **Thinking on** for hard work — all from the prompt's `Effort:` line (which replaces the old `Thinking: On/Off` line): Medium → Reasoning Medium · Faster off; High and above → Reasoning High+ · Standard · Goals on · Thinking on. See `~/.claude/golder-dev-os/MODEL-GUIDE.md` → "Effort / reasoning level".

**Model routing**: architect-tier work (planning, audits, prompt authoring — anything other agents will follow) uses the `high-capability` tier; executing a prompt uses the tier the prompt declares. See `~/.claude/golder-dev-os/MODEL-GUIDE.md` → "Model routing — architect vs executor".

---

## SHARED FRAMEWORK

This project uses the shared AI collaboration system. Framework docs live at `~/.claude/golder-dev-os/` — read them when relevant, not every session. **Read `~/.claude/golder-dev-os/BOOT-TRIAGE.md` first** — it names the 3–5 docs to read for your session type; everything else is lazy-load.

**`<DATA-ROOT>` — the operator's data layer** (brain, private config, inbox, TASKS.md, PRIORITY-INDEX.md, the registries) is a **separate private repo**, `golder-dev-os-data`, default `~/.claude/golder-dev-os-data/`. Reach it as `~/.claude/golder-dev-os/data/` (a symlink the installer keeps pointed at it) or print the real path with `bash ~/.claude/golder-dev-os/scripts/lib/devos-roots.sh --data-root`; framework scripts resolve it the same way. Until the move lands it still equals `~/.claude/golder-dev-os/` itself.

**Project-specific prompts, plans, decisions, inbox items, scratch files, and docs all live inside this project.** The shared framework at `~/.claude/golder-dev-os/` is read-only from a project's perspective — never create project content there. Project content goes in:

```
<project>/
├── docs/
│   ├── plans/        ← project plans (filename: <slug>-<area>-<title>.md)
│   ├── prompts/      ← CTX, UX, FIX, etc. (see PROMPT-SYSTEM.md)
│   ├── decisions/    ← decision records
│   └── inbox/        ← discuss / decide / do
└── temp/             ← scratch, debug traces, throwaways (gitignored)
```

| Doc | When to read |
|---|---|
| `~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md` | Start of any build session |
| `~/.claude/golder-dev-os/NAMING-CONVENTIONS.md` | Before naming any new file |
| `~/.claude/golder-dev-os/CONTENT-ROUTING.md` | Before creating any file (decides where it goes) |
| `~/.claude/golder-dev-os/BOARD-SYSTEM.md` | Before any board or role session |
| `~/.claude/golder-dev-os/ROLES-SYSTEM.md` | When adding or invoking a role |
| `~/.claude/golder-dev-os/PROMPT-SYSTEM.md` | Before creating or running a prompt |
| `~/.claude/golder-dev-os/PRIORITY-SYSTEM.md` | Before ranking or choosing what to work on |
| `<DATA-ROOT>/PRIORITY-INDEX.md` | To find the current top-20 items across the OS |
| `~/.claude/golder-dev-os/DOC-MAINTENANCE.md` | When a build step completes or a doc looks stale |
| `~/.claude/golder-dev-os/ATTRIBUTION-SYSTEM.md` | Before shipping any UI/source — the authorship fingerprint (credit + backlink), opt-in via `<DATA-ROOT>/ATTRIBUTION.md` |
| `~/.claude/golder-dev-os/TEMP-SYSTEM.md` | When creating a throwaway task / checklist / scratch note |

---

## AVAILABLE ROLES

<!-- Add roles as they are set up for this project -->

| Role | Trigger phrase | Skill file |
|---|---|---|
| _None set up yet_ | — | — |

> Skills are defined in Claude Code format. Codex CLI's native skill discovery only scans its own `.agents/skills` paths (not `~/.claude/skills/`), and Copilot CLI discovery is untested — but the role behaviour described in each `SKILL.md` is plain markdown. Read the file directly when the user invokes a role.

---

## KEY DOCS

| Doc | When to read |
|---|---|
| `docs/PROJECT-STATE.md` | Start of every session |
| `docs/plans/minimal-stopwatch-desktop-deep-dive.md` | Before any desktop, architecture, or data-model work — the audit + the recommended direction |
| `docs/AI_CONTEXT.md` | Before changing timer logic, state shape, or shortcuts (machine-oriented spec) |
| `docs/architecture.md` | Before adding a component or moving files (partly stale — see the deep dive's audit) |
| `docs/DESIGN_LANGUAGE.md` | Before any visual or interaction change |
| `docs/TECHNICAL_DOCUMENTATION.md` | Shared oLab micro-project patterns (keyboard, persistence, modes) |
| `docs/DEVELOPER_GUIDE.md` | Local setup |
| `docs/ROADMAP.md` | To check scope |
| `docs/PATTERNS.md` | Per-project pattern log; append observed patterns during the build |

---

## PROMPTS

<!-- Prompts are NEVER tabled inline here — they live as individual files in docs/prompts/ and are inventoried in docs/PROMPT-INDEX.md (regenerated, never hand-edited). Keeps this file slim. Spec: ~/.claude/golder-dev-os/PROMPT-SYSTEM.md. -->

- **Prompts**: `docs/prompts/**`  ·  **Index + leaderboard**: [`docs/PROMPT-INDEX.md`](docs/PROMPT-INDEX.md)
- The index leads with the **🎯 Runnable leaderboard** — runnable prompts ranked by **Usefulness Total** (`me + client + dollar + ease + urgency`, 0–35). **Highest Total = what to work on next.**
- Scaffold + score new prompts with `prompt-new`; run + re-score existing ones with `prompt-run`. Never paste a prompt table into this file.
- **Prompt-freshness**: `on`   ← default. At session start, if this project's index is stale or runnable prompts are unscored, the AI surfaces ONE reminder to refresh + re-score (never mid-task). Say "turn off prompt-freshness" to opt out.

---

## Dev Server

<!-- Mirrored from CLAUDE.md so Codex / Copilot see the same dev-server config. `Auto-refresh: on` is the default: the dev server auto-restarts and every visible-implementation turn ends with the live version + build stamp + clickable URL + smoke test (mandatory). Only set `off` as a deliberate opt-out (e.g. a docs-only or backend-only project with no dev server). -->

- **Stack**: Next.js 16 (Turbopack)
- **Start command**: `npm run dev`
- **Kill command**: `lsof -ti:3011 | xargs kill -9 2>/dev/null; true`
- **Port**: `3011`
- **URL**: [http://localhost:3011](http://localhost:3011)
- **Version source**: `package.json` (`.version`)
- **Auto-refresh**: `on`   ← default. Auto-restarts the dev server after every implementation and makes the version + URL + smoke-test report mandatory. Say "turn off auto-refresh" only to opt out deliberately.
- **Trust (SEC-01)**: the auto-restart hook **fails closed** until this exact `.devserver` config is trusted on the machine. After filling this section and creating `.devserver`, run once: `bash ~/.claude/golder-dev-os/scripts/devserver-trust.sh trust`. Any byte change to `.devserver` re-locks it until you re-trust. (`status` / `revoke` / `list` are the other subcommands.)

---

## Deploy

<!-- Fill in once at project bootstrap. The ship gate reads this to answer "is push the same as live here?" — pushing a branch a host auto-deploys IS a deploy, whatever the commit said. A MISSING or unparseable block makes the gate REFUSE every tier above T0: fail-closed, because assuming "nothing auto-deploys" is exactly how an unattended push reaches real users. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. Full spec: <FRAMEWORK-ROOT>/REVIEW-SYSTEM.md -->

**Host**: Vercel — project `minimal-stopwatch`, git-connected (the repo's `netlify.toml` is a leftover; Netlify does not serve this site)
**Auto-deploys**: `main`
**Live URL**: https://stopwatch.olab.com.au
**Deploy-gate**: `T0-T1-only`

- **Host** — who serves the live site, or `none` if nothing is hosted.
- **Auto-deploys** — the branch the host builds automatically. **This is the field that matters.** If it names the branch being pushed, the push *is* a deploy and `Deploy-gate` is enforced. Get it from the host's own settings, never inferred: a project whose Vercel builds `main` while the framework ships to `master` is a real and easy mistake in both directions.
- **Live URL** — where real people land, so a shipped row can point at what it changed.
- **Deploy-gate** — how much the gate may auto-deploy: `blocked` (never — the gate refuses any push to the auto-deploying branch), `T0-T1-only` (safe tiers may land live), `open` (no extra restriction beyond the gate's own tier rules).

The gate STOPS AT `git push`. It reads this block to **refuse**; it never deploys, never merges, never reverts.

---

## Quick Wins

<!-- Constant application upgrading — product sibling of the DevOS self-improvement review. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. Full spec: ~/.claude/golder-dev-os/QUICK-WINS-SYSTEM.md -->

- **Quick-wins**: `on`   ← the AI surfaces at most ONE small user-outcome win at feature-done / session close (bar: S ≥ 4.5, ⚡/🔧 effort, never mid-task). Say "mute quick wins" to set `off` (explicit-ask only).

Priority order for what surfaces first: **user experience → business outcome → speed → performance → dev environment**. One inline line, four controls (`now / later / snooze / never`). Silence is the default — it never interrupts flow. A Business-dimension win also names who pays and which money mechanism it moves (conversion, retention, price, cost) — the profit test in brain/profitability.md.

---

## Session Naming

<!-- Sessions running a prompt name themselves by prompt ID. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. Full spec: ~/.claude/golder-dev-os/NAMING-CONVENTIONS.md → "Session titles" -->

- **Session-naming**: `on`   ← a session executing a prompt names itself `<ID>: <short title>` (e.g. `PERF-33: Per-list lazy history hydration`) so it is identifiable in a long session list. Set at the run banner, *before* the pre-execution gate — so even a blocked run is findable. Never mid-task. Say "turn off session naming" to set `off` (explicit-ask only).

The ID comes first with **nothing** before it — session lists clip each row at roughly 25–30 characters, so a leading emoji or project name eats the only part that matters. Never fabricate an ID for a session that isn't running a prompt. Codex / Copilot CLI have no rename action — print the canonical title as the first banner line instead (`▶ SESSION: PERF-33: Per-list lazy history hydration`), which keeps transcripts greppable by ID.

---

## Parallel Work

<!-- One checkout per project. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. Full spec: ~/.claude/golder-dev-os/PARALLEL-WORK.md → "One checkout per project — leave no trace" -->

- **Track-sweep**: `report`   ← at track close and session close the AI runs `scripts/track-sweep.sh`, reports every extra project folder (DEAD / LIVE / PARKED / ORPHAN) and offers the reap plan in one line; DEAD + cache-only ORPHAN rows are cleared on your `reap`. Set `auto-reap` to let the close rituals clear them without asking each time. The AI's *own* track is always removed at its own close; LIVE rows (another agent, a dev server) are named and never touched; PARKED rows go to the review queue.

At rest this project is exactly one folder on the machine. Tool-made worktrees under `.claude/worktrees/` are tracks too.

---

## Session Report

<!-- End-of-session scorecard for long / batch / overnight sessions. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. Full spec: ~/.claude/golder-dev-os/SESSION-REPORT-SYSTEM.md -->

- **Session-report**: `on`   ← at the end of a long session (≥90 min, ≥5 problems solved) or any batch/overnight run, the AI emits a one-glance scorecard: ⏱ how long it ran · ✅ how many problems it solved · 💰 what value it brought · 🔧 how it could be better. Auto on batch runs (the return-report header), offered at `chat-close` on long sessions, "session report" anytime. Say "mute session reports" to set `off` (explicit-ask only).
- **Session-reports ledger**: `on`   ← appends a one-line trend row to `docs/SESSION-REPORTS.md` (offered, never silent — the value-over-time view). Say "session reports ledger off" to skip the ledger.

Seam-only, never mid-task — same flow protection as Quick Wins.

---

## Close Verdict

<!-- The close-verdict reflex — canonical spec: ~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md → rule 18. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. -->

- **Close-verdict**: `on`   ← default. Every turn that *finishes* a unit of work (prompt completed, feature/fix shipped and verified, review delivered) ends with a fixed two-part tail: second-to-last, the **next best step** (the next prompt in a running series, else the top runnable row of `docs/PROMPT-INDEX.md`, emitted as a paste-ready handover per `~/.claude/golder-dev-os/HANDOVER-FORMAT.md` — whole sandwich or one plain sentence, **never a "Next: run X" line + a bare-path fence**; if neither exists, say so — never fabricate one); last line, an honest **close verdict** — `✅ **Good to close.** <reason>` only when verification actually ran and passed AND everything is committed + pushed AND nothing is knowingly broken, otherwise `⚠️ **Not yet — <the one thing>.**` Never fires mid-task, mid-question, mid-blocker, or on conversational turns — seam-only, silence is the default. Say "mute close verdicts" to set `off` (explicit-ask only). Full spec: `~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md` → rule 18.

---

## Idea Pipeline

<!-- The idea-pipeline reflex — canonical spec: ~/.claude/golder-dev-os/IDEA-PIPELINE.md. Mirrored across CLAUDE.md / GEMINI.md / AGENTS.md; keep in sync. -->

- **Idea-pipeline**: `on`   ← default. **Capture → Prompts → Batch is the default work rhythm.** For any non-trivial unit of work, do not free-build it live: ① capture the idea (`docs/inbox/`), ② turn it into one or more scored + Automation-rated prompts (`prompt-new` — via `~/.claude/golder-dev-os/scripts/prompt-new.sh`), ③ run them in a risk-ordered batch (`batch-run` manifest procedure; single prompts via `scripts/prompt-run.sh`). Trivial hotfixes and conversational answers are exempt (route via `~/.claude/golder-dev-os/CHANGE-ROUTING.md`). At planning seams only, never mid-task. Spec: `~/.claude/golder-dev-os/IDEA-PIPELINE.md`.

---

## CONVENTIONS

### Structure
- Feature-first: `features/stopwatch/{components,types.ts}`; `app/` only renders the feature root; shared primitives live in `components/ui/`.
- File names are kebab-case (`timer-card.tsx`), matching the existing code.

### Timing
- Elapsed time is always derived from timestamps — never from counting ticks. Browsers and desktop webviews throttle or pause timers in hidden windows.

### Keyboard
- One global `keydown` listener in the feature root; ignore events while typing in inputs; whitelist the keys.
- Single-letter shortcuts must not fire while ⌘ / Ctrl / Alt is held (currently violated — ⌘R resets and ⌘D deletes a timer; see the deep dive's audit).
- The shortcuts panel, the README table, and the handler must stay in sync.

### Styling
- Colors only via the `--chrono-*` tokens (Tailwind `chrono-*` classes) — no hard-coded hex. Visual rules: `docs/DESIGN_LANGUAGE.md`.

### Persistence
- `localStorage` keys are namespaced `chrono-minimal-*-v<N>`; bump the suffix on any shape change and migrate on load.

---

## ATTRIBUTION — authorship fingerprint (opt-in)

If the operator has filled `<DATA-ROOT>/ATTRIBUTION.md` (author · author link · company · company link), every project they ship carries the authorship fingerprint; while that file still says `[NEEDS INPUT]`, attribution is off and nothing below applies. Canonical rules + per-stack snippets: `~/.claude/golder-dev-os/ATTRIBUTION-SYSTEM.md`; the strings themselves: `<DATA-ROOT>/ATTRIBUTION.md` (never paraphrase them).

- **Source files** (the ones you author): top-of-file comment — `Built by <AUTHOR> — <AUTHOR-LINK> · Powered by <COMPANY> — <COMPANY-LINK>`. Stripped at build, so zero runtime cost. Skip generated/vendored/JSON files (use `package.json` `author` instead).
- **Rendered apps/sites**: exactly one small, **visible** footer credit linking to `<COMPANY-LINK>` (the SEO backlink) + a `<meta name="author">` tag. Never hide the link — hidden links risk an SEO penalty.
- **Client / white-label sites**: same fingerprint, unless a contract forbids third-party credit — then drop the public footer credit and note the exception here.

---

## WHAT NOT TO BUILD IN THIS PHASE

- **The desktop app** — nothing gets built until Bappy approves a direction from `docs/plans/minimal-stopwatch-desktop-deep-dive.md`.
- **Accounts, cloud sync, SnapTask integration** — later phases. Design the data model for them now; build them later.
