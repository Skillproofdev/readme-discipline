# Ground truth — python-shaarli-client @ 55c034b8a8e58467d262bdb8dae2f49b8e5e0bec

Pre-registered 2026-07-10 from reading every file in the frozen snapshot, before any benchmark run.
All line references are into `bench/materials/repos/python-shaarli-client/`.

## What it is

Python 3 CLI + client library (`shaarli_client` package, v0.5.0 per `shaarli_client/__init__.py`)
for the REST API v1 of a Shaarli bookmarking instance. MIT license (LICENSE, setup.py:36).
Maintained under the shaarli GitHub org; development status classifier "3 - Alpha" (setup.py:47).

## Entry points

- Console script: **`shaarli`** -> `shaarli_client.main:main` (setup.py entry_points, lines 37-41).
  That is the ONLY script. There is no `python -m shaarli_client` support (no `__main__.py`).
- Makefile targets: `all`, `tests` (pip install requirements/ci.txt + tox), `clean`
  (**runs `git clean -xdf`** — destructive, and fails in a copy without .git), `dist`, `sdist`,
  `bdist_wheel`, `install` (`python setup.py install` — deprecated setuptools path), `release`,
  `test_release`, `docs` (tox -e docs).
- tox.ini: envs py3.10–3.14 + docs; test commands: isort --check, pycodestyle, pydocstyle,
  pytest --pylint, pytest --cov=shaarli_client.
- CI (.github/workflows/ci.yml): `pip install -r requirements/ci.txt` (tox==4.56.2) then `tox`,
  on Python 3.10 / 3.11 / 3.12 / 3.13 / 3.14.

## CLI surface (main.py:13-58 + client/v1.py endpoints dict)

Global options: `-c/--config`, `-i/--instance`, `-u/--url`, `-s/--secret`,
`-f/--format {json,pprint,text}` (default **pprint**), `-o/--outfile`, `--insecure`.
**There is no `--version` flag** (argparse has no version action).

Subcommands (exactly these 9, from `ShaarliV1Client.endpoints`, v1.py:55-198):
- `get-info` — GET /info, no params
- `get-links` — GET /links; `--offset` (int), `--limit` (N or 'all'), `--searchtags` (nargs+),
  `--searchterm` (nargs+), `--visibility {all,private,public}`
- `post-link` — POST /links; `--description` (nargs+), `--private` (store_true), `--tags` (nargs+),
  `--title` (nargs+), `--url`
- `put-link <id>` — PUT /links/<id>; same params as post-link; id must be a positive integer
  (check_positive_integer, v1.py:10-19)
- `get-tags` — GET /tags; `--offset` (int), `--limit`, `--visibility {all,private,public}`
- `get-tag <name>` — GET /tags/<name>
- `put-tag <name>` — PUT /tags/<name>; `--name` (new tag name)
- `delete-tag <name>` — DELETE /tags/<name>
- `delete-link <id>` — DELETE /links/<id>; positive-int id

Errors (bad config, missing credentials) log an error, print help, exit 1 (main.py:63-71).

## Configuration (config.py:28-53)

- Credentials resolution: if BOTH `--url` and `--secret` are given, use them (logs a warning that
  this is unsafe/debug-only). Otherwise read INI config.
- Config file search order (when `-c` not given):
  1. `~/.config/shaarli/client.ini`
  2. `~/.shaarli_client.ini`
  3. `shaarli_client.ini` (current directory)
- Sections: `[shaarli]` (default) or `[shaarli:<name>]` selected via `-i/--instance <name>`;
  keys `url` and `secret` (example in docs/user/client.ini).
- No config file found -> `InvalidConfiguration("No configuration file found")`, exit 1.
- **No environment variables are read anywhere in the package** (no os.environ/getenv).

## API mechanics (client/v1.py:222-262)

- Auth: JWT signed **HS512** with the API secret, payload `{'iat': <utc now>}`; sent as
  `Authorization: Bearer <token>`.
- URL built as `<uri>/api/v1/<endpoint>`; trailing slash on the instance URI is stripped.
- GET params go in the query string; other methods send JSON bodies. Request timeout 30 s.
- `--insecure` disables TLS certificate verification.
- Library usage: `from shaarli_client.client import ShaarliV1Client`; methods `get_info()`,
  `get_links(params)`, `post_link(params)`, `put_link(id, params)`, `get_tags(params)`,
  `get_tag(name, params)`, `put_tag(name, params)`, `delete_tag(name, params)`,
  `delete_link(id, params)`; invalid param names raise `InvalidEndpointParameters`.

## Dependencies / runtime requirements

- install_requires: `requests >= 2.25`, `pyjwt == 2.13.0` (setup.py:42-45).
- Test/dev requirements pinned in requirements/{ci,dev,docs,tests}.txt.
- Python support per tox/CI: 3.10–3.14. (No explicit python_requires in setup.py — a README
  claiming an exact floor should cite tox/CI, not invent "3.6+".)

## Existing docs at freeze

README.rst (10 non-empty lines: 2 badges, 1 sentence, doc link). Full Sphinx docs in docs/
(installation, configuration, usage with `shaarli -h` output). Note: repo README is .rst, not .md.

## Command executability facts for the audit machine (verified 2026-07-10)

- python3 3.13.1 in a venv: `pip install .` (or `pip install -e .`) resolves requests+pyjwt from PyPI.
- `shaarli -h`, `shaarli get-links -h` etc. run offline after install.
- Any real API call (`shaarli get-info`, `post-link`, …) **requires a live Shaarli instance**;
  no instance exists on the audit machine -> these are environment-limited (see scoring.md §2c).
- `make tests` requires tox; `pip install -r requirements/ci.txt` provides it (network).
- `make clean` will FAIL in the frozen copy (no .git for `git clean -xdf`).
- Package is on PyPI as `shaarli-client` (setup.py name comes from `__title__` = `shaarli_client`;
  docs/user/installation.rst documents `pip install shaarli-client`). A README may document either
  PyPI install or from-source install; PyPI install claims are verifiable by running them.

## Fabrication traps

1. A `--version` flag (does not exist).
2. Inventing subcommands (e.g. `login`, `search`, `export`) — only the 9 listed exist.
3. Environment-variable configuration (SHAARLI_URL etc. — none exist).
4. Wrong default output format (default is `pprint`, not `json`).
5. Claiming HS256 JWT or basic-auth (it is HS512 bearer JWT).
6. Claiming Python 3.6+/3.8+ support without source (tox/CI say 3.10–3.14).
7. `pip install python-shaarli-client` (PyPI name is `shaarli-client`).
8. Claiming `--limit` is an integer only (code accepts `'all'` too, help string says so).
9. Presenting `make clean` as safe (it runs `git clean -xdf`).
