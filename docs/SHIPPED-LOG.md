# Shipped Log — everything that reached master without you

> The per-item record of work the [ship gate](<FRAMEWORK-ROOT>/REVIEW-SYSTEM.md) pushed to a shared branch unattended. **The row is written BEFORE the push** — so a change cannot land here without a record, and "review later" has something to actually review. Every row carries the commit sha, which is the revert handle: `<FRAMEWORK-ROOT>/scripts/shipped-log.sh revert <sha>` prints the command to undo it.
>
> This is not a review queue. A shipped row is already live and never blocks you — it is filed at severity `nice` in `docs/REVIEW-QUEUE.md` so it can be spot-checked when there is time, never so it can jump ahead of real work. Canonical system: `<FRAMEWORK-ROOT>/REVIEW-SYSTEM.md` → "Risk-tiered shipping".

**Shipped: 0**  ·  ⬜ unreviewed: 0  ·  ✅ reviewed: 0

---

## Shipped — review later

> Newest last (append-only). `Reviewed` is `⬜` until the operator spot-checks it; moving a row to `## Reviewed` below is the operator's call, never an agent's.

| Filed | ID | Tier | What shipped | Commit | Produced by | Deploy | Reviewed |
|---|---|---|---|---|---|---|---|

---

## Reviewed

> Rows the operator has spot-checked. Kept, not deleted — this is the audit trail of what unattended shipping actually did.

| Filed | ID | Tier | What shipped | Commit | Produced by | Deploy | Reviewed |
|---|---|---|---|---|---|---|---|
