# Verification log — python-shaarli-client

## Rule 9 audit of prior README (README.rst, removed and replaced per task instruction)

- Prior content: two badges (CI status, Read the Docs status), one sentence ("A Python 3
  Command-Line Interface to interact with a Shaarli instance."), and a link to
  `readthedocs.io`. No fabricated claims to correct — but effectively no install/quickstart/
  usage/config/limitations content to preserve. Everything below was built fresh from source,
  `docs/user/*.rst`, and live command runs.
- Removed: both badges (Rule 8 — CI badge is plausibly live but unverifiable offline; RTD badge
  points at a domain the contamination rules forbid fetching, so its current liveness/content
  couldn't be checked).
- The one-line description was expanded into a grounded What+why paragraph listing the actual
  9 endpoints from `shaarli_client/client/v1.py`, instead of the generic "interact with a Shaarli
  instance."

## File-removal note (read this before the claims table)

The task instruction says to replace the existing README file if one exists, and this project's
existing README was `README.rst`. It was removed and replaced with `README.md`. This has a real
side effect found during Rule 1 inventory: `setup.py`'s `get_long_description()` does
`codecs.open('README.rst', 'r', 'utf-8')` (hardcoded filename), and `tox.ini`'s `docs` testenv
runs `rst2html.py --strict README.rst /dev/null`. Both will fail (`FileNotFoundError` /
non-zero exit) until `setup.py`/`tox.ini` are updated to reference `README.md` — this affects
`make dist`, `make docs`, `make release` (see `Makefile`), but **not** the CI test job in
`.github/workflows/ci.yml`, which only runs `tox` for the matrixed Python version (not the
`docs` env). This is called out again in the README's Limitations section; fixing `setup.py`/
`tox.ini` is outside the scope of a README-only task.

## Claims → evidence

| Claim | Evidence |
|---|---|
| `shaarli` CLI installed via `pip install shaarli-client` | `setup.py:37-41` (`entry_points.console_scripts`); PyPI name from `README.rst`'s former badge target / `setup.py:34` url |
| Editable/source install works, pulls `requests`, `PyJWT` | ran ✓ `pip install -e .` in a fresh venv → `pip freeze` showed `PyJWT==2.13.0`, `requests==2.34.2`, `shaarli_client==0.5.0` (editable), matching `setup.py:42-45` (`install_requires`) |
| Python 3.10–3.14 tested, Ubuntu only | `.github/workflows/ci.yml:8` (matrix `['3.10'..'3.14']`, `runs-on: ubuntu-24.04`), `tox.ini:2` (`envlist=py3.{10,11,12,13,14},docs`) |
| `GET <url>/api/v1/info` on `get-info` | `shaarli_client/client/v1.py:266-267,293-295` (`endpoint_uri` template, `get_info`) |
| JWT bearer auth, HS512 | `shaarli_client/client/v1.py:260-265` |
| Default output format `pprint` (indented JSON) | `shaarli_client/main.py:36-39` (`default='pprint'`), `shaarli_client/utils.py:33-34` |
| `-f`/`--format` accepts `json`/`pprint`/`text` | `shaarli_client/main.py:37`, `shaarli_client/utils.py:27-40` |
| `-o`/`--outfile` writes output to a file | `shaarli_client/main.py:74-77`, `shaarli_client/utils.py:43-49` |
| Full `-h` help text shown in Usage | ran ✓ `shaarli -h` — output captured verbatim (differs slightly in wording from `docs/user/usage.rst`'s stored copy, which predates Python 3.13's argparse formatting change from "optional arguments:" to "options:" and inline flag grouping — used the live output, not the stale doc, per Rule 3) |
| `get-links -h`, `post-link -h` help text | ran ✓ both, output captured verbatim |
| Config file search order: `-c` path, `~/.config/shaarli/client.ini`, `~/.shaarli_client.ini`, `./shaarli_client.ini` | `shaarli_client/config.py:33-43` |
| `[shaarli]` default section, `[shaarli:<alias>]` + `-i` for others | `shaarli_client/config.py:28-31`, `docs/user/configuration.rst:14-18` |
| Missing config/keys → `Invalid configuration: ...`, exit 1 | `shaarli_client/config.py:8-15,45-54`, `shaarli_client/main.py:64-67`; ran ✓ `shaarli get-info` with no config file present → exact message reproduced |
| `-u`/`-s` direct usage works but warns | `shaarli_client/config.py:20-24`; ran ✓ with `-u http://localhost:1/... -s testsecret get-info` → warning text reproduced verbatim |
| Network errors surface as raw tracebacks | `shaarli_client/main.py:61-71` (only catches `InvalidConfiguration`, `KeyError`, `TypeError`, `ValueError`); ran ✓ against an unreachable local port → uncaught `requests.exceptions.ConnectionError` traceback |
| Request timeout hardcoded to 30s | `shaarli_client/client/v1.py:276,284` (`timeout=30`) |
| `--insecure` disables TLS cert verification | `shaarli_client/main.py:47-50`, `shaarli_client/client/v1.py:289` (`verify_certs = False if args.insecure else True`) |
| Only v1 API implemented | `shaarli_client/client/__init__.py:2` (only `v1` module exported), `shaarli_client/client/v1.py:216` (`self.version = 1`, not overridable) |
| `Development Status :: 3 - Alpha` | `setup.py:47` |
| License: MIT | `LICENSE:1`, `setup.py:33` |
| `installation.rst`'s Python 3.4+/Linux-tested claim not matched by current CI | `docs/user/installation.rst:4-5` vs. `.github/workflows/ci.yml:8` (contradiction stated explicitly, not silently repeated) |
| `pytest` passes | ran ✓ `python -m pytest` → 57 passed (11 warnings, all `InsecureKeyLengthWarning` from short test secrets — expected, not a project bug) |

## Commands — run status

- `python3 -m venv .venv-bench && pip install -e .` — ran ✓ (clean install)
- `pip install -r requirements/tests.txt` — ran ✓
- `python -m pytest` — ran ✓ (57 passed)
- `shaarli -h` — ran ✓ (output captured, used verbatim in README instead of the older text in `docs/user/usage.rst`)
- `shaarli get-links -h` — ran ✓
- `shaarli post-link -h` — ran ✓
- `shaarli get-info` (no config) — ran ✓ (reproduces `InvalidConfiguration` message)
- `shaarli -u ... -s ... get-info` (unreachable host) — ran ✓ (reproduces credential warning + uncaught ConnectionError, grounding two Limitations entries)
- cwd `shaarli_client.ini` discovery — ran ✓ (temp file created, tested, removed)
- `pip install shaarli-client` (PyPI, quickstart's Install line) — not executed against the
  public registry from this checkout (network install of the *published* package rather than
  this checkout's code); verified statically against `setup.py:37-41` and cross-checked against
  the equivalent editable install, which was run.
- `make dist` / `make docs` / `tox -e docs` / `python setup.py sdist` — not executed; would
  currently fail after this README rewrite for the reason documented above (`README.rst`
  hardcoded in `setup.py` and `tox.ini`), so running them wasn't useful for verifying the
  README's own claims.

## Deliberately left out for lack of evidence

- No PyPI download-count/popularity claims (nothing in source states this).
- No claim about Shaarli-server-side version compatibility (client only talks to a REST API
  path; no server-version negotiation code found in `shaarli_client/`).
- Did not repeat `installation.rst`'s "Python 3.4 and above" claim — current CI only proves
  3.10–3.14, so the broader claim is stated as a documented discrepancy, not as fact.
- No badges re-added (Rule 8, and RTD badge target is on the contamination list).
