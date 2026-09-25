# Patterns — <Project Name>

**Owner**: [your name]
**Last updated**: <YYYY-MM-DD>

Per-project pattern log. Captures repeatedly-observed decisions, conventions, and corrections so future sessions don't re-litigate them and so high-confidence patterns can graduate to framework-wide defaults via the `pattern-sync` automation.

This file is **append-only during a build phase** and **reviewed at session close** by the `pattern-capture` automation. Do not delete entries — supersede them by adding a newer entry with a `Supersedes: <date>` line.

---

## How to use this file

1. **Capture during the work** — when the operator corrects an approach ("no, do it this way") or accepts a non-obvious choice ("yes that's right, keep doing that"), append an entry to the appropriate section.
2. **Review at session close** — the `pattern-capture` automation (NEXT-tier; see `~/.claude/golder-dev-os/ROADMAP.md`) reads this file plus the session transcript and proposes new entries.
3. **Promote to framework universals** — when a pattern shows up across multiple projects, `pattern-sync` lifts it into `~/.claude/golder-dev-os/UNIVERSAL-PRINCIPLES.md` (or the appropriate framework doc).

Each entry uses this shape:

> **<one-line title>** — <when this applies>. <The pattern itself>. <Why this won, in one sentence>.

---

## Code patterns

_Project-specific coding conventions that emerged during the build._

(empty — append as observed)

---

## Design patterns

_Visual / interaction choices that the project repeatedly converges on._

(empty — append as observed)

---

## Naming patterns

_File names, component names, table/column names, env var names, route patterns._

(empty — append as observed)

---

## Workflow patterns

_How the operator and the AI assistant collaborate on this project — recurring loops, preferences, escalations._

(empty — append as observed)

---

## Negative patterns (anti-patterns)

_Choices that LOOKED right but turned out wrong. Record what was tried, why it failed, and what replaced it. These are gold for future sessions._

(empty — append as observed)

---

## Promoted to framework

_Patterns that have graduated out of this file into `~/.claude/golder-dev-os/UNIVERSAL-PRINCIPLES.md` or a more specific framework doc. List with the date of promotion. Do NOT delete the original entry above — keep its provenance._

(empty — append on promotion)
