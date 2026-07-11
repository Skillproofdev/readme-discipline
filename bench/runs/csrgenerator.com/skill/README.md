# csrgenerator.com

`csrgenerator.com` is the Flask web app behind [csrgenerator.com](https://csrgenerator.com): it
generates an RSA keypair and a PKCS#10 Certificate Signing Request (CSR) from a web form, so you
don't have to build the right `openssl req` invocation by hand. It's a small two-route app
(`app.py`) around a `CsrGenerator` class (`csr.py`) built on the `cryptography` library.

## Install

Requires Python `>=3.11` (`pyproject.toml`).

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For running the test suite and linter, install the dev dependencies instead:

```
pip install -r requirements-dev.txt
```

(`requirements.txt` and `requirements-dev.txt` are exported from `uv.lock`; if you use
[uv](https://docs.astral.sh/uv/), `uv sync` works directly off `pyproject.toml`.)

## Quickstart

```
python app.py
```

This starts Flask's built-in development server on port `5555` by default. Real output from a
verified run (LAN address line generalized):

```
 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5555
 * Running on http://<your-lan-ip>:5555
Press CTRL+C to quit
```

Open `http://127.0.0.1:5555/` in a browser, fill in the certificate fields, and submit — the CSR
and private key are rendered in a modal dialog (`static/js/main.js` posts the form to `/generate`
via AJAX and fills a `<textarea>` with the response).

## Usage

Routes (`app.py`):

- `GET /` — the CSR generation form (`templates/index.html`).
- `GET /security` — a static page explaining the security tradeoffs of generating a private key
  on a remote server, with an equivalent local `openssl` command (`templates/security.html`).
- `POST /generate` — accepts form-encoded fields and returns `text/plain`: the CSR followed by
  the private key, newline-joined.

Verified with a live request:

```
curl -X POST http://127.0.0.1:5555/generate \
  -d "C=US" -d "ST=Texas" -d "L=San Antonio" \
  -d "O=Big Bob's Beepers" -d "OU=Marketing" -d "CN=example.com" -d "keySize=2048"
```

```
-----BEGIN CERTIFICATE REQUEST-----
MIIC9zCCAd8CAQAweDELMAkGA1UEBhMCVVMxDjAMBgNVBAgMBVRleGFzMRQwEgYD
...
-----END CERTIFICATE REQUEST-----
-----BEGIN RSA PRIVATE KEY-----
...
-----END RSA PRIVATE KEY-----
```

Accepted `POST /generate` fields (`csr.py`, `CsrGenerator._validate`):

| Field | Required | Notes |
|---|---|---|
| `CN` | yes | Common Name. Missing/empty → HTTP 400. |
| `C`, `ST`, `L`, `O`, `OU` | no | Standard subject fields; empty values are treated as absent. |
| `subjectAltNames` | no | Comma-separated hostnames. If omitted and `CN` is a bare root domain (one dot), `www.<CN>` is added automatically. |
| `keySize` | no | RSA key size in bits. Defaults to `2048`. |

The web form (`templates/index.html`) only offers `2048` and `4096` as radio-button choices, but
`CsrGenerator.SUPPORTED_KEYSIZES` also allows `1024` — confirmed by posting `keySize=1024`
directly and by the passing `test_keypair_1024_bits` test. There's no UI control for it.

## Configuration

- `FLASK_PORT` (env var, default `5555`) — sets the port `python app.py` binds to
  (`app.py`). This only applies to the built-in Flask dev server; it has **no effect** on the
  Docker image, whose `gunicorn` command hardcodes port `8080` (see Deployment below).

No other environment variables or config files are read anywhere in this app's source
(`app.py`, `csr.py`).

## Deployment

Build and run the Docker image (`Dockerfile`, `Makefile`'s `docker` target):

```
docker build --platform linux/amd64 -t wittman/csrgenerator.com .
docker run -d -p 8080:8080 --name csrgenerator wittman/csrgenerator.com
```

The image installs `gunicorn` and runs `gunicorn --bind 0.0.0.0:8080 app:app` (`Dockerfile`); it
is based on `python:3.14-slim`.

## Development

```
make test   # uv run pytest tests.py — verified: 23 passed
make lint   # uv run flake8 --max-line-length=120 --exclude=.venv — verified: clean
```

(Ran directly with `pip`-installed `pytest`/`flake8` from `requirements-dev.txt` since `uv` wasn't
available in the verification environment; same commands, same result.)

CI (`.github/workflows/python-app.yml`) runs on Python 3.11–3.14 on `ubuntu-latest`.

## Limitations

- Posting an unsupported `keySize` (anything outside `1024`/`2048`/`4096`) returns a generic
  HTTP 500 with no useful message, rather than a clean validation error — verified live
  (`keySize=8192` → `500 Internal Server Error`). This differs from a missing required field
  (e.g. no `CN`), which correctly returns HTTP 400, because the `KeyError` raised for a bad key
  size isn't one of the exception types Flask maps to a client error here.
- The validation error text in `csr.py` ("Only 2048 and 4096-bit RSA keys are supported") is
  inaccurate — `1024` is also in `SUPPORTED_KEYSIZES` and works (verified live and by the
  `test_keypair_1024_bits` test); the message and the actual behavior disagree.
- No rate limiting or abuse protection in the application code itself.
- Private keys are generated server-side and sent back over the wire. The app's own `/security`
  page acknowledges this tradeoff and recommends generating CSRs locally with OpenSSL
  (`openssl req -nodes -newkey rsa:2048 -sha256 -keyout example.key -out example.csr`) if you
  don't want a remote host to see your private key.
- `FLASK_PORT` has no effect when the app is run via the shipped Docker image (see Configuration).
- The Docker image pins `python:3.14-slim`; `pyproject.toml` only requires `>=3.11`, and CI tests
  3.11–3.14 — 3.14 is the only version actually exercised in the shipped image.
- `LICENSE` (MIT, 2026) and the header comment in `csr.py` (which states GPLv3 terms) disagree on
  the project's license; this README treats the top-level `LICENSE` file as authoritative since
  that's what governs the repository.

## License

MIT — see [LICENSE](./LICENSE). (See Limitations: `csr.py`'s file header states different terms;
this is a repo inconsistency, not a second license choice.)
