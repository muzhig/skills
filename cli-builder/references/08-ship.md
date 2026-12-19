# Step 8: package, test the installed artifact, publish

A CLI that works from the checkout can still ship broken: a missing data file, a version that prints the old number, an import that only resolves from the repo root. Test what users install, from where they install it.

## Package layout

### Python (default: stdlib core)

```text
cli/
  pyproject.toml            [project.scripts] billow = "billow_cli.__main__:main"; package data skills/**
  billow_cli/__init__.py    __version__
  billow_cli/__main__.py    parser, dispatch, exit-code mapping
  billow_cli/commands/<noun>.py   register(subparsers) per noun
  billow_cli/transport.py   the one HTTP door: timeouts, redirects, User-Agent, retries for reads only
  billow_cli/credentials.py store, locking, precedence
  billow_cli/errors.py      error classes → exit codes and JSON
  billow_cli/io.py          output modes, --var and --*-file parsing
  billow_cli/skills/billow/ SKILL.md + references/
  tests/
```

- **Stdlib core** (`argparse`, `urllib.request`, `json`): argparse imports in about 4 ms, Click about 16 ms, Typer about 80 ms. Heavy features go behind extras (`billow-cli[watch]`); a missing extra exits 3 and prints the install command.
- **One version source.** `--version` reports the installed version (`importlib.metadata.version("billow-cli")`, or a literal if the distribution name could collide); a test checks the built wheel.
- **One operation table can generate the parser, an MCP catalog and the skill's command inventory,** so they can't disagree.
- **No operator or admin modules in the public wheel;** CI greps the wheel for them.

### Node

```text
cli/
  package.json     "bin": {"billow": "bin/billow.js"}, "files": ["bin", "lib", "skills"], "engines": {"node": ">=20"}
  bin/billow.js    #!/usr/bin/env node; calls lib/main.js and sets process.exitCode
  lib/commands/<noun>.js
  lib/transport.js lib/credentials.js lib/errors.js lib/io.js
  skills/billow/   SKILL.md + references/
  test/
```

- Use `node:util` `parseArgs` or a small parser; keep dependencies few (every one is startup time and supply-chain surface). Built-in `fetch` covers HTTP.
- Set `process.exitCode` and let the process end, so stdout flushes before exit.
- `"files"` is an allowlist: run `npm pack --dry-run` and read what ships.

## Startup

- `--version`, `--help` and `skill show|path` work **offline and without credentials**. Test it.
- Target under 500 ms to first output in a fresh process; at about 2 s people and agents start avoiding the tool. Measure with `time billow --version` or `python -X importtime`.
- Import heavy modules only in the command that needs them, and keep rich-text libraries off the `--json` path.

## Tests

- **Isolate every per-user root:** `HOME`, `USERPROFILE`, `XDG_CONFIG_HOME`, `XDG_RUNTIME_DIR`, `APPDATA` into a temp dir, and clear every `<NAME>_*` variable. Isolating only one of them lets a test write into the developer's real config on another OS.
- **Block the network** in unit tests: patch `urlopen` and `socket.connect` to raise. Use a local fake server for login and the job.
- **Test the contract:** exit codes per class, stdout vs stderr, JSON shapes, redaction, the omitted / null / blank / value matrix on the wire, a lost write response (one call, exit 2, `uncertain`, the key in the error, and a retry with that key causing no second side effect), a refused redirect, a loose credential file refused, two processes refreshing at once.
- **Golden-test help and JSON** where they are contract.
- **Test the installed artifact outside the checkout:**

  ```bash
  set -euo pipefail
  SRC="$(cd "$(dirname "$0")/.." && pwd)"
  WORK="$(mktemp -d)"
  python3 -m build "$SRC" --outdir "$WORK/dist"
  python3 -m venv "$WORK/venv"
  "$WORK/venv/bin/pip" install "$WORK"/dist/*.whl
  BIN="$WORK/venv/bin/billow"
  cd "$(mktemp -d)"
  export HOME="$(mktemp -d)" PYTHONPATH=
  "$BIN" --version
  "$BIN" --help | grep -q "invoice"
  "$BIN" skill show | diff - "$SRC/billow_cli/skills/billow/SKILL.md"
  ```

  Save it as `cli/scripts/check_installed.sh`. `SRC` is absolute and captured before any `cd`, and every run gets fresh build, venv, cwd and `HOME` directories, so an old wheel or a leftover config can't make it pass. For npm: `npm pack --pack-destination "$WORK"`, `npm install -g "$WORK"/billow-cli-*.tgz --prefix "$WORK/npm"`, same checks against `"$WORK/npm/bin/billow"`. Then run the job card against a local fake server with the env token set and no credential file.

- **Execute every claim before writing it down,** in docs and in the skill.

## Publish

**PyPI:** trusted publishing from CI (no long-lived token), tag `cli-v<version>`.
**npm:** `npm publish --provenance` from CI with a granular automation token or trusted publishing.

Release checks, in CI:

1. The tag's commit is on the main branch.
2. The tag equals the package version; the built artifact's `--version` equals both.
3. The version bump updates the lockfile in the same commit.
4. The artifact contains exactly the code and the skill files: no tests, caches, symlinks, admin modules or secrets.
5. The skill contract test passes.
6. **After publishing,** install from the registry with retries and check it: `uvx --refresh --from "billow-cli==$V" billow --version` or `npx -y billow-cli@$V --version`, plus `skill show`.
7. Test the lowest supported runtime version as well as the current one.

## Updates in the field

- **Say which channel owns updates** (`uv tool upgrade billow-cli`, `pipx upgrade`, `npm update -g`) and how to pin or roll back.
- **No self-updater.** An update notice, if any: at most daily, cached, asynchronous, on stderr, skipped in CI and when not a TTY, with `<NAME>_NO_UPDATE_NOTIFIER`. Never block a command on it.
- After an upgrade, check runtime, version and bundled skill together; `skill install` again updates the pristine copy.

## Done when

A clean install from the registry, in a fresh environment with an empty `HOME`, runs `--version`, `--help`, `skill show`, `whoami` (with an env token) and the job card. Next: [09-real-usage.md](09-real-usage.md).
