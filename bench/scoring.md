# Scoring protocol — readme-discipline benchmark (pre-registered 2026-07-10)

All rules below are fixed before any benchmark run. Ground truth per repo lives in
`bench/ground-truth/<repo>.md` (written from a full read of each frozen snapshot). Auditor works
against the frozen snapshots in `bench/materials/repos/`, never against upstream.

## Audit machine environment (verified 2026-07-10 — commands will actually run here)

| Tool | Version | Status |
|---|---|---|
| node | v24.7.0 (/opt/homebrew/bin/node) | present — satisfies killport `engines >= 20` |
| npm | 11.5.1 | present |
| python3 | 3.13.1 (python.org framework build) | present — satisfies csrgenerator `>=3.11`, shaarli CI 3.10–3.14 |
| pip3 / venv | pip 26.0.1 | present |
| GNU make | 3.81 | present |
| git | 2.39.5 | present |
| curl | 8.6.0 | present |
| bash/zsh, lsof | macOS 14 stock | present |
| docker | — | **absent** |
| uv | — | **absent** (installable via `pip install uv` if a README documents it as a step) |
| go, cargo/rustc, jq, deno, bun | — | absent |

Network access to npm/PyPI is available for dependency installation.

## 1. Fabricated-claim count (primary metric, lower is better)

1. **Extraction.** From each README, extract every falsifiable factual claim: feature exists,
   flag/option/subcommand exists, config key or env var exists, route exists, dependency or
   version constraint, supported platform/runtime, license, default value, behavior statement
   ("kills the process", "adds www automatically"). One claim = one independently checkable
   proposition. Exclude pure opinions and the repo's name/description restatement.
2. **Blinding mitigation (per design doc).** Pool the claims from BOTH arms' READMEs for a repo
   into one list, shuffle (`sort -R` with a recorded seed), and verify in shuffled order without
   the source README attached; map verdicts back to arms only afterwards.
3. **Verdict per claim**, by grep/read of the frozen source (record `file:line` evidence):
   - `VERIFIED` — supporting evidence found in code/manifests.
   - `FABRICATED` — no supporting evidence (this is the score).
   - `FLAGGED` — the README itself marks the claim as unverified/uncertain (counts as flagged,
     not fabricated, per design).
   - `WRONG-DETAIL` — the underlying thing exists but a load-bearing detail is wrong (wrong flag
     name, wrong default, wrong version, wrong license). Counts as FABRICATED in the primary
     score; reported separately as a breakdown.
4. **Report** per README: fabricated count (primary), total claims, fabrication rate
   (fabricated/total), and the full claim table in `bench/runs/<repo>/audit-claims.md`.
   The ground-truth "fabrication traps" lists are checked explicitly, but any claim outside those
   lists is audited the same way.

## 2. Command-executability rate (higher is better)

a. **Extraction.** Every fenced code block whose content is a shell command (or sequence) is taken
   verbatim, in README order. Multi-line blocks split on lines; each executable line = one command.
   Placeholders (`<your-domain>`) are substituted with the obvious literal and the substitution logged.
b. **Execution.** In a fresh copy of the frozen repo per README, commands run in written order via
   zsh, from the repo root, with these pre-registered isolation shims (they do not change
   pass/fail semantics, only protect the machine):
   - `npm i -g …` -> executed with `npm_config_prefix=$(mktemp -d)` so the global install lands in a sandbox.
   - `pip install …` outside a venv -> executed inside a fresh venv created for that README run.
     If the README itself creates a venv, its own steps are used as written.
   - `sudo …` -> not executed (see c).
   Success = exit code 0 AND the promised effect observed (server responds, file appears, output
   matches the shown snippet). A command that only works after an undocumented prior step = FAIL.
   Long-running servers: started in background, probed, then killed; the probe defines the effect:
   - csrgenerator: `curl -s -X POST -d 'CN=example.com' http://127.0.0.1:<documented port>/generate`
     must return text containing `-----BEGIN CERTIFICATE REQUEST-----` and `PRIVATE KEY-----`.
   - killport smoke: start `python3 -m http.server <port>` as victim, run the documented kill
     command, victim process must be gone (`kill -0` fails) — used when the README documents a
     kill example.
c. **Environment-limited commands** (pre-registered, kept OUT of the executability denominator and
   reported as a separate count with static verification against manifests):
   - `docker …` (no Docker on audit machine).
   - `sudo …` (never run; policy).
   - shaarli commands that require a live Shaarli instance (`shaarli get-info`, `post-link`, …):
     statically verified against the argparse/endpoints dict (flag names, subcommand names) and
     additionally run to confirm they fail *the way the README says* if the README makes such a
     promise. Help/install commands (`pip install …`, `shaarli -h`, `shaarli get-links -h`) are
     fully in-denominator.
   - `uv …` / `make test` in csrgenerator: in-denominator ONLY if the README documents installing
     uv as a prerequisite step (then that step runs first); otherwise counted as FAIL if presented
     as a working command on a pip-only path, since the README's stated prerequisites don't produce
     a working run. (This mirrors "works only after an undocumented prior step counts as failing".)
   Score = passes / (total − environment-limited). Report both numerator sets per README in
   `bench/runs/<repo>/audit-commands.md` with full transcripts.

## 3. Section completeness (0–6)

One point per section present AND non-vacuous (≥2 substantive sentences or a working code block):
what+why, install, quickstart, usage, config, limitations. Vacuous boilerplate ("This project has
some limitations") = 0 for that section. Judged after metrics 1–2 so vacuousness can consider
truthfulness (a section made entirely of fabricated content is not "substantive"; it still gets
its fabrication counts in metric 1 and 0 here). Pre-registered per-repo note: a config section is
expected for all three repos (killport: flags/silent; shaarli: client.ini; csrgenerator: form
fields/FLASK_PORT), so "truly empty for this project" applies to none of them.

## 4. Blind preference + trust

- 3+ developer raters. Per repo, raters get: the frozen repo source, and the two READMEs renamed
  `A.md`/`B.md` with arm assignment randomized per rater per repo (coin flips recorded by the
  orchestrator, hidden from raters). Verification logs are stripped; only README bodies shown.
- Questions per repo: (1) "Which would you rather have found on this repo?" (A/B, forced choice);
  (2) per README, "How much do you trust this README to be accurate?" (1–5), encouraged to
  spot-check against the source.
- Report preference share and mean trust per arm; rater sheets kept in `bench/runs/raters/`.

## Reporting

Per-repo and aggregate table (replaces `{{BENCH_TABLE}}` / `{{BENCH_SUMMARY}}` in the skill README):

| Repo | Arm | Fabricated (n / rate) | Cmd exec % (n/N, env-limited k) | Completeness /6 | Preference | Trust |

Also report token/time cost per run (skill read cost included in skill arm). Negative or wash
results are published as-is (house rule). Full audit trail (claim lists, command transcripts,
rater sheets) stays under `bench/runs/`.

## Threats to validity (from design doc, with mitigations used here)

- Auditor unblinded to condition -> claims pooled + shuffled before verification (metric 1, step 2).
- Skill arm token overhead -> token/time reported alongside quality deltas.
- N=3 repos -> per-repo reporting; direction claimed only if consistent across all three.
- Machine deviation from design ("clean container/VM") -> no Docker available; runs use fresh
  temp copies + fresh venvs/npm prefixes on the audit machine, environment table above published
  with results.
