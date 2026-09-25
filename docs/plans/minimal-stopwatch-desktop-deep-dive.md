# Minimal Stopwatch — Desktop Deep Dive (audit + direction)

**Status**: 🟡 Proposed — waiting on Bappy's decisions (§9). Nothing in §6–§8 is built yet.
**Written**: 2026-09-26 · audit of `main` @ `d5a57cc` (last commit 2025-12-04) · desktop-framework facts checked the same day against primary sources.

## Recommended Model
- Model: Fable 5.1 (`claude-fable-5-1`) for architecture/prompt authoring; Opus 5.5 (`claude-opus-5-5`) for the Phase 0–1 builds
- Complexity: High
- Reason: new toolchain (Rust/Tauri), a timing-engine rewrite, and platform-specific window behaviour — mistakes are subtle and hard to spot by eye.

---

## 1. TL;DR

1. **Build the desktop app with Tauri 2 around the existing web UI.** One React codebase serves the browser version (it stays) and native Mac + Windows apps. Downloads are about 5 MB, against about 90 MB for Electron, and every widget behaviour you asked for maps to a supported API (§5).
2. **Fix the foundation first — it's the real work.** The live app has three high-severity issues (§3):
   - Running time isn't saved while a timer runs.
   - ⌘R resets the selected timer and ⌘D deletes it.
   - The deployed Next.js version carries critical security advisories.

   The same fix — a timestamp-based timer engine — also makes the desktop widget battery-light and makes SnapTask sync straightforward.
3. **The design is its own track.** The concept is:
   - A floating glass **pill** that shows the active timer.
   - The pill expands into a **panel** with the list.
   - The existing **Focus** and **Zen** modes stay.

   Liquid Glass on macOS 26+ is an optional material with a vibrancy fallback. Prototype it in the browser before any Rust is written (§6).

---

## 2. What exists today

| Item | State |
|---|---|
| App | Keyboard-first multi-stopwatch: named timers, auto-start on title commit, Focus (in-window) + Zen (fullscreen), zoom 0.5–3×, compact view, drag + keyboard reorder, shortcuts panel, `localStorage` persistence |
| Code | `features/stopwatch/components/stopwatch-app.tsx` (1,452 lines: state, shortcuts, persistence, menu, modals, compact row) + `timer-card.tsx` (509 lines). Legacy demo `stopwatch_app.jsx` (598 lines) at the root, unused |
| Stack | Next.js 16.0.4 (App Router) + React 18.2 + TypeScript + Tailwind 3.4 + lucide-react; no backend |
| Hosting | **Vercel** project `minimal-stopwatch` → https://stopwatch.olab.com.au, auto-deploys `main`. (`netlify.toml` is a leftover; Netlify does not serve it) |
| Repo | github.com/bappygolder/minimal-stopwatch — **public**, 65 commits, one stale branch (`feature/ux-theming-and-history`, 0 commits ahead of `main` — nothing to merge) |
| Build | ✅ `next build` passes; both routes prerender as fully static |
| Lint | ❌ `npm run lint` is broken — `next lint` was removed in Next 16 |

