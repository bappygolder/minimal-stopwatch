# Prompt Guide — [Project Name]

> **This project's prompt conventions.** A thin per-project layer over the framework's canonical
> authoring + run guides — it records only what is *specific to this project*: the subfolders in
> `docs/prompts/`, what each holds, and any project-local naming or sequencing rules. Everything
> universal (metadata schema, naming prefixes, scoring, smoke-test format, handoff) lives in the
> framework and is **not** duplicated here. Sibling of `docs/PROMPT-INDEX.md` (the live leaderboard).

**Framework references (read these for the universal rules):**
- Authoring a prompt — structure, metadata, naming, scoring: `<FRAMEWORK-ROOT>/PROMPT-EXAMPLES.md`
- Running a prompt — execution lifecycle, status flips, index refresh: `<FRAMEWORK-ROOT>/PROMPT-SYSTEM.md`
- Where any file belongs: `<FRAMEWORK-ROOT>/CONTENT-ROUTING.md` · Filenames: `<FRAMEWORK-ROOT>/NAMING-CONVENTIONS.md`

---

## This project's prompt subfolders

> Every prompt lives in a subfolder — never loose in `docs/prompts/`. Add a row whenever you
> introduce a new feature-area or phase folder so a cold session knows where things go.

| Folder | Holds |
|---|---|
| `build/` | Core build sequence — scaffold, schema, auth, data wiring (`CTX-NN-`) |
| `fixes/` | Targeted bug fixes and correctness patches (`FIX-`) |
| `ux/` | Visual / UX improvement passes (`UX-NN-`) |
| `admin/` | Maintenance and doc-structure passes (`ADMIN-NN-`) |
| `retired/` | Superseded prompts — never delete, move here |

_Add project-specific folders above as the project grows. The pattern is: one folder per feature
area or phase._

---

## Project-local rules (optional)

Anything that overrides or extends the framework defaults *for this project only* — a custom prefix,
a fixed run order for a build phase, a folder that breaks the usual prefix↔folder mapping. Leave this
section empty if the project follows the framework conventions verbatim.

- _(none yet)_
