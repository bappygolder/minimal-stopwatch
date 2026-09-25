# Smoke-Test Ledger — what hasn't been tested yet

> The standing index of outcomes awaiting a human smoke test. Canonical system: `~/.claude/golder-dev-os/REVIEW-SYSTEM.md`. Maintained by the `review` skill + batch-run Phase 4 — work the `⬜ untested` rows top-to-bottom. An outcome NOT on this list is assumed reviewed.
>
> **Write every row for a 5-second decision** (REVIEW-SYSTEM.md → "Written for a 5-second decision"): `What changed` = one plain-English line about the *user-visible* change, no jargon; `Test` = the quickest human check, in plain steps. The operator should be able to glance, test, and mark ✅/❌ without reading code or technical detail.

**⬜ Untested: 0**  ·  🔄 Testing: 0  ·  ✅ Passed (this cycle): 0  ·  ❌ Failed → fix queued: 0

_Last reviewed: —_

---

## ⬜ Awaiting smoke test

| Outcome | What changed | Where | Test | Status | Tested | Produced by | Issue → fix |
|---|---|---|---|---|---|---|---|
| _(none yet — batch runs and untested-shipped work append here)_ | | | | | | | |

## ✅ Reviewed & cleared (recent)

| Outcome | What changed | Tested | Produced by | Result |
|---|---|---|---|---|
| _(passed items move here; prune periodically)_ | | | | |

## ❌ Failed → fix queued

| Outcome | Issue | Fix prompt | Re-test after |
|---|---|---|---|
| _(failed reviews land here with the fix prompt they spawned)_ | | | |

---

### How a row gets here
- **From a batch run** — the runner's return report appends each held / flagged / behavior-changing outcome as `⬜ untested`.
- **From normal work** — anything shipped without a live smoke test (rare) gets a row too.

### How a row leaves
- **✅ passed** → move to "Reviewed & cleared"; if it was a held branch, merge it (+ one version bump for the merged unit).
- **❌ failed** → move to "Failed → fix queued", capture the issue, scaffold a fix prompt (`prompt-new`, rated for the next batch), re-test after that batch runs.
