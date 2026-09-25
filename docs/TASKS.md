# Minimal Stopwatch — Task Backlog

Quick tasks, configuration jobs, and one-off improvements that don't belong in the build prompt sequence. Pick these up whenever there's a spare moment or they become relevant.

> **Prompt vs Task**: If a task involves changes to multiple source files, make it a prompt file in `docs/prompts/`. If it's a config step, external dashboard action, one-off terminal command, or design asset — it belongs here.

> **Priority column**: `[$X · Uy · S=z]` or `[UNSCORED]`. See `~/.claude/golder-dev-os/PRIORITY-SYSTEM.md`.

---

## Setup / Dev OS

| # | Task | Priority | Effort | Notes |
|---|---|---|---|---|
| V-01 | Trust the dev-server config so the auto-refresh hook runs | [UNSCORED] | ~1 min | Bappy runs `bash ~/.claude/golder-dev-os/scripts/devserver-trust.sh trust` from the project root. By design, the AI never runs this |
| V-02 | Decide repo visibility before pushing the Dev OS wiring | [UNSCORED] | ~2 min | The repo is public. See deep dive §9 #5 |
| V-03 | Install the Rust toolchain (`rustup`) before Phase 1 | [UNSCORED] | ~5 min | Xcode is already installed; Tauri needs Rust |

---

## Distribution

| # | Task | Priority | Effort | Notes |
|---|---|---|---|---|
| D-01 | Enrol in the Apple Developer Program for a Developer ID + notarization | [UNSCORED] | ~30 min + Apple review | $99/yr. Needed before teammates install the Mac app (deep dive §9 #3) |
| D-02 | Register as a Microsoft Store developer | [UNSCORED] | ~20 min | Free for individuals. Phase 2 Windows distribution (deep dive §9 #4) |

---

## Code Quality

| # | Task | Priority | Effort | Notes |
|---|---|---|---|---|
| Q-01 | Fix the lint script (`next lint` was removed in Next 16) | [UNSCORED] | ~30 min | Folds into Phase 0 |
| Q-02 | Remove repo leftovers: `ST.webloc`, `stopwatch_app.jsx`, `netlify.toml`, the tracked empty `.env.local`, the empty `.windsurf` rule | [UNSCORED] | ~5 min | Ask before deleting |

---

## Known Bugs

Issues found but not yet fixed. Keep this section current — it feeds the verification gate in prompt files.

| # | Bug | Where | Status | Notes |
|---|---|---|---|---|
| B-01 | Running time isn't persisted while any timer runs (the debounced save is re-armed every frame). A crash or force-quit loses the session | `stopwatch-app.tsx:421-486` | ⏳ Open | Verified 2026-09-26: after 4 s at 60 fps, storage still read paused/0 ms. Phase 0 timer engine |
| B-02 | ⌘/Ctrl+D deletes and ⌘/Ctrl+R resets the selected timer (modifiers not checked). ⌘F/⌘Z/⌘M/⌘T also trigger app actions | `stopwatch-app.tsx:566-799` | ⏳ Open | Verified 2026-09-26. Phase 0 shortcut guard + undo |
| B-03 | `next@16.0.4` has 36 advisories, several critical (incl. an RCE in the React flight protocol) | `package.json` | ⏳ Open | Static prerender likely limits exposure; upgrade in Phase 0 |
| B-04 | The whole app re-renders every animation frame while a timer runs, and the keydown listener is re-bound every frame | `stopwatch-app.tsx:470`, `:806` | ⏳ Open | Battery cost for an always-visible widget. Phase 0 |
