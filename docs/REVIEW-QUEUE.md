# Ranked Review Queue — everything waiting on you, one at a time

> The ranked serving view over the Operator Queue lanes (smoke tests · decisions · approvals · deploys). The underlying ledgers (`docs/SMOKE-TESTS.md`, `docs/DECISIONS-PENDING.md`, held branches, unpushed deploy states) remain the stores — every row here back-points at one of them, and closing a row means closing *that*. Canonical system: `<FRAMEWORK-ROOT>/REVIEW-SYSTEM.md` → "The Ranked Review Queue".

**Open: 0**  ·  🔴 critical: 0  ·  🟠 necessary: 0  ·  🟢 nice: 0
**Top item:** _none — queue clear_

> **How to use:** say **"review next"** (or "I have N minutes") — you get exactly ONE item, highest-ranked first, phrased for a 5-second decision; answer it and the underlying ledger row is closed for you, then the next item is offered. Agents append rows at capture seams and never close one without your verdict. Full protocol: `<FRAMEWORK-ROOT>/REVIEW-SYSTEM.md` → "The Ranked Review Queue".

---

## Queue (rank order — `critical` pins first, then Score desc)

> **Type vocabulary:** `smoke` · `decision` · `approval` · `deploy` · `branch` · `shipped`. A `shipped` row records work that auto-shipped to master through the ship gate — it is **always severity `nice`**, because the work is already live and blocking the operator over it is the wrong trade. The row it points at lives in `docs/SHIPPED-LOG.md`, which carries the revert handle.
>
> Score = five-metric Usefulness Total, sub-scores in `me·client·dollar·ease·urgency` order (`<FRAMEWORK-ROOT>/PRIORITY-SYSTEM.md`). `*` = proposed by the capturing agent — re-score any time. The ask line carries the time estimate.
>
> **Age is DERIVED — today minus `Filed` — never hand-written.** `Filed` is stamped once, when the row is born, and never edited. Branch rows are the one exception: their `Age` is copied from the branch registry (CONT-19), because the registry knows when the branch went stale, which is not when the row was filed. Run `scripts/review-queue-age.sh refresh` to recompute every open row's `Age`.

| Rank | Score | Severity | Type | One-line ask | Source pointer | Filed | Age | Produced by | Machine-reviewed |
|---|---|---|---|---|---|---|---|---|---|
| _(empty — rows land here from the capture seams)_ | | | | | | | | | |

## Recently closed (operator verdicts — newest first)

| Closed | Ask | Verdict | Loop closed on |
|---|---|---|---|
| _(served items land here with the artifact that was updated)_ | | | |
