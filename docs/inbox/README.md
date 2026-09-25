# Project Inbox

Items waiting on the operator's attention for **this project**.

For the full system doc, see [`~/.claude/golder-dev-os/INBOX-SYSTEM.md`](~/.claude/golder-dev-os/INBOX-SYSTEM.md) (or whichever absolute path matches this machine).

## Quick reference

| Folder | What goes here |
|---|---|
| `discuss/` | Open thoughts — ideas, explorations, things to think about |
| `decide/` | Decisions that need the operator's call |
| `do/` | Things only the operator can do (not a Claude task) |
| `closed/` | Resolved items — historical only, agents don't read |

Open items are listed one-line each in [`INDEX.md`](INDEX.md) — **this project's** single pane.

This inbox is self-contained: project items live only here, never in the framework. The Dev OS keeps its own separate framework inbox at `<DATA-ROOT>/INBOX.md` (framework items only — it does not aggregate projects).
