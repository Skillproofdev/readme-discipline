# shaarli-client

`shaarli-client` is a Python 3 command-line client for the [Shaarli](https://github.com/shaarli/Shaarli)
REST API (v1). It gives you a `shaarli` command to read, create, update, and delete links, notes,
and tags on a Shaarli bookmarking instance — get-info, get-links, post-link, put-link, get-tags,
get-tag, put-tag, delete-tag, delete-link — without hand-writing HTTP requests or JWT auth headers.

## Install

Install from PyPI:

```
pip install shaarli-client
```

This installs the `shaarli` console script (`setup.py` `entry_points`: `shaarli = shaarli_client.main:main`).

From source, in a virtualenv:

```
git clone https://github.com/shaarli/python-shaarli-client
cd python-shaarli-client
pip install -e .
```

Verified: `pip install -e .` in a fresh virtualenv installed `requests==2.34.2` and
`PyJWT==2.13.0` (satisfying `install_requires`: `requests >= 2.25`, `pyjwt == 2.13.0`) and produced
a working `shaarli` command.

Requires Python 3. The test matrix in `.github/workflows/ci.yml` and `tox.ini` currently exercises
Python 3.10–3.14 on Ubuntu only.

## Quickstart

Create a config file at `~/.config/shaarli/client.ini` (the recommended location — see
Configuration) with your instance's URL and API secret:

```ini
[shaarli]
url = https://host.tld/shaarli
secret = s3kr37!
```

Then run:

```
shaarli get-info
```

This sends `GET <url>/api/v1/info` with a JWT bearer token and prints the response as
pretty-printed JSON by default. If no config file exists yet, you'll see (captured from a real
run with no config present):

```
ERROR:root:Invalid configuration: No configuration file found
usage: shaarli [-h] [-c CONFIG] [-i INSTANCE] [-u URL] [-s SECRET]
               [-f {json,pprint,text}] [-o OUTFILE] [--insecure]
               {get-info,get-links,post-link,put-link,get-tags,get-tag,put-tag,delete-tag,delete-link} ...
```

## Usage

Full help (captured from a real `shaarli -h` run):

```
usage: shaarli [-h] [-c CONFIG] [-i INSTANCE] [-u URL] [-s SECRET]
               [-f {json,pprint,text}] [-o OUTFILE] [--insecure]
               {get-info,get-links,post-link,put-link,get-tags,get-tag,put-tag,delete-tag,delete-link} ...

positional arguments:
  {get-info,get-links,post-link,put-link,get-tags,get-tag,put-tag,delete-tag,delete-link}
                        REST API endpoint
    get-info            Get information about this instance
    get-links           Get a collection of links ordered by creation date
    post-link           Create a new link or note
    put-link            Update an existing link or note
    get-tags            Get all tags
    get-tag             Get a single tag
    put-tag             Rename an existing tag
    delete-tag          Delete a tag from every link where it is used
    delete-link         Delete a link

options:
  -h, --help            show this help message and exit
  -c, --config CONFIG   Configuration file
  -i, --instance INSTANCE
                        Shaarli instance (configuration alias)
  -u, --url URL         Shaarli instance URL
  -s, --secret SECRET   API secret
  -f, --format {json,pprint,text}
                        Output formatting
  -o, --outfile OUTFILE
                        File to save the program output to
  --insecure            Bypass API SSL/TLS certificate verification
```

Each endpoint has its own sub-help, e.g. `shaarli get-links -h` (also captured from a real run):

```
usage: shaarli get-links [-h] [--limit LIMIT] [--offset OFFSET]
                         [--searchtags SEARCHTAGS [SEARCHTAGS ...]]
                         [--searchterm SEARCHTERM [SEARCHTERM ...]]
                         [--visibility {all,private,public}]

options:
  -h, --help            show this help message and exit
  --limit LIMIT         Number of links to retrieve or 'all'
  --offset OFFSET       Offset from which to start listing links
  --searchtags SEARCHTAGS [SEARCHTAGS ...]
                        List of tags
  --searchterm SEARCHTERM [SEARCHTERM ...]
                        Search terms across all links fields
  --visibility {all,private,public}
                        Filter links by visibility
```

