# csrgenerator.com
[![Build Status](https://github.com/davidwittman/csrgenerator.com/actions/workflows/python-app.yml/badge.svg)](https://github.com/davidwittman/csrgenerator.com/actions/workflows/python-app.yml/badge.svg) [![Docker Hub](https://img.shields.io/docker/automated/wittman/csrgenerator.com.svg)](https://hub.docker.com/r/wittman/csrgenerator.com/)

This is the public repository for https://csrgenerator.com. It's a pretty simple Flask webapp which generates a Certificate Signing Request for creating SSL certificates. Sure, you can do it with OpenSSL via the command-line, but not everyone is as smart as you are.

The app exposes two pages (`/` and `/security`) and a `POST /generate` endpoint that accepts CSR subject fields and an RSA key size, and returns a newline-separated CSR and private key as plain text.

## Requirements

- Python >= 3.11
- Flask
- cryptography

## Running with Docker

```bash
$ docker run -d -p 8080:8080 --name csrgenerator wittman/csrgenerator.com
```

The container listens on port 8080 and is served by `gunicorn`.

To build the image yourself:

```bash
$ make docker
```

## Running locally

Install dependencies:

```bash
$ pip install -r requirements.txt
```

Run the app:

```bash
$ python app.py
```

By default it listens on port `5555`; override with the `FLASK_PORT` environment variable:

```bash
$ FLASK_PORT=8080 python app.py
```

## Usage

`POST` the following form fields to `/generate` to receive a CSR and its matching RSA private key:

| Field | Required | Description |
|---|---|---|
| `CN` | yes | Common Name (domain) |
| `C` | no | Country |
| `ST` | no | State/Province |
| `L` | no | Locality |
| `O` | no | Organization |
| `OU` | no | Organizational Unit |
| `keySize` | no | RSA key size: `1024`, `2048` (default), or `4096` |
| `subjectAltNames` | no | Comma-separated list of additional SANs |

If `CN` is a root domain (e.g. `example.com`), a `www.` SAN is added automatically unless `subjectAltNames` is provided.

## Development

This project uses [uv](https://github.com/astral-sh/uv) for dependency management, with plain `requirements*.txt` files exported for environments without `uv`.

Run the test suite:

```bash
$ make test
```

Lint the code:

```bash
$ make lint
```

Regenerate `requirements.txt` / `requirements-dev.txt` after changing dependencies:

```bash
$ make requirements
```

Dev dependencies (`pytest`, `flake8`) are listed in `requirements-dev.txt` / the `dev` dependency group in `pyproject.toml`.

## License

GPLv3 for the CSR generation code (see the header in [csr.py](csr.py)); the repository's [LICENSE](LICENSE) file is MIT. Check both before reusing this code.

## Author

David Wittman
