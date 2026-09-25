# Roadmap — Minimal Stopwatch

**Last updated**: 2026-09-26 — every phase below is **proposed**. Detail, rationale and the open decisions are in [`plans/minimal-stopwatch-desktop-deep-dive.md`](plans/minimal-stopwatch-desktop-deep-dive.md).

---

## Phase 0 — Foundation (next)

**Goal**: The live web app stops losing time, stops deleting timers on ⌘D/⌘R, and runs on a timer engine the desktop app and SnapTask sync can build on.
**Status**: ⏳ Proposed — can start before the desktop decision

### In scope
- [ ] Upgrade `next` past the critical advisories (or move to a static Vite SPA if decision #2 lands first)
- [ ] Timestamp-based timer engine (timers + sessions, UUIDs, `deviceId`) with a v1 → v2 storage migration
- [ ] Single-key shortcuts ignore ⌘/Ctrl/Alt; undo for delete and reset
- [ ] Only the digits re-render; 1 Hz when centiseconds are hidden
- [ ] Working lint (ESLint 9); remove repo leftovers (`ST.webloc`, `stopwatch_app.jsx`, `netlify.toml`) after sign-off
- [ ] In-app version badge + release notes (Dev OS version-control)

### Explicitly deferred
- Desktop shell → Phase 1
- Accounts / sync → Phase 3

---

## Phase 1 — Desktop MVP (macOS)

**Goal**: A signed, notarized Mac app — a floating glass pill that expands to a panel — with every web shortcut plus global hotkeys.
**Status**: ⏳ Not started — needs decisions #1–#3

- Build moves to Vite (if approved); Tauri 2 shell on a `desktop` branch
- Pill, panel, and Focus/Zen surfaces; opacity + vibrancy; always on top, on every Space, over full-screen apps
- Global hotkeys, menu-bar time, launch at login, remembered position, display picker

---

## Phase 2 — Polish + Windows

**Goal**: The team on Mac and Windows gets auto-updating builds with the full widget feature set.
**Status**: ⏳ Not started

- Liquid Glass material (Tauri 2.12), ghost (click-through) mode, mirror on all displays, away-detection prompt
- Windows build (Mica) distributed through the Microsoft Store or signed; auto-updates; settings window

---

## Phase 3 — Accounts, sync, SnapTask

**Goal**: One login shared with SnapTask; timers sync across devices; SnapTask actions can start a timer and receive its duration.
**Status**: ⏳ Not started

---

## Future Considerations

- Native Swift "premium Mac" edition — only if Mac-only polish becomes the product
- History and reporting view ("where did today go?") built on the session log
- Mac App Store — blocked while transparent windows need Tauri's private-API flag