**Worth keeping (it's good):**
- The complete keyboard model. Its muscle memory is the product's identity, so carry it to desktop unchanged.
- The `--chrono-*` token system, which makes transparency and glass themes a token swap.
- Compact view, which is the seed of the desktop panel.
- Catch-up of elapsed time on reload.
- AI-readable docs.

---

## 3. Audit findings (ranked)

Findings 1 and 2 were **verified in the running local build** (2026-09-26), not just read from code.

| # | Sev. | Finding | Where | Fix |
|---|---|---|---|---|
| 1 | 🔴 | **Running time is never saved while any timer runs.** The 500 ms debounced save is cancelled and re-armed on every animation frame, so it only fires after a pause. **Verified:** after 4 s running at 60 fps, storage still read "paused, 0 ms" while the screen showed 00:03.98. A crash, force-quit, OS restart or tab discard loses everything since the last pause. `beforeunload` rescues a normal tab close only — and it is not reliable on app quit inside a desktop webview, so on desktop this would lose time on *every* quit. | `stopwatch-app.tsx:421-444` (save), `:458-486` (per-frame `setTimers`) | Timestamp engine (§6.1): persist on start/stop/rename only; derive elapsed at render |
| 2 | 🔴 | **Single-key shortcuts ignore modifiers.** ⌘/Ctrl+D **deletes** the selected timer and ⌘/Ctrl+R **resets** it, with no undo. ⌘F enters Focus, ⌘Z goes fullscreen Zen, ⌘M opens the menu and ⌘T starts a title edit. **Verified:** ⌘D took the timer list from 3 to 2; ⌘R reset a running timer to 00:00. | `stopwatch-app.tsx:723-766` (and `:572`, `:768`, `:789-799`) | Skip single-key shortcuts when ⌘/Ctrl/Alt is held; add undo (toast + ⌘Z) for delete/reset |
| 3 | 🔴 | **`next@16.0.4` has 36 security advisories, several critical.** They include GHSA-9qr9-h5gf-34mp, an RCE in the React flight protocol (the Dec-2025 "React2Shell" class). `postcss` and `nanoid` are rated high. The live site is fully prerendered and uses no server features or `next/image`, which likely limits real exposure — but a known-critical version is deployed. | `npm audit --omit=dev` | Upgrade to `next@16.3.6`+ now. Moving to a static SPA (§6.3) removes the server runtime entirely |
| 4 | 🟠 | **The whole app re-renders 60–120×/s while a timer runs.** `setTimers` runs every frame, and the global `keydown` listener is torn down and re-added every frame (effect deps include `timers`). The CPU/battery cost is invisible in a tab, but it matters for an always-visible desktop widget. | `:470`, `:806` | One clock that only the digits subscribe to: 60 fps when centiseconds show, 1 Hz in pill / menu-bar mode |
| 5 | 🟠 | **Dependency drift.** React 18.2 runs under Next 16 (the App Router vendors React 19 anyway), `eslint-config-next@14`, ESLint 8 (EOL), and browserslist data 10 months stale. | `package.json` | Align versions; ESLint 9 flat config |
| 6 | 🟡 | **IDs can't survive sync.** IDs are incrementing integers that reset to 1 on "reset all", and timers carry no timestamps (`createdAt` / `updatedAt`), so IDs collide across devices. | `types.ts`, `:263-274`, `:734` | UUIDs + timestamps (§6.1) |
| 7 | 🟡 | **Duplicated logic.** Time formatting exists 3× and the title-input Enter/Shift/⌘ handling 2× (card vs compact row). | `timer-card.tsx:118-161, 205-208`; `stopwatch-app.tsx:80-136` | Shared `formatElapsed()` + `useTitleInput()` |
| 8 | 🟡 | **Docs have drifted.** The root README lists 7 of ~20 shortcuts. The panel is hand-written separately from the handler. The menu shows `v1.0` while `package.json` says `0.1.0`. `architecture.md` describes an `isZenMode` state that no longer exists. | README, `:1132`, `docs/architecture.md` | One shortcut registry drives handler + panel + README; wire Dev OS version-control |
| 9 | 🟡 | **Accident-prone interactions.** `D` deletes instantly. Clicking *anywhere* on a card toggles start/stop. | `:723-728`, `timer-card.tsx:260-263` | Undo; limit click-to-toggle to the digits |
| 10 | 🟡 | **Repo hygiene.** Stray `ST.webloc` (a Finder shortcut to SnapTask's URL), unused `stopwatch_app.jsx`, dead `netlify.toml`, an empty `.env.local` that is *tracked*, and an empty `.windsurf` rule. | root | Remove or archive (ask first) |
| 11 | 🟡 | **Accessibility.** Icon-only buttons rely on `title` attributes, there's no live region for the running time, and hint/footer text has low contrast. | various | aria-labels, contrast pass |

**Design-system alignment notes** (against `<DATA-ROOT>/DESIGN-SYSTEM.md`):
- **COL-02** (one accent, primary action only): the indigo accent currently also marks focus rings, inputs and the compact toggle.
- **SEC-01**: the menu and modals pop instead of easing both ways. Several modals mount and unmount without an exit transition.
- **SPACE-01**: a few off-grid sizes.

None of this is urgent. Fold it into the desktop redesign rather than patching the web version separately.

---

## 4. Desktop options compared

Facts checked 2026-09-26. Key sources: crates.io, the Tauri/Electron release pages, and the GitHub issues cited below.

| Option | Reuses the web UI | Size / memory (small app) | Mac look | Windows | Widget behaviours | Verdict |
|---|---|---|---|---|---|---|
| **Tauri 2** (Rust shell + system webview) — stable **2.11.6** (2026-09-19) | ✅ 100 % | ~5 MB app · ~95–110 MB RAM on macOS | Vibrancy ✅ · **Liquid Glass**: via `tauri-plugin-liquid-glass` / `window-vibrancy` today; built-in effect merged for **2.12** (PR #14454, 2026-09-22, not yet released) | ✅ Mica / Acrylic | All available: core APIs + official plugins; over-full-screen via community `tauri-nspanel` (active, fixes merged 2026-09-19) | ✅ **Recommended** |
| **Electron** — **44.4.5** | ✅ 100 % | ~90 MB download · ~370 MB RAM | Vibrancy ✅ · Liquid Glass ❌ (native PR closed unmerged; community add-on unmaintained, private API) | ✅ | Everything built in (panel, `setOpacity`, click-through that still sees hover) | Fallback only |
| **Native SwiftUI/AppKit** (+ a separate Windows app) | ❌ full rewrite | Tiny | **Best**: real Liquid Glass, morphing glass, live desktop widgets, App Store-safe | ❌ second codebase (C#/WinUI) | All | Only if a Mac-only premium app becomes the product |
| **Wails v3** (Go) | ✅ | ~8 MB | Liquid Glass built in | ✅ | Panels, all Spaces, hotkeys, tray built in | Watch — **still beta** (v3.0.0-beta.26) |
| **Flutter** | ❌ rewrite in Dart | ~20–40 MB | Glass only *inside* the window | ✅ | Via packages | No |
| **Electrobun** | ✅ | ~12–14 MB | ❌ | ✅ | Partial (no effects / opacity / monitor APIs documented) | Too young (runtime replaced Aug 2026) |

---

## 5. Why Tauri 2 — and what it does *not* do for free

**Every behaviour you asked for maps to a supported API:**

| You asked for | How |
|---|---|
| "Sticky" — stays in view | `alwaysOnTop`, plus an optional "pin to desktop" layer (`alwaysOnBottom`) |
| Stays visible on every Space and over full-screen apps | `visibleOnAllWorkspaces` + `tauri-nspanel` (NSPanel: floats over full-screen apps, never steals focus) |
| "As transparent as we need" | Transparent window. Opacity is driven by CSS (background alpha + content) with an optional glass material, and it solidifies on hover |
| One screen or several | Enumerate monitors. Choices: pin to a display, follow the active display, or mirror on all (one window per display, shared state) |
| All shortcuts work | The same in-window shortcuts, plus **global hotkeys** (`global-shortcut` plugin) that work while another app has focus |
| Menu-bar presence | Tray icon with the **live running time as text** next to it (macOS) |
| Launch at login, remember where it was | `autostart` + `window-state` plugins |
| Updates for the team | `updater` plugin — signed updates served from GitHub Releases |
| Later: accounts / SnapTask | `deep-link` plugin for the sign-in callback; the same Supabase auth as SnapTask |

**The three real risks, and what to do about each:**

1. **Glass/transparency on macOS is the fragile part.**
   - Transparent windows need `macOSPrivateApi`. That rules out the **Mac App Store**; direct download with a Developer ID is fine.
   - Packaged apps **crash on macOS 27** with Liquid Glass behind the webview (`tauri-apps/window-vibrancy#229`, open).
   - A DMG can lose its transparency (`tauri-apps/tauri#13415`).
   - *Mitigation:* ship glass as an optional material with vibrancy/solid fallbacks, and test a notarized DMG on macOS 26 **and** 27 in week one. macOS 27 shipped 2026-09-14; your Mac runs 26.6.2.
2. **A few widget behaviours need a little Rust or community code.**
   - Over-full-screen needs `tauri-nspanel`.
   - There's no native whole-window opacity API (CSS covers it).
   - Click-through "ghost mode" can't also detect hover (Electron can).
   - *Mitigation:* budget a small Rust module, and toggle ghost mode with a hotkey.
3. **Windows uses a different engine** (WebView2/Chromium vs WebKit on Mac).
   - RAM there is ~300 MB (WebView2 processes).
   - There's no tray text, and "all desktops" is set by the user via Task View.
   - *Mitigation:* test on both platforms from the first desktop build, and keep all time math timestamp-based.

**Toolchain:** Xcode is installed; Rust isn't yet (one `rustup` install). Tauri builds a universal macOS binary (Apple Silicon + Intel).

---

## 6. Proposed architecture

```text
minimal-stopwatch/
├── src/
│   ├── core/                 ← pure TypeScript, no React: timer engine, reducer, storage adapter,
│   │                            shortcut registry — unit-tested; reusable by SnapTask later
│   ├── features/stopwatch/   ← today's React UI, refactored onto core/
│   └── platform/             ← isDesktop() + desktop-only UI (pill, opacity, display picker)
├── src-tauri/                ← desktop shell (Rust): windows, tray, global hotkeys, nspanel, plugins
└── docs/
```

### 6.1 Timer engine: timestamps, not ticks (fixes audit #1, #4, #6; enables sync)

```ts
type Timer   = { id: string /* uuid */; label: string; order: number;
                 createdAt: number; updatedAt: number; resetAt?: number; archivedAt?: number;
                 taskRef?: string /* future SnapTask link */ };
type Session = { id: string /* uuid */; timerId: string; deviceId: string;
                 startedAt: number; endedAt: number | null };
// elapsed(timer) = Σ over sessions after resetAt of ((endedAt ?? now) − startedAt)
// running(timer) = it has an open session
```

- **Nothing to save while running.** A start writes one row and a stop writes one row. A crash mid-run loses nothing; the open session resumes on relaunch.
- **History for free.** "What did I spend today on X?" is a query, not a feature.
- **Sync-ready.** Sessions are append-only, carry UUIDs and a device ID, and merge cleanly across devices. They map 1:1 onto a SnapTask time entry.
- **Reset keeps history.** Reset sets `resetAt` instead of deleting.
- **Migration.** Each v1 timer becomes a Timer plus one closed Session of its `elapsedMs` (and an open one if it was running) under a new `-v2` storage key.
- **Decide explicitly how sleep/idle counts.** Proposal: wall-clock time, plus a desktop "You were away 42 min — keep or discard?" prompt on wake.

### 6.2 Rendering

One shared clock (`useNow(precision)`) that only the digit components subscribe to:
- **60 fps** only when centiseconds are visible *and* the window is visible.
- **1 Hz** in pill and menu-bar mode.
- **Nothing** when no timer runs.

### 6.3 Build: move to Vite + React (recommended)

The app uses zero Next.js server features. Tauri's native path is Vite. SnapTask is Vite + React 18 + Tailwind + lucide + vitest, so shared components and a shared `core/` become cheap.

Going static also removes the entire Next server-vulnerability class (audit #3). Cost: roughly two components plus a layout. Hosting stays on Vercel.

*Alternative:* keep Next with `output: 'export'`. It works with Tauri, but it's more friction for no gain. This deviates from the Next.js stack default in PREFERENCES — hence decision #2 in §9.

### 6.4 Everything else

- **Shortcut registry.** One table (`id · keys · scope: window|global · label · action`) drives the keydown handler, the shortcuts panel, the README, and the desktop global hotkeys. Rebinding comes later for free.
- **Storage adapter.** Same `localStorage` code on web and desktop to start (the webview's storage lives in the app-data folder). Swap to file/SQLite behind the adapter when sync arrives.
- **Desktop-only UI.** Pill, opacity/material, display picker, ghost mode and launch-at-login sit behind `isDesktop()`, so the web build never shows them.

---

## 7. Desktop design concept

**North star** (from `docs/DESIGN_LANGUAGE.md`): *"a precision instrument that gets out of the way"* — calm, precise, keyboard-first.

### The three surfaces

| Surface | What it is |
|---|---|
| **Pill** (default) | A 224 × 48 floating glass capsule (8-pt grid, SPACE-01). Shows a status dot, the timer name and `HH:MM:SS` (no centiseconds, so 1 Hz). Hover fades in ▶︎/❚❚, next-timer and expand. Drag anywhere; snaps to edges and corners; remembers its spot per display |
| **Panel** | Expands from the pill: today's compact view restyled as glass — all timers, arrow-key nav, `N` to add, `Esc` to collapse |
| **Focus / Zen** | Today's Focus as a resizable window; Zen full-screens it on the chosen display |
| **Menu bar** | Live time of the active timer next to the icon; click opens the panel |

### Settings (desktop only)

- **Opacity** 0–100 % (text stays legible, with a subtle shadow at low opacity). "Solid on hover" toggle.
- **Material:** Liquid Glass (macOS 26+) · Vibrancy · Solid · Clear.
- **Layer:** Float on top (default) · Normal · Pinned to desktop.
- **Display:** Main · a specific display · follow active · mirror on all.
- **Ghost mode:** clicks pass through; toggled by a hotkey.
- **Global hotkeys:** rebindable. Defaults avoid system shortcuts (e.g. *not* ⌥⌘Space, which opens Finder search) — proposed ⌃⌥⌘T start/stop · ⌃⌥⌘N new · ⌃⌥⌘H show/hide · ⌃⌥⌘G ghost.

### Motion and color (your design system)

- **SEC-01:** pill ↔ panel expand/collapse eases both ways at 200–260 ms on `cubic-bezier(0.23, 1, 0.32, 1)`; reduced-motion keeps the fade and drops the movement.
- **Nothing animates on high-frequency keyboard actions** (start/stop, arrows).
- **COL-02:** one accent, used on the primary action (start/stop) only. Running/paused are functional status colors.
- **Respect macOS Reduce Transparency** by falling back to the Solid material.

### Open design question for the prototype

Should pill ↔ panel be **one window that resizes** or **two windows sharing state**? Native window resizing can't animate as smoothly as in-page motion, so the prototype should settle this before any Rust is written.

---

## 8. Roadmap (proposed)

| Phase | Outcome | Ships to | Dev OS lane |
|---|---|---|---|
| **0 — Foundation** | Security upgrade; timestamp engine + v1→v2 migration; modifier guard + undo; render perf; lint fixed; hygiene; in-app version badge (Dev OS version-control) | stopwatch.olab.com.au (web users benefit immediately) | Prompt-first on `main`, one prompt per concern |
| **1 — Desktop MVP (Mac)** | Vite move; Tauri shell; pill + panel + focus; opacity + vibrancy; always-on-top + all Spaces + over full-screen; global hotkeys; tray with live time; launch at login; display picker; signed + notarized DMG | You + Mac teammates | **Branch** (`desktop`) — new toolchain, structural change |
| **2 — Polish + Windows** | Liquid Glass material (Tauri 2.12); ghost mode; mirror on all displays; away-detection prompt; Windows build (Mica) + signing/Store; auto-updates; settings window | Team (Mac + Windows) | Branch |
| **3 — Accounts, sync, SnapTask** | Supabase auth shared with SnapTask; session sync; history view; "start timer for this action" from SnapTask and log the duration back | Everyone | Branch + decision record |

Phase 0 is valuable **regardless of the desktop decision**. It fixes live data-loss and security issues, so it can start today.

When a phase is approved, its prompts are scaffolded with `prompt-new` (IDs allocated there, never invented here), ranked in `docs/PROMPT-INDEX.md`, and run via `prompt-run` / `batch-run`.

### SnapTask integration path

SnapTask is Vite + React 18 + Supabase + zustand, offline-first on IndexedDB (v0.142.0).

1. **Phase 0 (free now):** UUIDs + sessions + `deviceId` + optional `taskRef`, so nothing needs re-modelling later.
2. **Phase 3:**
   - One login, via SnapTask's Supabase project and auth.
   - An append-only `sessions` table.
   - Deep links (`minimal-stopwatch://start?task=…`) so SnapTask can start a timer.
   - Stopping writes the duration back onto the SnapTask action.
3. **Later:** publish `core/` as a package SnapTask imports. The shared stack makes this cheap.

**History lesson.** Supabase auth + persistence was wired into this app once (2025-11-26) and removed the same day in favour of `localStorage`. Phase 3 should therefore add auth **on top of** the local-first session model, never make it a prerequisite for the timer working.

---

## 9. Decisions needed from Bappy

| # | Decision | Recommendation |
|---|---|---|
| 1 | Desktop framework | **Tauri 2** (Electron as fallback; native Swift only for a Mac-only premium product) |
| 2 | Build tool | **Move to Vite** (aligns with Tauri + SnapTask). Alternative: keep Next.js as a static export |
| 3 | Apple Developer ID ($99/yr) | **Yes before sharing with teammates.** Without it, each person must approve the app in System Settings → Privacy & Security → *Open Anyway* (macOS 15+ removed the Control-click bypass). You alone can run it unsigned during Phase 1 |
| 4 | Windows distribution (Phase 2) | **Microsoft Store** — free for individual developers since Sept 2025, and it signs the app. Azure Artifact Signing ($9.99/mo) requires an org in an eligible country (Australia qualifies) or an individual in the US/Canada |
| 5 | Repo visibility | The repo is **public**. Pushing the Dev OS wiring publishes your framework's working conventions while the framework repo itself stays private until your GO. Options: make this repo private (recommended if the desktop app is commercial), push anyway, or keep the Dev OS files local |
| 6 | Deploy-gate | Set to `T0-T1-only` (safe tiers may auto-ship to the live site). Change it if you want `blocked` |
| 7 | Start Phase 0 now? | **Yes.** It's independent of #1–#2 and fixes live data loss |
| 8 | Design prototype first? | **Yes.** A clickable browser prototype of pill / panel / focus with opacity + glass, before any Tauri code (UI-BUILD Layer 1, on your go) |
