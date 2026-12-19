# cli-builder

A skill for your coding agent (Claude Code, Codex and others that load `SKILL.md` skills) that builds a command-line interface for **your** product: one CLI that people, scripts, CI and AI agents all use, built by rules distilled from about fifteen production CLIs.

You don't need to hold the details. The agent walks the build in order and checks its own work:

1. **One job first:** a job card with the commands, the evidence and the failure to catch.
2. **Commands:** curated `<noun> <verb>` commands over your existing API, plus one guarded passthrough with schema search.
3. **Output contract:** data on stdout, JSON errors with hints on stderr, a list envelope that says when it's `truncated`, exit codes 0–3.
4. **Omitted vs blank vs zero,** kept distinct from argv to the database.
5. **Login:** OAuth device flow, an env token for CI, a hardened 0600 credential file, `whoami`.
6. **Writes:** every write classified; an ambiguous write reported as uncertain, never retried blindly.
7. **A product skill bundled with the CLI** (`<cli> skill install`), with a contract test against the parser.
8. **Package, test the installed artifact, publish** to PyPI or npm.
9. **Read real usage** and evolve without breaking callers.

It finishes with a design-review checklist ([references/checklist.md](references/checklist.md)) that you can also run on a CLI you already have.

## Install

The skill is this folder. Copy `cli-builder/` into your agent's skills directory; that's the whole install.

| Agent        | This project only                                          | All your projects                           |
| ------------ | ---------------------------------------------------------- | ------------------------------------------- |
| Claude Code  | `.claude/skills/cli-builder/`                              | `~/.claude/skills/cli-builder/`             |
| Codex        | `.agents/skills/cli-builder/`                              | `~/.codex/skills/cli-builder/`              |
| pi           | `.pi/skills/cli-builder/` or `.agents/skills/cli-builder/` | pi's global skills directory (see its docs) |
| Other agents | `.agents/skills/cli-builder/` (the portable location)      | `~/.agents/skills/cli-builder/`             |

It lives in [github.com/muzhig/skills](https://github.com/muzhig/skills). For example, from your product's repo, for Claude Code:

```bash
git clone --depth 1 https://github.com/muzhig/skills /tmp/muzhig-skills
mkdir -p .claude/skills && cp -R /tmp/muzhig-skills/cli-builder .claude/skills/
```

For Codex, copy it to `.agents/skills/` instead.

**Does it load?**

- **Claude Code** may pick up a project skill mid-session, but only once it touches files in that project. A session started in a parent folder won't see it until then. If `/cli-builder` isn't offered, start a new session in the project.
- **Codex:** restart it, or check the skills list. Mention `$cli-builder` or "use the cli-builder skill" if it doesn't pick the skill up from your request.
- **An agent without skill support** can still use it: tell it to read `cli-builder/SKILL.md` first.

## 30-second example

Open your product's repo in the agent and say:

> Add a CLI to this product so my customers' agents can use it. Start with one job: a user lists their overdue invoices and sends one reminder for each. Use the cli-builder skill and run its checklist at the end.

The agent reads your API, writes a job card for you to confirm, then builds the commands, login and tests in order, and reports the checklist with pass, fail or a reason for each item.

Trying it on a toy API first? Give the fake server at least one refusal path, such as a 409 for "already confirmed" or a 422 for a bad value, so the agent can test exit 1 ("the API refused") with something other than a 404, which the skill itself calls ambiguous.

## What's inside

```text
SKILL.md                     when to use it, the build order, an index
references/01-job-card.md … 09-real-usage.md   one file per step
references/checklist.md      the design review
references/example-product.md  Billow, a made-up invoicing SaaS used in the examples
```

## When your case doesn't fit

No API yet, regulated data, an air-gapped install, a CLI that must stay narrow? The skill tells the agent to name the rule that doesn't fit and record the deviation. For anything bigger, talk to the author: https://potapov.dev/

## License

MIT. See [LICENSE](LICENSE).
