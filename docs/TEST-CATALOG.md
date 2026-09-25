# Workflow Test Catalog — user-perspective regression tests

> Reusable, end-to-end test scripts run from the user's seat (*go to page → add item → delete item → …*). Canonical system: `~/.claude/golder-dev-os/REVIEW-SYSTEM.md`. Distinct from the [Smoke-Test Ledger](SMOKE-TESTS.md): a ledger entry tests **one change**; a catalog test is a **whole journey** you re-run after any change touches its area.

**How to run:** pick a test, do the steps exactly as a user would, compare to **Expected**. Record `✅` / `❌` + the date in the row. A `❌` becomes a fix prompt for the next batch (same loop as the ledger).

---

## Core flows

### WT-01 · Add an item
- **Area:** [main list / capture]
- **User goal:** Create a new item and see it appear.
- **Steps:** 1. Open the app. 2. Tap **＋**. 3. Type `Buy milk`. 4. Save.
- **Expected:** The item appears at the top of the list; no error; persists after refresh.
- **Last run:** — · **Result:** — · **Issues:** —

### WT-02 · Delete an item
- **Area:** [main list]
- **User goal:** Remove an item cleanly.
- **Steps:** 1. Open the app with at least one item. 2. Open the item's actions. 3. Delete. 4. Confirm.
- **Expected:** The item disappears; count updates; stays gone after refresh; undo works if offered.
- **Last run:** — · **Result:** — · **Issues:** —

### WT-03 · [Edit / update an item]
- **Area:** [ ]
- **User goal:** [ ]
- **Steps:** 1. [ ] 2. [ ] 3. [ ]
- **Expected:** [ ]
- **Last run:** — · **Result:** — · **Issues:** —

## Navigation

### WT-10 · [Reach each primary screen]
- **Area:** [nav]
- **User goal:** Land on every primary screen without a dead end or 404.
- **Steps:** 1. From home, open each nav item in turn. 2. Back out each time.
- **Expected:** Every destination loads; no broken link; active state is correct.
- **Last run:** — · **Result:** — · **Issues:** —

---

> Add a test per meaningful user action as the app grows. Keep steps in **plain language a non-developer could follow** — the point is to test what the user does, not what the code does. Group new tests under an area heading; number within a band (Core 01–09, Nav 10–19, etc.).
