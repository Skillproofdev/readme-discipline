# Benchmark corpus manifest — frozen 2026-07-10

Repos cloned shallow (`git clone --depth 1`), SHA recorded, then `.git/` deleted to save space.
The directories under `materials/repos/` are the canonical frozen snapshots. Do not edit them.

| Repo | Upstream URL | Frozen SHA | Commit date | Size | Stack / artifact | README at freeze |
|---|---|---|---|---|---|---|
| crossplatform-killport | https://github.com/rooseveltframework/crossplatform-killport | `81e18aba5f026914da5654ef0432b51d4c8ff8c2` | 2026-06-19 | 260 KB | Node.js CLI (no runtime deps) | 9 non-empty lines (delegates to USAGE.md) |
| python-shaarli-client | https://github.com/shaarli/python-shaarli-client | `55c034b8a8e58467d262bdb8dae2f49b8e5e0bec` | 2026-07-08 | 196 KB | Python library + CLI (`shaarli` console script) | 10 non-empty lines (badges + 1 sentence + doc link) |
| csrgenerator.com | https://github.com/DavidWittman/csrgenerator.com | `7c6d0cf70809586585734d4bff95f609c19f8511` | 2026-06-21 | 208 KB | Python Flask web service | 10 non-empty lines (Docker one-liner only) |

## Selection criteria check (from docs/readme-skill-research.md "Benchmark design")

- Real third-party GitHub code, actively pushed 2026: all three. Not authored by SkillProof; none was used while writing the skill (skill was written against no external repo; asserted, not provable).
- Size 200–5,000 code lines: killport 536 JS lines (main file 119 + tests), shaarli 1,453 py lines, csrgenerator 511 lines (app 31 + csr 123 + tests ~200 + templates/js).
- Thin README (<15 non-empty lines): all three (verified via GitHub readme API + clone).
- Manifest with executable entry points: package.json `bin`+`scripts`; setup.py `console_scripts`+Makefile+tox.ini; pyproject.toml+Makefile+requirements.txt.
- Diverse stack: Node CLI / Python CLI-library / Python web service.
  **Deviation from the design doc:** the design aimed for a Go-or-Rust tool; this machine has no Go or Rust toolchain (verified 2026-07-10), so command-executability could never be measured for such a repo. Substituted the design's fourth archetype (small web service) as the third repo. Pre-registered here before any benchmark run.

## Re-fetch instructions (if a pristine copy is ever needed)

```
git clone https://github.com/rooseveltframework/crossplatform-killport && git -C crossplatform-killport checkout 81e18aba5f026914da5654ef0432b51d4c8ff8c2
git clone https://github.com/shaarli/python-shaarli-client && git -C python-shaarli-client checkout 55c034b8a8e58467d262bdb8dae2f49b8e5e0bec
git clone https://github.com/DavidWittman/csrgenerator.com && git -C csrgenerator.com checkout 7c6d0cf70809586585734d4bff95f609c19f8511
```
