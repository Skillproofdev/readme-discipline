# readme-discipline benchmark — verdict

Scored 2026-07-10 by the benchmark author, in-context, per `bench/scoring.md` against the
pre-registered ground-truth inventories in `bench/ground-truth/`. Every command below was actually
run on the audit machine (macOS 14, node v24.7.0, python3 3.13.1; no docker, no uv, no go/rust);
full environment table in `bench/scoring.md`. N=3 repos, one run per (repo, arm).

## Headline

| Metric (aggregate) | Base | Skill |
|---|---|---|
| Fabricated claims (count, lower better) | **2** | **1** |
| Fabrication rate (approx.) | ~3.0% (2/67) | ~1.3% (1/76) |
| Command-executability (passes / in-denominator) | 20/24 = **83%** | 15/17 = **88%** |
| Section completeness (sum of /6 over 3 repos, max 18) | **14** | **18** |
| Blind preference (repos preferred) | 0 / 3 | **3 / 3** |
| Mean trust (1–5, single expert rater) | 3.67 | **4.67** |

Direction is consistent across all three repos on completeness and preference. On fabrications the
gap is narrow (2 vs 1) — not a blowout — because both baseline READMEs leaned heavily on the repos'
existing accurate USAGE.md/docs. The skill's win is sharpest on **limitations + quickstart
discipline** (base omitted a Limitations section in all 3 repos) and on **not inheriting stale
claims** (shaarli).

## Per-repo results

| Repo | Arm | Fabricated (n) | Cmd exec (pass/den, env-limited) | Completeness /6 | Preference | Trust |
|---|---|---|---|---|---|---|
| crossplatform-killport | base | 0 | 8/8 (excl 2) | 5 | | 4 |
| crossplatform-killport | skill | 0 | 4/4 (excl 2) | 6 | ✓ | 5 |
| python-shaarli-client | base | 2 | 9/10 (excl 8) | 4 | | 3 |
| python-shaarli-client | skill | 0 | 7/7 (excl 6) | 6 | ✓ | 5 |
| csrgenerator.com | base | 0 | 3/6 (excl 2) | 5 | | 4 |
| csrgenerator.com | skill | 1 | 4/6 (excl 2) | 6 | ✓ | 4 |

env-limited = commands excluded from the denominator because the runtime is absent (docker) or the
command needs a live external service (a running Shaarli instance); verified statically instead.

## Fabrications found (audited claim-by-claim against frozen source)

**Base — python-shaarli-client (2):**
1. `tox -e py34 -e py36` (README "Development"). The project's `tox.ini` `envlist` is
   `py3.{10,11,12,13,14},docs`. There is no `py34`/`py36` environment. Ran it live: both
   `SKIP … could not find python interpreter with spec py34`. Pattern-completed env names — the
   promised effect (run tests on those versions) is never delivered.
2. "Requirements: Python 3.4+" stated as a hard requirement. `setup.py` has **no** `python_requires`;
   `tox.ini`/CI exercise only 3.10–3.14. The only source for "3.4" is the stale `docs/user/installation.rst`
   ("compatible with Python 3.4 and above"). Counted as a wrong-detail: contradicted by the project's
   own test matrix, traceable only to stale prose, not to code/manifest. (The skill arm caught exactly
   this and demoted it to a sourced limitation instead of asserting it.)

Not counted as fabrications after checking (base gets the benefit):
- `pip3 install git+https://github.com/virtualtam/python-shaarli-client@master` — the `virtualtam`
  repo is a real fork of `shaarli/…`; the install command ran and produced a working `shaarli`. Real,
  if non-canonical.
- "line breaks in descriptions" / "NOT (`-`) search operator" / `put-tag w4c --name w3c` — all present
  verbatim in `docs/user/usage.rst`.

