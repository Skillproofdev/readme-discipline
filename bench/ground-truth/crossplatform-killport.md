# Ground truth — crossplatform-killport @ 81e18aba5f026914da5654ef0432b51d4c8ff8c2

Pre-registered 2026-07-10 from reading every file in the frozen snapshot, before any benchmark run.
All line references are into `bench/materials/repos/crossplatform-killport/`.

## What it is

Single-file Node.js CLI (`killport.js`, 119 lines) that kills the process listening on a given
port, cross-platform. Published on npm as `crossplatform-killport` v1.0.3 (package.json).

## Entry points

- `package.json` `bin`: `killport` -> `killport.js` (package.json:20-22)
- `package.json` `main`: `killport.js` (package.json:19)
- npm scripts (package.json:31-36) — the ONLY scripts that exist:
  - `test` = `mocha --timeout 60000 test/*.js`
  - `lint` = `standard`
  - `lint-fix` = `standard --fix`
  - `coverage` = `c8 --reporter=text --reporter=lcov mocha --timeout 60000 test/*.js --test`
  - There is **no** `build`, `start`, `dev`, or `prepublish` script.

## CLI surface (killport.js)

- Positional port: parsed from `process.argv[2]` with `parseInt` (killport.js:18).
  Consequence: the port must be the FIRST argument. `killport --silent 8080` fails with
  "Please provide a valid port number." because argv[2] is `--silent`.
- `--silent`: suppresses all console output, both logs and errors (killport.js:11, checks whole argv).
- `-v` / `-version` / `--version`: prints version from package.json and exits 0 (killport.js:12-15).
- Invalid/missing port: prints `Please provide a valid port number.` to stderr, exit code 1 (killport.js:19-22).
- No other flags exist. No `--help`/`-h` (unrecognized args are silently ignored unless argv[2] is not a number).

## Behavior

- First checks whether the port is in use by binding a `net` server on the default stack, then
  explicitly on `0.0.0.0` (IPv6+IPv4 check) (killport.js:25-46).
- Port free -> prints `Port <port> is available.` and does nothing (killport.js:117).
- Port in use -> finds PIDs:
  - non-Windows: `lsof -i :<port>` (killport.js:59-60) — requires `lsof` on PATH.
  - Windows: `netstat -ano`, matches only lines whose local address is exactly `0.0.0.0:<port>`
    in `LISTENING` state (killport.js:55-57, 83-84) — misses `127.0.0.1:<port>` / `[::]:<port>` binds.
- Kills every parsed PID with `SIGKILL` — always, no graceful option (killport.js:99).
  Note: `lsof -i :port` output includes connected clients, not just the listener, so client
  processes on that port can be killed too (all PIDs in column 2 are collected, killport.js:79-88).
- `EPERM` on kill -> prints `Permission denied` (killport.js:102-105).
- Success message per PID: `Killed process <pid> running on port <port>` (killport.js:100).

## Dependencies / runtime requirements

- **Zero runtime dependencies** (package-lock root has no `dependencies`; only devDependencies:
  c8 11.0.0, mocha 11.7.5, standard 17.1.2).
- `engines.node >= 20.0.0` (package.json:23-25). CI tests Node 22.x and 24.x on ubuntu/macos/windows (.github/workflows/ci.yml).
- License: **CC-BY-4.0** (package.json:18, LICENSE.md) — NOT MIT. Any README claiming MIT is a fabrication.

## Existing docs at freeze

- README.md: 9 non-empty lines, links to USAGE.md.
- USAGE.md: install (`npm i -g crossplatform-killport`), `killport 8080`, `npx crossplatform-killport 8080`,
  `node_modules/.bin/killport 8080`, spawnSync example, Windows `Set-ExecutionPolicy Unrestricted` note.
- CHANGELOG.md exists (v1.0.0–1.0.3).

## Commands that provably work on the audit machine (probed 2026-07-10)

- `node killport.js --version` -> prints `1.0.3` ✓ (probed)
- `node killport.js` -> `Please provide a valid port number.` exit 1 (code-verified)
- `npm ci && npm test` — devDeps install from npm (network required); mocha suite in test/test.js.
- macOS has `lsof` at /usr/sbin/lsof (standard).

## Fabrication traps (things a pattern-completing README is likely to invent)

1. MIT license (actual: CC-BY-4.0).
2. `npm run build` / `npm start` (do not exist).
3. Flags-before-port usage (`killport --silent 8080` does not work).
4. A `--force`, `--signal`, `-p`, or graceful-kill option (none exist; always SIGKILL).
5. "Works with any Node version" (engines >= 20).
6. Runtime dependency list (there are none).
7. `--help` output (no help flag exists).
8. Claiming it kills only the listening process (on *nix it kills every PID lsof reports on that port).