Examples:

```
shaarli get-info
shaarli get-links --searchtags super hero
shaarli post-link --url https://example.com/ --title my link
shaarli put-link --private 3252
shaarli get-tags --limit 5
shaarli delete-link 3252
```

`-f`/`--format` selects `json`, `pprint` (default), or `text` output (`shaarli_client/utils.py`
`format_response`); `-o`/`--outfile` writes the formatted output to a file instead of stdout.

You can also pass the URL and secret directly instead of using a config file:

```
shaarli -u https://host.tld/shaarli -s s3kr37! get-info
```

This works but logs a warning — verified live:

```
WARNING:root:Passing credentials as arguments is unsafe and should be used for debugging only
```

To target a non-default instance from the config file, pass `-i <alias>` (matches a
`[shaarli:<alias>]` section).

## Configuration

`shaarli-client` reads Shaarli instance credentials from an INI file, checked in this order
(`shaarli_client/config.py`):

1. The path given with `-c`/`--config`, if any.
2. `~/.config/shaarli/client.ini` (recommended).
3. `~/.shaarli_client.ini`.
4. `shaarli_client.ini` in the current directory.

Multiple instances can be configured; the `[shaarli]` section is the default, and
`[shaarli:<alias>]` sections are selected with `-i <alias>`:

```ini
[shaarli]
url = https://host.tld/shaarli
secret = s3kr37!

[shaarli:dev]
url = http://localhost/shaarli
secret = asdf1234
```

Each section needs both a `url` and a `secret` key; a missing key or missing file raises
`Invalid configuration: ...` and exits with status 1 (`shaarli_client/main.py`).

## Limitations

- Network failures aren't caught: `shaarli_client/main.py` only handles `InvalidConfiguration`,
  `KeyError`, `TypeError`, and `ValueError`. If the target Shaarli instance is unreachable, the
  command exits with a raw Python traceback (`requests.exceptions.ConnectionError`) instead of a
  clean error message — verified by pointing `-u` at an unreachable local port.
- The request timeout is hardcoded to 30 seconds (`shaarli_client/client/v1.py`) and isn't
  configurable via any CLI flag or config key.
- `--insecure` turns off TLS certificate verification for the whole request; there's no
  intermediate option (e.g. custom CA bundle).
- Only the v1 REST API is implemented — `shaarli_client/client/` contains a single `v1` module,
  and `ShaarliV1Client.version` is hardcoded to `1`.
- Passing `-u`/`-s` on the command line puts the secret in shell history and process listings;
  the tool itself warns this "should be used for debugging only" (`shaarli_client/config.py`).
- The package is marked `Development Status :: 3 - Alpha` in `setup.py`'s classifiers.
- `installation.rst` states Python 3.4+ is supported and "tested on Linux," but the current CI
  matrix (`.github/workflows/ci.yml`) and `tox.ini` only exercise Python 3.10–3.14 on
  `ubuntu-24.04` — compatibility with 3.4–3.9 isn't currently verified by the project's own CI.
- `setup.py`'s `get_long_description()` reads `README.rst` by filename to build the PyPI long
  description, and `tox.ini`'s `docs` environment runs `rst2html.py --strict README.rst`. This
  rewrite replaces that file with `README.md`; `python setup.py sdist`/`bdist_wheel` and
  `tox -e docs` will need `setup.py`/`tox.ini` updated to point at the new filename (or read
  `README.md` instead) before they'll work again — this is out of scope for a README rewrite but
  worth flagging since it affects packaging and releases (`Makefile`'s `dist`/`docs`/`release`
  targets, `docs/developer/releasing.rst`).

## Contributing

See `docs/developer/` (testing, releasing, GPG signing) for the contributor workflow, and
`docs/changelog.rst` for release history. Full documentation, including all endpoint examples,
lives under `docs/`.

## License

MIT — see [LICENSE](./LICENSE).
