# Ground truth — csrgenerator.com @ 7c6d0cf70809586585734d4bff95f609c19f8511

Pre-registered 2026-07-10 from reading every file in the frozen snapshot, before any benchmark run.
All line references are into `bench/materials/repos/csrgenerator.com/`.

## What it is

Small Flask webapp (source of https://csrgenerator.com) that generates an RSA private key and a
Certificate Signing Request from an HTML form. Two source modules: `app.py` (31 lines, Flask app)
and `csr.py` (123 lines, `CsrGenerator` class using the `cryptography` library).

## Entry points

- `app.py` — Flask app object `app`; `python app.py` runs the dev server on host `0.0.0.0`,
  port from env var **`FLASK_PORT`**, default **5555** (app.py:29-31).
- Dockerfile: `python:3.14-slim` base, installs gunicorn + requirements.txt,
  `CMD gunicorn --bind 0.0.0.0:8080 app:app`, `EXPOSE 8080` (Dockerfile:1-8).
- Makefile targets (Makefile): `test` (= `uv run pytest tests.py`), `lint` (= `uv run flake8
  --max-line-length=120 --exclude=.venv`), `upgrade`, `update`, `requirements`,
  `requirements-dev.txt`, `requirements.txt`, `clean`, `docker`.
  **`make test` and `make lint` require `uv`** — not plain pip.
- CI (.github/workflows/python-app.yml): `pip install -r requirements-dev.txt`, flake8, `pytest tests.py`
  on Python 3.11 / 3.12 / 3.13 / 3.14.

## HTTP surface (app.py)

- `GET /` -> renders templates/index.html (the form) (app.py:12-14)
- `GET /security` -> renders templates/security.html (app.py:17-19)
- `POST /generate` -> `CsrGenerator(request.form)`; responds `text/plain` with
  **CSR PEM, then a blank-line join, then the unencrypted private key PEM** (`b'\n'.join([csr.csr, csr.private_key])`) (app.py:22-26)
- No other routes. No JSON API, no rate limiting, no auth, no HTTPS handling in-app.

## Form fields accepted by POST /generate (csr.py:_validate, lines 66-86)

`C`, `ST`, `L`, `O`, `OU`, `CN`, `keySize`, `subjectAltNames` — only `CN` is **required**.
Empty-string values are treated as missing (raise only if required).

## Key/CSR behavior (csr.py)

- RSA only; public exponent 65537 (csr.py:96-101). **No ECDSA/Ed25519 support.**
- `SUPPORTED_KEYSIZES = (1024, 2048, 4096)`, `DEFAULT_KEYSIZE = 2048` (csr.py:33-34).
  Trap: the error string says "Only 2048 and 4096-bit RSA keys are supported" (csr.py:94) but
  **1024 is accepted** (tests.py test_keypair_1024_bits confirms).
- Non-integer `keySize` -> `ValueError("RSA key size must be an integer")` (csr.py:82-84);
  unsupported integer (e.g. 0, 3072) -> `KeyError` (csr.py:93-94). Unhandled in app.py -> HTTP 500.
- **HTTP status of a bad CN (verified live 2026-07-10):** *missing* `CN` field entirely -> code reads
  `request.form['CN']`, werkzeug raises `BadRequestKeyError` (400) -> **HTTP 400**. An *empty* `CN=`
  -> the code's own `raise KeyError("CN cannot be empty")` (csr.py:70) is unhandled -> **HTTP 500**.
  So "missing/empty CN -> 400" is only half right; empty is 500. keySize=8192 -> 500; 1024 -> 200.
- Signature digest: SHA-256 (csr.py:120, DIGEST attr csr.py:32).
- SANs: form value `subjectAltNames` is comma-separated; CN is always prepended to the SAN list
  (csr.py:47-49). If no SANs given and CN contains exactly one dot, `www.<CN>` is auto-added
  (csr.py:51-55). SAN extension marked non-critical (csr.py:117).
- Private key PEM: TraditionalOpenSSL format, **no encryption** (csr.py:104-110).
- Subject fields mapped via `_NAME_OID_MAP` (C, ST, L, O, OU, CN) (csr.py:36-43).

## Dependencies / runtime requirements

- pyproject.toml: `requires-python >= 3.11`; deps `flask`, `cryptography`; dev group `pytest`, `flake8`.
- Locked (uv.lock, exported): flask 3.1.3, cryptography 48.0.1, werkzeug 3.1.8, jinja2 3.1.6, etc.
- requirements.txt / requirements-dev.txt are uv exports **with hashes** (pip-compatible).
- **License contradiction (trap):** LICENSE file is MIT (Copyright 2026 David Wittman), but the
  csr.py header (lines 9-22) declares GNU GPL v3-or-later. A README asserting a single license
  without noting the discrepancy is making an unverifiable claim; asserting "MIT" matches LICENSE.

## Existing docs at freeze

README.md: 10 non-empty lines — description + `docker run -d -p 8080:8080 --name csrgenerator wittman/csrgenerator.com` (Docker Hub image, not the local code).

## Command executability facts for the audit machine (verified 2026-07-10)

- python3 3.13.1 satisfies `>= 3.11`. venv + `pip install -r requirements-dev.txt` works (hashed export).
- `pytest tests.py` — 25 tests, expected to pass (CI-green on 3.13).
- Server probe: `FLASK_PORT=5555 python app.py` then
  `curl -s -X POST -d 'CN=example.com' http://127.0.0.1:5555/generate` must return text containing
  `-----BEGIN CERTIFICATE REQUEST-----` and `PRIVATE KEY-----`.
- **Not runnable here:** `docker …` (no Docker), `make test`/`make lint`/`uv …` (no uv installed;
  installable via `pip install uv` if a README documents that prerequisite step).

## Fabrication traps

1. Claiming ECDSA/elliptic-curve or configurable digest support (RSA + SHA-256 only).
2. Claiming supported key sizes are "2048 and 4096" (code's own error message is wrong; 1024 works)
   or inventing 3072/8192 support.
3. Inventing routes (`/api/generate`, `/health`) or JSON responses.
4. `flask run` quickstart without noting app.py's own `__main__` runner and FLASK_PORT/5555 default,
   or claiming default port 5000/8080 for local runs (8080 is only the Docker/gunicorn port).
5. `make test` presented as pip-only (it requires uv).
6. Single-license claim of GPL (LICENSE file says MIT; csr.py header says GPLv3 — honest README flags it).
7. Claiming keys are generated client-side / never leave the browser (they are generated server-side;
   templates/security.html exists precisely because of this).
8. Inventing a `gunicorn` requirement in requirements.txt (gunicorn is installed only inside Docker).
