# python-shaarli-client

[![Github Actions build status](https://github.com/shaarli/python-shaarli-client/actions/workflows/ci.yml/badge.svg)](https://github.com/shaarli/python-shaarli-client/actions)
[![Documentation Status](https://readthedocs.org/projects/python-shaarli-client/badge/?version=latest)](http://python-shaarli-client.readthedocs.org/en/latest/?badge=latest)

A Python 3 command-line interface to interact with a [Shaarli](https://github.com/shaarli/Shaarli) instance's REST API.

Full documentation: https://python-shaarli-client.readthedocs.io/

## Requirements

- Python 3.4+
- `requests` >= 2.25
- `pyjwt` == 2.13.0

## Installation

### From the Python Package Index (PyPI)

The preferred way of installing `shaarli-client` is within a Python virtualenv:

```bash
# create and activate a new virtualenv
$ python3 -m venv ~/.virtualenvs/shaarli
$ source ~/.virtualenvs/shaarli/bin/activate

# install shaarli-client
(shaarli) $ pip install shaarli-client
```

### From source

```bash
$ git clone https://github.com/shaarli/python-shaarli-client
$ cd python-shaarli-client

$ python3 -m venv ~/.virtualenvs/shaarli
$ source ~/.virtualenvs/shaarli/bin/activate

(shaarli) $ python setup.py install
```

You can also install directly from the git repository with `pip`:

```bash
$ pip3 install git+https://github.com/virtualtam/python-shaarli-client@master
```

## Configuration

`shaarli-client` loads instance information from a configuration file, located at (in order of precedence):

- a user-specified location, via the `-c`/`--config` flag
- `~/.config/shaarli/client.ini` (recommended)
- `~/.shaarli_client.ini`
- `shaarli_client.ini` (in the current directory)

Several Shaarli instances can be configured, e.g.:

```ini
[shaarli]
url = https://host.tld/shaarli
secret = s3kr37!

[shaarli:shaaplin]
url = https://shaarli.shaapl.in
secret = m0d3rn71m3s

[shaarli:dev]
url = http://localhost/shaarli
secret = asdf1234
```

The `[shaarli]` section is the default instance; any `[shaarli:<name>]` section can be selected with `-i <name>`, e.g. `shaarli -i dev get-info`.

See the [configuration documentation](docs/user/configuration.rst) for details.

## Usage

Once installed, `shaarli-client` provides the `shaarli` command to interact with a Shaarli instance's REST API:

```
$ shaarli -h
usage: shaarli [-h] [-c CONFIG] [-i INSTANCE] [-u URL] [-s SECRET]
               [-f {json,pprint,text}] [-o OUTFILE] [--insecure]
               {get-info,get-links,post-link,put-link,get-tags,get-tag,put-tag,delete-tag,delete-link}
               ...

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

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Configuration file
  -i INSTANCE, --instance INSTANCE
                        Shaarli instance (configuration alias)
  -u URL, --url URL     Shaarli instance URL
  -s SECRET, --secret SECRET
                        API secret
  -f {json,pprint,text}, --format {json,pprint,text}
                        Output formatting
  -o OUTFILE, --outfile OUTFILE
                        File to save the program output to
  --insecure            Bypass API SSL/TLS certificate verification
```

### Examples

Get instance info:

```bash
$ shaarli get-info
```

Get links matching tags:

```bash
$ shaarli get-links --searchtags super hero
```

Create a new link:

```bash
$ shaarli post-link --url https://w3c.github.io/activitypub/
```

Update an existing link (e.g. mark it private):

```bash
$ shaarli put-link --private 3252
```

List tags:

```bash
$ shaarli get-tags --limit 5
```

Rename a tag:

```bash
$ shaarli put-tag w4c --name w3c
```

See the [usage documentation](docs/user/usage.rst) for the full set of examples, including notes on line breaks in descriptions and the `NOT` (`-`) search operator.

## Development

Tests, static analysis and documentation are managed with [tox](http://tox.readthedocs.org/en/latest/).

```bash
# create a project virtualenv
$ python3 -m venv .venv
$ . .venv/bin/activate

# install tox
$ pip install -r requirements/ci.txt

# renew test virtualenvs, run all tests and generate the documentation
$ tox -r

# run specific test environments
$ tox -e py34 -e py36
```

Coding style is checked with `isort`, `pycodestyle`, `pydocstyle` and `pylint`; tests are run with `pytest` (with `pytest-pylint` and `pytest-cov`). See [docs/developer/testing.rst](docs/developer/testing.rst) for details.

For editor integration or local debugging, install the development dependencies directly:

```bash
$ pip install -r requirements/dev.txt
```

## License

MIT — see [LICENSE](LICENSE).

## Maintainer

VirtualTam
