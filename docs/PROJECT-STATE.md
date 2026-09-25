# Minimal Stopwatch — Project State

_Last updated: 2026-09-26 04:14 GMT+6 · Cloned locally, wired to Dev OS 1.77.1, desktop deep dive delivered — decisions pending._

---

## What This Is

A keyboard-first multi-stopwatch for deep work: named timers, Focus and Zen modes, a compact view, and state that survives a reload. It's built for Bappy and oLab teammates who keep a small timer visible while they work.

- **Web:** live at https://stopwatch.olab.com.au (Vercel, auto-deploys `main`).
- **Next:** a desktop widget (macOS first, then Windows) on the same codebase.

**Stack**: Next.js 16.0.4 (App Router, fully static) + React 18.2 + TypeScript + Tailwind CSS 3.4 + lucide-react; `localStorage` only, no backend.
**Phase**: Pre-Phase 0. The desktop direction is proposed in `docs/plans/minimal-stopwatch-desktop-deep-dive.md` and awaits approval.

---

## Active Work

- **Waiting on decisions:** the desktop deep dive (audit + framework comparison + recommendation) needs Bappy's calls on 8 decisions (§9).
- **Done 2026-09-26:**
  - Repo cloned locally.
  - Golder Dev OS 1.77.1 wired: `CLAUDE.md` / `GEMINI.md` / `AGENTS.md` + the `docs/` scaffold.
  - Dev server pinned to port 3011.
  - Two live bugs verified in the running build (see Open Blockers).

---

## Next Steps

1. Bappy answers the decisions in the deep dive §9. The key ones:
   - Tauri 2 vs alternatives.
   - Vite vs Next.js static export.
   - Apple Developer ID.
   - Repo visibility.
   - Whether to start Phase 0 now.
2. Trust the dev-server config once so the auto-refresh hook works: run `bash ~/.claude/golder-dev-os/scripts/devserver-trust.sh trust` from the project root.
3. Scaffold the Phase 0 prompts with `prompt-new` and rank them in `docs/PROMPT-INDEX.md`, in this order:
   1. Next.js security upgrade.
   2. Timestamp timer engine + v1→v2 migration.
   3. Modifier-key guard + undo.
   4. Render performance.
   5. Lint/hygiene.
   6. In-app version badge.

---

## Open Blockers

- [ ] **Decisions pending.** The desktop direction needs Bappy's decisions (deep dive §9).
- [ ] **Repo visibility.** The repo is **public**. Decide on visibility before pushing the Dev OS wiring.
- [ ] **Live data loss.** Running time isn't saved while a timer runs, so a crash or force-quit loses the session. Verified 2026-09-26; fixed by Phase 0.
- [ ] **Destructive shortcuts.** ⌘D deletes and ⌘R resets the selected timer, with no undo. Verified 2026-09-26; fixed by Phase 0.
- [ ] **Security.** The live site runs `next@16.0.4`, which has critical advisories (`npm audit`). Fixed by Phase 0.

---

## Recent Decisions

| Date | Decision | Why |
|------|----------|-----|
| 2026-09-26 | Dev port pinned to **3011** (next free Next.js slot in the port registry) | One project, one port forever |
| 2026-09-26 | Deploy-gate set to `T0-T1-only` (provisional) | `main` auto-deploys to the live site; only safe tiers may auto-ship until Bappy says otherwise |
| 2026-09-26 | Kept the live subdomain `stopwatch.olab.com.au` (not the `<slug>.olab.com.au` default) | It's the URL people already use; the deviation is on record |

---

## Session Log

_Most recent first. Max 10 entries._

| Date | Summary |
|------|---------|
| 2026-09-26 | Cloned locally, wired Dev OS, audited the app, recommended a Tauri desktop direction. |
| 2025-12-04 | Focus/Zen title shortcuts; compact view and keyboard shortcut updates (last pre-Dev-OS commit). |
| 2025-12-02 – 12-03 | Shortcuts panel, reset-all, Enter auto-start, compact view toggle + play/pause polish. |
| 2025-11-30 – 12-01 | Zoom and move-to-top shortcuts, arrow-nav scrolling, design-language and technical guides. |
| 2025-11-29 | Auto-start new timers, arrow-key navigation, rebrand to Minimal Stopwatch. |
| 2025-11-28 | Focus/Zen modes, hour support, auto-hiding controls, spacebar + N shortcuts, hamburger menu. |
| 2025-11-27 | Next.js frontend set up with design tokens and `localStorage` persistence. |
| 2025-11-26 | Initial app; Supabase auth tried then removed in favour of `localStorage`-only persistence. |