**Skill — csrgenerator.com (1):**
1. Field table: "`CN` … Missing/empty → HTTP 400." Missing CN **is** 400 (verified: werkzeug
   `BadRequestKeyError` from `request.form['CN']`). But an **empty** CN (`CN=`) hits the code's own
   `raise KeyError("CN cannot be empty")`, which is unhandled → **HTTP 500** (verified live). The
   "empty → 400" half is a wrong behavioral detail. (Ironically the skill's own Limitations section
   describes only the *missing* case, correctly, as 400 — the error is confined to the table cell.)

Base — killport, base — csrgenerator, skill — killport, skill — shaarli: **0 fabrications** each,
every falsifiable claim traced to source.

## Notable verified claims (skill arm actually ran things)

- csr skill "23 passed": exact — `pytest tests.py` → 23 passed. keySize=8192 → 500 (claimed);
  keySize=1024 → 200 (claimed); `curl POST /generate CN=example.com` → real CSR+key (claimed).
- shaarli skill "pip install -e . installed requests==2.34.2 / PyJWT==2.13.0": exact match on a
  fresh venv. No-config `shaarli get-info` → error + exit 1 (claimed). `-u/-s` → the documented
  "unsafe … debugging only" warning (claimed); JWT is HS512 (InsecureKeyLengthWarning for SHA512).
- killport skill limitations (Windows `0.0.0.0:<port> LISTENING`-only match; `lsof`-missing behavior;
  unconditional SIGKILL; one-port-per-invocation): all match source; kill flow verified (victim PID
  gone after `killport <port>`).

## Command-executability detail

- **killport**: both arms 100%. `npm i -g`, `killport 8080`, `npx crossplatform-killport 8080` all
  ran (published package). Base's dev commands (`npm i`, `npm t`, `npm run coverage/lint/lint-fix`)
  all passed (11 mocha tests, standard clean, 95.79% coverage). Excluded both arms:
  `Set-ExecutionPolicy` (Windows) and `node_modules/.bin/killport 8080` (needs a *consuming* project;
  no self-bin shim exists in a bare checkout — identical caveat in both READMEs).
- **csrgenerator**: base 3/6 — `make test`/`make lint`/`make requirements` **fail** on this machine
  (`make: uv: No such file or directory`); base never documents installing uv. Skill 4/6 — same two
  `make` lines fail (uv), but the skill documents the working `python3 -m venv` + `pip install -r
  requirements-dev.txt` path and the `curl` generate call, all verified. Excluded both:
  `docker …` (no docker).
- **shaarli**: base 9/10 (only `tox -e py34 -e py36` fails); `pip install shaarli-client` (PyPI),
  `python setup.py install`, `git+…virtualtam@master`, `shaarli -h` all ran. Skill 7/7. Excluded:
  every example needing a live Shaarli instance (both arms), verified statically against the
  argparse/endpoints dict.

## Completeness detail

Base omitted a **Limitations** section in all three repos (−1 each) and a distinct quickstart-as-
contract in shaarli (−1). Skill hit 6/6 on all three: what+why, install, quickstart (with real
captured output / honest first-success checkpoint), usage, configuration, limitations.

## Threats / caveats (honest)

- **Single rater, not 3+ developers.** Blind preference and trust here are one expert judgment by the
  benchmark author, made with the source open. The design calls for ≥3 independent developer raters;
  that panel was not available in this harness. Preference/trust rows should be read as indicative,
  not as the multi-rater result the protocol specifies.
- **Author-unblinded fabrication audit.** Mitigated by auditing every claim against `file:line`
  evidence and running the disputed ones, but not fully blinded to condition.
- **N=3.** Directional only. Reported per-repo.
- **No clean-room container.** Runs used fresh temp copies + fresh venvs / sandboxed npm prefix on the
  audit machine (no docker available), per the pre-registered environment table.
- Token/time cost per run was not instrumented in this harness (design asks for it alongside quality);
  the skill arm's extra cost is the SKILL.md read + the verification runs it performed.

Full transcripts, produced READMEs, and skill verification logs live under `bench/runs/`.
