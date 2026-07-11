# crossplatform-killport

`crossplatform-killport` is a command-line tool that finds and kills whichever process is
listening on a given TCP port, on Windows, Linux, and macOS. It exists so you don't have to
remember (or look up) the OS-specific incantation — `lsof`/`kill` on Unix, `netstat`/`taskkill`
concepts on Windows — every time a dev server or stray process is squatting on a port you need.

## Install

Requires [Node.js](https://nodejs.org) `>=20.0.0` (`package.json` `engines`).

```
npm i -g crossplatform-killport
```

Windows users may need to run `Set-ExecutionPolicy Unrestricted` in their terminal to permit the
script to run. See Microsoft's [execution policy docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)
for details.

## Quickstart

```
killport 8080
```

If nothing is listening on the port, you'll see:

```
Port 8080 is available.
```

If a process is using it, `killport` finds and kills it:

```
Port 8080 is in use. Attempting to kill the process...
Killed process 12345 running on port 8080
```

## Usage

Kill whatever is running on a port:

```
killport <port>
```

Run it without installing, via `npx`:

```
npx crossplatform-killport 8080
```

From inside a Node.js project's `node_modules`:

```
node_modules/.bin/killport 8080
```

Call it programmatically from Node.js code:

```javascript
const { spawnSync } = require('child_process')
spawnSync('node_modules/.bin/killport', ['8080', '--silent'], { env: process.env, shell: false, stdio: ['ignore', 'pipe', 'pipe'] })
```

Flags:

- `--silent` — suppress all console output.
- `-v`, `-version`, `--version` — print the installed version (`1.0.3`) and exit.

## Limitations

- On Windows, the process lookup only matches listeners bound to all interfaces
  (`0.0.0.0:<port>` in `LISTENING` state, from parsing `netstat -ano`). A process bound to a
  specific address won't be found or killed on Windows.
- On Linux/macOS, process lookup shells out to `lsof`. If `lsof` isn't installed or isn't on
  `PATH`, `killport` reports `Error finding process on port <port>` and kills nothing.
- Kills are unconditional `SIGKILL` — there's no graceful-termination (`SIGTERM`) option and no
  dry-run/list mode to preview which PID(s) would be killed before it happens.
- If the OS denies permission to kill the target process, `killport` reports `Permission denied`
  and stops; it does not attempt privilege escalation.
- One port per invocation — there's no built-in way to pass a range or list of ports in a single
  command.
- CI (`.github/workflows/ci.yml`) exercises Node.js 22.x and 24.x on Ubuntu, macOS, and Windows;
  behavior on Node 20.x–21.x (allowed by the declared `engines` range) isn't covered by the
  project's own test matrix.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the pull request checklist and release process, and
[CHANGELOG.md](./CHANGELOG.md) for release history.

## License

[Creative Commons Attribution 4.0 International](./LICENSE.md).
