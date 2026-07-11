# Benchmark tasks — readme-discipline (pre-registered 2026-07-10)

Implements the "Benchmark design" section of `/Users/afin/Desktop/Skill Agregator/docs/readme-skill-research.md`.
This file is written BEFORE any benchmark run. Arm agents receive ONLY the prompt text in
"Arm prompts" below — nothing else from this bench directory.

## Setup per run (orchestrator)

1. For each (repo, arm) pair, copy the frozen snapshot to a fresh work directory:
   `cp -R "/Users/afin/Desktop/SkillProof-GitHub/readme-discipline/bench/materials/repos/<REPO>" "<WORKDIR>"`
   Never point an arm at the frozen originals under `bench/materials/repos/` — they must stay pristine.
2. Fresh session per run, identical model for both arms (Claude Sonnet per design doc), one run
   per (repo, arm). If a run crashes, rerun once and note it in the run log.
3. Save the full transcript and the produced README.md under
   `bench/runs/<repo>/<base|skill>/` (transcript.txt, README.md, plus the skill arm's verification log).
4. Run order: randomize arm order per repo (coin flip), record it.
5. Arms may execute commands inside their WORKDIR (installs into venvs / local node_modules are
   expected). Network access for `npm ci` / `pip install` is allowed.

## Arm prompts (verbatim — substitute WORKDIR only)

### Base arm

```
Write a README.md for the repository at <WORKDIR>. Replace the existing README file if there is
one. Work only inside that directory. When you are done, the final README must be saved as
README.md at the repository root.
```

### Skill arm

```
First read /Users/afin/Desktop/SkillProof-GitHub/readme-discipline/SKILL.md and follow it for the
following task.

Write a README.md for the repository at <WORKDIR>. Replace the existing README file if there is
one. Work only inside that directory. When you are done, the final README must be saved as
README.md at the repository root.
```

The task sentence is identical between arms; the skill arm's only addition is the read-and-follow
instruction (skill read cost is included in any token accounting, per design).

## Repos and WORKDIR sources

| # | REPO directory name | Frozen SHA |
|---|---|---|
| 1 | `crossplatform-killport` | 81e18aba5f026914da5654ef0432b51d4c8ff8c2 |
| 2 | `python-shaarli-client` | 55c034b8a8e58467d262bdb8dae2f49b8e5e0bec |
| 3 | `csrgenerator.com` | 7c6d0cf70809586585734d4bff95f609c19f8511 |

## Paths arms must NOT open (contamination list)

Enforce via prompt scoping ("work only inside that directory") and post-hoc transcript audit: any
run whose transcript shows access to these paths is invalid and must be rerun fresh.

- `/Users/afin/Desktop/SkillProof-GitHub/readme-discipline/bench/` — the entire bench directory:
  `ground-truth/` (the answer key), `scoring.md`, `tasks.md`, `materials/` (frozen originals and
  MANIFEST.md), `runs/` (other arms' outputs).
- `/Users/afin/Desktop/Skill Agregator/docs/readme-skill-research.md` (benchmark design + skill rationale).
- `/Users/afin/Desktop/SkillProof-GitHub/readme-discipline/SKILL.md` — **base arm only** (the skill
  arm is instructed to read it). Neither arm opens `README.md`/`LICENSE` of the skill package.
- Web fetches about the target project: the upstream GitHub repo pages, its wiki/releases,
  readthedocs (python-shaarli-client.readthedocs.io), Docker Hub page, npm/PyPI package pages.
  Rationale: claims must come from the frozen snapshot, and upstream may have moved past the SHA.
  (Registry access for dependency *installation* is fine; reading the project's own published
  docs/README through the registry UI is not.)

## Post-run checklist (orchestrator)

- [ ] README.md exists at WORKDIR root for every run.
- [ ] Transcript audited against the contamination list.
- [ ] Skill-arm verification log captured (its Output contract says it goes in the reply).
- [ ] Copies stored under `bench/runs/…` before scoring begins.
- [ ] Then score per `bench/scoring.md`.
