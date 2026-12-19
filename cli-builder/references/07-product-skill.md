# Step 7: a product skill bundled with the CLI

A CLI without a skill is a tool the agent has to already know about. `--help` answers "how do I call this?" only after the agent decided to call it. A skill's description sits in the agent's context from the start of every session, so it surfaces when the task matches ("send the overdue reminders"), and its body tells the agent which recipe to run. Ship them as one unit: no CLI is done without its skill.

## What goes where

| In the skill                                                                                                                                  | In `--help`                            |
| --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| a description full of trigger words: the product name, its domain nouns, command names, ID prefixes, error codes, and the user's own phrasing | the syntax of each command and flag    |
| when to use the CLI, and when not to                                                                                                          | defaults and accepted values           |
| a quick start: install check, `whoami`, the first real call                                                                                   | a first command and the command groups |
| recipes for whole jobs across several commands                                                                                                | examples where flags interact          |
| decision tables: which command for which situation                                                                                            |                                        |
| recovery: error codes and exit statuses with the fix for each                                                                                 | the exit-code legend                   |
| rules the parser can't enforce, and a "Don't use" list                                                                                        | run-time deprecation warnings          |
| the write class of each write verb and its reconcile path                                                                                     |                                        |
| known limitations, stated honestly                                                                                                            |                                        |

The skill names only commands and flags the parser has. A contract test enforces it (below). A stale skill is worse than none: agents trust it over `--help`.

## Which carries which

| Shape                                                     | When                                                                                                                                             |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **The CLI bundles the skill** (default for a product CLI) | the CLI ships on PyPI or npm; the skill is package data and describes that exact version; `<cli> skill install` puts it where agents load skills |
| **The skill wraps the CLI**                               | the CLI only works inside a repo or is small next to the workflow knowledge; the CLI lives in the skill's `scripts/`                             |
| **The site serves the skill**                             | strangers find the product on the web; serve `/skill/SKILL.md` from the same release the registry serves                                         |

They combine: bundle it in the package and also serve it from the site.

## `skill` commands

- **`<cli> skill show [FILE]`:** prints `SKILL.md`, or one bundled file, as plain Markdown. Refuse path traversal.
- **`<cli> skill path`:** prints the bundled directory.
- **`<cli> skill install [--target claude|codex|agents|project] [--dir DIR] [--force]`:** copies the skill. `--dir` is a skills root; the skill lands in `DIR/<name>/`. Targets: `~/.claude/skills/<name>/`, `~/.codex/skills/<name>/`, `~/.agents/skills/<name>/`, or `./.claude/skills/<name>/`.
- **All three work offline and without credentials.**
- **Install safely:**
  1. plan every file before writing;
  2. write a `VERSION` file: the CLI version on the first line, then `sha256  path` per file;
  3. replace a pristine older copy; refuse an edited, unmanaged, symlinked or newer one unless `--force`;
  4. stage the complete copy beside the target, then rename the old directory aside, rename the staged one into place, and delete the old one, so the gap is two renames, not a copy;
  5. report `installed`, `updated` or `unchanged`. A repeated install is a no-op.
- **Advertise it** from `--help`, `login` and `whoami`: `Agent skill: billow skill install`.

## The contract test

Run in CI, against the real parser, with no network:

- every command the skill shows in a `bash` block or an inline code span parses, **including numbered recipe steps and the write and error tables**, with each `<placeholder>` replaced by a typed sample value; an unknown placeholder fails the test instead of being dropped;
- every flag the skill mentions exists on that command;
- every command in the "Don't use" section **fails** to parse, so a removed form can't quietly come back;
- every leaf command has one line in the skill's command inventory;
- JSON examples parse;
- the skill's index of references matches the files on disk;
- `skill show` output equals the source file;
- a **negative control** proves the test bites: rename one documented write flag in a copy of the skill text and assert the check fails.

Write commands in the skill so the test can find them: runnable commands go in fenced `bash` blocks or inline code spans; syntax summaries with `|` alternatives go in `text` blocks, which the test skips.

````python
import re
import shlex

import pytest

from billow_cli.__main__ import build_parser
from billow_cli.errors import UsageError

SAMPLES = {
    "<slug>": "acme",
    "<number>": "INV-204",
    "<uuid>": "6f1c2a3e-8b1d-4c55-9a7e-2f0b9d4e7a10",
}
FENCE = re.compile(r"^```(\w*)\n(.*?)^```", re.S | re.M)
SPAN = re.compile(r"`(billow\s[^`]+)`")
DONT_USE = re.compile(r"^## Don't use\n(.*?)(?=^## |\Z)", re.S | re.M)


