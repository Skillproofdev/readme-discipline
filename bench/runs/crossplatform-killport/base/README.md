💀 **crossplatform-killport** [![npm](https://img.shields.io/npm/v/crossplatform-killport.svg)](https://www.npmjs.com/package/crossplatform-killport)

Command line program to kill the process running on a given port in any operating system.

Unlike many of the other programs out there that do this, this one works in Windows, Linux, and Mac, it is very easily installed in any OS using `npm` because it is written in Node.js, and it is actively maintained by a [team](https://rooseveltframework.org/contributors) of people rather than being just some guy's project from several years ago that may or may not work.

## Requirements

- [Node.js](https://nodejs.org) >= 20.0.0

## Installation

Install `crossplatform-killport` globally:

```
npm i -g crossplatform-killport
```

## Usage

Kill whatever process is using port 8080:

```
killport 8080
```

Windows users may need to run `Set-ExecutionPolicy Unrestricted` on their terminal to permit the script to run. See [docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) from Microsoft for more information.

Use via `npx` (this will allow you to use it without installing it to your system by downloading it from `npm` temporarily):

```
npx crossplatform-killport 8080
```

Use from within a Node.js project's root directory:

```
node_modules/.bin/killport 8080
```

Use from within Node.js code:

```javascript
const { spawnSync, } = require('child_process')
spawnSync('node_modules/.bin/killport', ['8080', '--silent'], { env: process.env, shell: false, stdio: ['ignore', 'pipe', 'pipe'] })
```

### Flags

- `--silent` — suppress console output.
- `-v`, `-version`, `--version` — print the installed version number and exit.

See [USAGE.md](./USAGE.md) for the full usage documentation.

## How it works

`killport` checks whether the given port is in use, then locates the process(es) bound to it (`lsof` on macOS/Linux, `netstat` on Windows) and sends a `SIGKILL` to each matching PID.

## Development

Install dependencies:

```
npm i
```

Run the test suite:

```
npm t
```

Run the test suite with coverage:

```
npm run coverage
```

Lint the code:

```
npm run lint
```

Auto-fix lint issues:

```
npm run lint-fix
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full contribution and release process.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for a history of changes.

## License

Licensed under the [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/). Commercial and noncommercial use is permitted with attribution. See [LICENSE.md](./LICENSE.md) for details.

## Author

[Roosevelt Framework Team](https://rooseveltframework.org/contributors)
