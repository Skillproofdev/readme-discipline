# Verification log — crossplatform-killport

## Rule 9 audit of prior README (existed before rewrite)

- "works in Windows, Linux, and Mac" — kept, confirmed by `.github/workflows/ci.yml` matrix
  (`os: [ubuntu-latest, macos-latest, windows-latest]`) and by `killport.js:51-62`
  (`process.platform === 'win32'` branch vs. `lsof` branch).
- "actively maintained by a team" — kept, `package.json:5-9` lists a contributors entry pointing
  at the GitHub contributors page; not independently verifiable further from source alone.
- Linked `USAGE.md` — content folded into new README's Install/Quickstart/Usage instead of an
  external link, since USAGE.md content is now the source for those sections.
- Removed: npm version badge (Rule 8 — not re-added; badge liveness not verifiable offline and
  the README no longer uses badges as spec text).
- Missing and added in the rewrite: documented `--silent` and `-v`/`-version`/`--version` flags
  (not mentioned in prior README at all), a real quickstart with captured output, and a
  Limitations section (prior README had none).

## Claims → evidence

| Claim | Evidence |
|---|---|
| CLI installed globally via `npm i -g crossplatform-killport` | `package.json:19-21` (`bin.killport`), `USAGE.md:3-7`; ran `npm link` + `which killport` + `killport 8080` → confirmed working binary |
| `killport <port>` kills the process on that port | `killport.js:112-119` (main flow), test `should kill process of specified port` passed |
| Node.js >=20.0.0 required | `package.json:23-25` (`engines.node`) |
| Windows may need `Set-ExecutionPolicy Unrestricted` | `USAGE.md:15` |
| `npx crossplatform-killport 8080` usage | `USAGE.md:19-21` (not re-executed — would hit the public npm registry; verified statically against USAGE.md and against local `bin` behavior already run) |
| `node_modules/.bin/killport 8080` usage | `USAGE.md:25-27` |
| Programmatic `spawnSync` usage snippet | `USAGE.md:31-34`, copied verbatim |
| `--silent` flag suppresses output | `killport.js:9-11` (`if (arg === '--silent') silent = true`), test `should kill a specified port while "--silent" mode is enabled` passed |
| `-v`/`-version`/`--version` print version and exit | `killport.js:12-15`; ran `node killport.js -v` → printed `1.0.3` matching `package.json:11` |
| "Port 8080 is available." output | ran `node killport.js 8080` and `killport 8080` directly → exact stdout |
| "Port X is in use... Killed process PID..." output | `killport.js:116-117,101` message templates (not re-captured live since no process was occupying the test port at run time; wording copied verbatim from source, not invented) |
| Windows PID match only for `0.0.0.0:<port>` + `LISTENING` | `killport.js:81-83` |
| *nix lookup uses `lsof -i :<port>` | `killport.js:59-61` |
| Missing `lsof`/`netstat` → `Error finding process on port <port>` | `killport.js:66-69`; test `should throw error when attempting to find PID...` (`test/test.js:203-251`) passed and asserts this exact string |
| Kill uses unconditional `SIGKILL`, no dry-run | `killport.js:100` (`process.kill(pid, 'SIGKILL')`) — no alternate signal or preview path found anywhere in file |
| Permission-denied handling, no privilege escalation | `killport.js:102-107`; test `should throw permission denied error...` passed, `test/util/permissionDeniedError.js` |
| One port per invocation | `killport.js:18` (`parseInt(process.argv[2], 10)`, single positional arg, no loop/range parsing) |
| CI covers Node 22.x/24.x only, engines allows >=20.0.0 | `.github/workflows/ci.yml:7-9` vs `package.json:23-25` |
| License: CC-BY-4.0 | `LICENSE.md:4`, `package.json:17` |
| `npm t` → 11 passing | ran ✓ `npm t` locally, all 11 test names logged |
| `npm run lint` clean | ran ✓ `npm run lint` (via `standard`), no output = pass |

## Commands — run status

- `npm ci` — ran ✓ (362 packages installed, 0 errors)
- `npm run lint` — ran ✓ (clean, no violations)
- `npm t` — ran ✓ (11 passing)
- `node killport.js 8080` — ran ✓ ("Port 8080 is available.")
- `node killport.js -v` — ran ✓ ("1.0.3")
- `npm i -g crossplatform-killport` (quickstart install line) — not executed against the public
  registry from this checkout; equivalent local behavior verified via `npm link` + `killport 8080`
  ran ✓, and the command itself is copied verbatim from `USAGE.md:6-7`.
- `npx crossplatform-killport 8080` — not executed (would fetch from the public npm registry);
  verified statically against `USAGE.md:19-21`.
- `node_modules/.bin/killport 8080` — not executed as a separate step; functionally identical to
  the `npm link`-produced binary already run.

## Deliberately left out for lack of evidence

- No badges re-added (prior README's npm-version badge dropped — liveness unverifiable offline,
  and Rule 8 disfavors decorative badges).
- No claim about performance/scale, since nothing in source addresses it.
- No claim that `killport` supports IPv6-only scenarios on Windows — the Windows regex only
  matches `0.0.0.0:<port>`; IPv6 handling on Windows is unverified and therefore stated as a
  limitation rather than a feature.