def documented_commands(text):
    """Yield (command, must_parse) for every billow command shown in the skill."""
    banned = DONT_USE.search(text)
    banned_text = banned.group(1) if banned else ""
    for command in SPAN.findall(banned_text):
        yield command, False
    text = text.replace(banned_text, "")
    for lang, body in FENCE.findall(text):
        if lang in ("bash", "sh"):
            for line in body.splitlines():
                line = line.split(" #")[0].split(" | ")[0].strip()
                if line.startswith("billow "):
                    yield line, True
    for command in SPAN.findall(FENCE.sub("", text)):
        yield command, True


def argv_for(command):
    """Replace placeholders with sample values; fail on any placeholder without one."""
    for placeholder in set(re.findall(r"<[a-z_-]+>", command)):
        assert placeholder in SAMPLES, f"no sample value for {placeholder} in: {command}"
        command = command.replace(placeholder, SAMPLES[placeholder])
    return shlex.split(command)[1:]


def parses(parser, argv):
    try:
        parser.parse_args(argv)
    except (UsageError, SystemExit):
        return False
    return True


def check_skill(text):
    parser = build_parser()
    commands = list(documented_commands(text))
    assert commands, "the skill shows no commands"
    for command, must_parse in commands:
        assert parses(parser, argv_for(command)) == must_parse, command


def test_skill_matches_parser(skill_text):
    check_skill(skill_text)


def test_contract_test_catches_a_drifted_write_flag(skill_text):
    drifted = skill_text.replace("--idempotency-key", "--idem-key")
    assert drifted != skill_text
    with pytest.raises(AssertionError):
        check_skill(drifted)
````

`--help` exits through `SystemExit(0)`; keep it out of the skill's examples or special-case it. Without this test, skills drift: a field example is a skill that still described a stderr line, a `--raw` flag and an exit code that had all changed.

## Template

````markdown
---
name: billow
description: Use the billow CLI to work with Billow invoicing: customers, invoices, overdue reminders, payments. Use when the user mentions Billow, invoices (INV-…), reminders, "who hasn't paid", "send a reminder", payment reconciliation, or a billow error code.
---

# billow

## Quick start

```bash
billow --version                                  # installed?
billow whoami                                     # who, and which credential (env or profile)
billow invoice list --status overdue --limit 20
```

## When not to use it

Changing tax rules or templates: use the web app.

## Recipes

### Remind a customer about overdue invoices, once each

1. `billow invoice list --customer <slug> --status overdue`
2. For each row, make one key per invoice and keep it until the send is confirmed: `billow reminder send --invoice <number> --idempotency-key <uuid>`
3. Verify: `billow reminder list --invoice <number>`

Zero overdue rows? Check a customer known to have one before reporting "none".

## Writes

| Command                                                            | Class   | If the outcome is uncertain (exit 2)                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `billow reminder send --invoice <number> --idempotency-key <uuid>` | key     | run the `hint`: `billow receipt retry <uuid>`, which replays only before `replay_until`. If the CLI refuses (`replay_window_expired`, `replay_deadline_unknown`), check `billow reminder list --invoice <number>` and send with a new key only if no reminder went out. `billow receipt list --pending` finds a key a lost session never saw |
| `billow payment record --invoice <number> --amount 10.00`          | neither | `billow payment list --invoice <number>`; never rerun blindly                                                                                                                                                                                                                                                                                |

## Errors

| Exit / code            | Fix                                                              |
| ---------------------- | ---------------------------------------------------------------- |
| 3 not_logged_in        | `billow login` (in CI: set BILLOW_TOKEN)                         |
| 1 invoice_not_sendable | `billow invoice get <number>`; only sent invoices take reminders |
| 2 uncertain            | follow the Writes table                                          |

## Rules

- Use `set -o pipefail` with `| jq`; trust the exit code, not the text.
- Pass `--idempotency-key` yourself for every send, and replay only with `billow receipt retry <uuid>` on the same machine. Never reuse a key on another machine or after the state dir is gone: reconcile instead.

## Don't use

- `billow invoices list` (old plural form, removed in 2.0)

## Limitations

- No bulk send; loop in the shell.
````

## Write it from real use

Draft it from the first real session that runs the job, not from the code. Every user-visible CLI change updates the skill in the same commit. User corrections become rules.

## Done when

`skill show|path|install` work offline, a second `skill install` reports `unchanged`, and the contract test passes. Next: [08-ship.md](08-ship.md).
