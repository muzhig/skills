# Step 2: commands

Curated commands for the job, one guarded passthrough for everything else, and help that gets a stranger to a first successful call.

## Build order inside this step

1. `--version` and `--help`: no network, no credentials, stdout, exit 0.
2. The job card's verbs.
3. The passthrough and schema search.
4. Login comes in [05-login.md](05-login.md); until then, read the token from `<NAME>_TOKEN`.

## Grammar

- **`<cli> <noun> <verb>`.** `billow invoice list`, not `billow list-invoices`. Noun-first groups related verbs and avoids `create_x` vs `x_create` drift.
- **The same verbs on every noun:** `list`, `get`, `create`, `update`, `delete`, plus domain verbs (`send`, `void`, `run`). If a noun has items, it has `list`; agents guess it.
- **Hot-path aliases at the top level** only for the loop callers run most, and only explicit ones. Turn off prefix abbreviation (`argparse.ArgumentParser(allow_abbrev=False)`); never a catch-all default subcommand.
- **Identifiers people already use.** Accept `--customer acme` (a slug or human key) and resolve it server-side; don't make callers carry UUIDs.
- **A bare command never acts.** A multi-command CLI with no verb prints its command groups to stdout and exits 0; a single-purpose tool with no verb runs its read-only `status`.
- **Avoid confusable pairs** (`update`/`upgrade`) and more than one kind of positional argument.
- **Operator-only commands** (`admin …`) never ship in the public package.

## Flags and arguments

- **Flags over positionals** for anything beyond the main object: order-free, self-describing, easy to extend.
- **Every flag has a long form;** short forms only for the most common. Standard names: `-h/--help`, `--version`, `--json`, `-o/--output`, `-q/--quiet`, `-n/--dry-run`, `-f/--force`, `--yes`, `--no-input`, `--limit`, `--offset`.
- **Long or multi-line input comes from a file or stdin:** `--body-file PATH|-`. Shell-quoting Markdown or JSON is the most common agent failure; files remove it. Cap the size.
- **`-` means stdin/stdout.** Read stdin only when it isn't a TTY; otherwise fail with a hint instead of hanging.
- **`--` ends option parsing** for passthrough commands.
- **Validate shape early and specifically:** types, ranges, required flags, ID patterns, `--limit ≥ 1`, incompatible flags rejected with the reason, all at exit 3 before any request. Business rules and enums belong to the server: don't copy a server-owned enum into argparse `choices` (it drifts the day the server adds a value) unless the CLI reads the list from the server; let the server refuse with its own code (exit 1). Hide unsupported CLI options from help instead of failing at run time.
- **No prompt is ever required.** Every prompt has a flag; without a TTY, fail and name the flag.
- **Secrets never on argv** (they land in `ps` and shell history). See [05-login.md](05-login.md).

## The passthrough: one bounded way to reach the whole API

Curated verbs cover the common jobs. Everything else goes through one passthrough with **the same token and permissions** as the curated verbs, so it adds reach, not authority.

- **REST:** `<cli> api get|post|put|patch|delete <path> [--body-file PATH|-] [--query k=v]`, plus `<cli> schema --grep <word>` that searches the live OpenAPI and prints matching operations (method, path, summary, parameters). Fetch the spec live; a cached spec can't tell you it's stale.
- **GraphQL:** `<cli> gql -q '<query>' --var k=v [--field-file NAME=PATH|-]` plus `<cli> schema --sdl` / `--grep`.
- **Third-party wrapper:** a raw `api` verb that keeps the provider's filters.

**Guard it:**

- Reads run freely. A write through the passthrough (any non-GET, any GraphQL mutation) requires `--apply`; without it, print what would be sent and exit 3 before any request. Detect mutations by parsing (tokenize the GraphQL document and skip strings and comments), not by a substring match.
- Keep a registry of dangerous routes with the reason for each (bulk delete, real email to customers, billed calls) and require a flag that names the danger, such as `--yes-really-email-customers`. Print the reason when refusing.
- Send only the variables and fields the caller gave; "absent" must never become "empty" ([04-empty-values.md](04-empty-values.md)).
- Document variable precedence once (for example `--vars-file` < `--var` < `--field-file`) and whether `--var` values are JSON or strings.

**When to have no passthrough:** when the CLI's authority must stay narrow (a support tool that may only read three things). Then every new read needs a release; say so in the skill.

## Help that works for agents

- **Top-level help:** one line on what the CLI is, a first successful command, the command groups, the exit codes, and the skill advert: `Agent skill: <cli> skill install (or <cli> skill show)`.
- **Command help leads with 1–5 realistic examples,** especially where flags interact. Examples measurably improve how accurately agents fill parameters.
- **A usage error says what was wrong and how to fix it:** the flag, the accepted values, a "did you mean" for near-miss verbs. Exit 3 (argparse defaults to 2; remap it, see [03-output-contract.md](03-output-contract.md)).
- **Hints go to stderr, after stdout is flushed, and never change the exit code.** Only hint when you are sure; a hint that cries wolf is worse than none.
- **Help is the reference, not the manual.** Recipes, workflows and error tables go in the product skill ([07-product-skill.md](07-product-skill.md)).

```python
EPILOG = """\
First command:
  billow whoami
  billow invoice list --status overdue --limit 20

Exit codes: 0 ok · 1 refused by the API · 2 transport or uncertain write · 3 usage, config or login
Agent skill: billow skill install (or billow skill show)
"""
```

## Partial reads

- **Lists are bounded by default** (`--limit`, `--offset` or a cursor) and return the envelope in [03-output-contract.md](03-output-contract.md).
- **Filter and sort on the server.** Never download a collection to filter it locally.
- **Field selection where payloads are wide:** `--fields id,number,total,status`; bare `--fields` lists the available names. Prefer human-readable fields over internal IDs and MIME types.
- **Read a slice of big documents:** `--section`, `--offset/--limit` by line.
- **Big artifacts go to a file;** print the path and a summary, so a transcript carries a pointer, not the payload.

## Done when

`--help` and `--version` work with no network; the job card's commands run against the API (or a fake of it); the passthrough refuses an unflagged write with exit 3 before sending anything. Next: [03-output-contract.md](03-output-contract.md).
