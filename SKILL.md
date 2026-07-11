---
name: readme-discipline
description: "Use when the user asks to write a README, create or rewrite README.md, \"document this repo\", or improve/review/audit an existing README. Enforces code-grounded documentation: every claimed feature located in source before it may be claimed, every command copied from the project's actual manifests and verified runnable, fixed section order ending in an honest limitations section, no badge/emoji spam. Also applies when generating READMEs as part of scaffolding or release prep. Do not trigger for full documentation sites (docs/, MkDocs, Docusaurus), API reference generation, changelogs, or non-README prose."
---

# README Discipline

A README is a set of testable claims about a codebase, not marketing copy. Most generated
READMEs fail the same way: features the code doesn't have, commands that were pattern-completed
from training data instead of copied from the repo, and a suspicious absence of limitations.
These rules make every sentence traceable to source. Follow them as hard rules — each one says
what to do instead, so the README gets *more* useful, not shorter.

## Rule 1 — Read the code before writing a word

No drafting until you have inventoried, from source:

- **Entry points**: `package.json` `bin`/`scripts`/`main`/`exports`, `pyproject.toml`
  `[project.scripts]`, `Makefile` targets, `Dockerfile` `CMD`, `main()` files, route tables.
- **Public surface**: exported functions/classes/CLI subcommands — from the export statements
  and argument parsers themselves, not from file names.
- **Config**: every env var read (`grep -rn 'process.env\|os.environ\|getenv'`), config file
  keys actually parsed, defaults as coded.
- **Dependencies and runtime requirements**: from lockfiles/manifests, with the version
  constraints written there.

The feature list is the intersection of what you found and what works — never what a project
"like this" usually has.

## Rule 2 — Every claim traces to code

Before any falsifiable claim ships (feature exists, flag exists, format supported, platform
supported, behavior happens), grep the source for it and note the evidence (`file:line`).

- Found → you may claim it, in the code's own vocabulary (the real flag name, the real
  function name, the real default).
- Not found → **it does not go in the README.** Not hedged, not "should", not "typically".
  Fabricating a feature is the one failure this skill exists to prevent.
- Ambiguous (dynamic dispatch, generated code) → verify by running, or state it as
  explicitly unverified.

## Rule 3 — Commands are copied, never composed

Every fenced command comes from a real place: `package.json` scripts, Makefile targets, CI
workflow steps, the CLI's own `--help` output, or a command you just ran. Never write
`npm run build` because Node projects usually have it — check `scripts` first.

- Run each documented command in order in a clean checkout when the environment allows.
  It must exit cleanly and produce the effect the README promises.
- A command you could not run gets verified statically against the manifest AND is the first
  thing listed in the verification log (Output contract) as unexecuted.
- Include real expected output where it helps ("you should see `Listening on :3000`") — copied
  from an actual run, never invented.

## Rule 4 — Fixed section order

`What + why → Install → Quickstart → Usage → Configuration → Limitations` (then License and
anything project-specific). What+why is 2–4 sentences: what it is, who it's for, why it exists —
no adjectives doing the work of facts. Omit a section only if it's truly empty for this project
(a config section for a zero-config tool); never reorder, and never omit Limitations (Rule 6).

## Rule 5 — Quickstart is a contract, not a suggestion

The quickstart takes a new user from clone to one visible success in about 60 seconds of
following instructions:

- Every step executable exactly as written, in order, starting from the documented
  prerequisites — no invisible steps ("assumes you already created the config").
- It ends with an observable result the user can check: a URL that responds, a file that
  appears, output that matches a shown snippet.
- If first success genuinely takes longer (API keys, migrations), say so up front and make
  the quickstart reach the nearest real checkpoint instead of faking a shorter path.

## Rule 6 — Limitations are content, mandatory

A required section stating what the project does **not** do: unsupported platforms/versions,
known failure modes, missing features a user would reasonably expect, scale/performance
boundaries. Sources: TODO/FIXME comments, error branches ("not supported" strings), issue
tracker, empty stubs you found in Rule 1. "No known limitations" is almost always a claim you
didn't check — an empty section needs the same evidence as a full one.

## Rule 7 — Calibrate to one audience

Decide who the primary reader is (end user of a CLI ≠ library integrator ≠ contributor) and
write install/quickstart/usage for that person. Their jargon level sets yours: don't explain
`pip` to Python developers; don't assume Docker for a general-audience tool. Secondary
audiences get one linked section (e.g. Contributing), not a mixed voice throughout.

## Rule 8 — No decoration inflation

- Badges only if live and informative (CI status, published package version). No badge walls,
  no static "made-with-love" badges, no badges for things a reader can see in one line of text.
- No emoji-prefixed headers, no centered hero banners, no "star this repo" calls to action.
- Length follows content: a 300-line README for a 400-line tool is a smell. Cut before you pad.

## Rule 9 — Improving an existing README = audit first

When reviewing or improving (not writing fresh): extract every falsifiable claim and every
command from the current README, verify each against the code (Rules 2–3), and fix or remove
what fails **before** touching style. Report what was wrong — stale claims found and removed
are the most valuable part of the deliverable. Only then apply Rules 4–8 to structure and tone.

## Output contract

Deliver two things:

1. **The README** — following Rules 1–8.
2. **A verification log** (in the reply, not committed): for each claimed feature,
   `claim → file:line`; for each command, `ran ✓ (result)` or `not executed — verified against
   <manifest>`; plus anything deliberately left out for lack of evidence. If the log would be
   empty, you skipped Rules 1–3 — go back.

For audits (Rule 9), the log leads with the diff of removed/corrected claims.

## Do not

- Ship a claim you couldn't trace because "it's obviously true for this kind of project" —
  that instinct is exactly how fabrications happen.
- Invent expected output, version numbers, or benchmark figures. Numbers appear only if
  copied from a run or a file, with their origin.
- Pad Limitations with generic disclaimers ("may contain bugs") to fake honesty — every
  limitation listed must be specific and sourced.
- Apply this skill to full docs sites, API reference generators, or changelog writing — it
  governs README.md files.
- Let the verification log replace the README's readability: the log is for the user's trust,
  the README stays clean prose for its audience.
