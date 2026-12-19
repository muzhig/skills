---
name: cli-builder
description: Build a command-line interface for an existing product or API that humans, scripts, CI and coding agents can all use. Use when the user says "add a CLI to my product", "build a CLI for my SaaS", "make my API usable by agents", "give my app a command line", "wrap our REST/GraphQL API in a CLI", "agent-friendly CLI", "ship a CLI on PyPI or npm", or asks how to design CLI commands, JSON output, exit codes, error messages, CLI login (device flow, API tokens), safe writes and retries, or a skill that teaches agents to use their CLI. Walks the build in order, from one real job to a published, tested CLI with a bundled agent skill, and ends with a design-review checklist.
---

# cli-builder

Build a CLI for the user's own product: one door that a person at a terminal, a cron job, CI and a coding agent all use, with the same permissions as the web app. The rules come from about fifteen production CLIs. They are defaults with reasons, not law: when the user's product needs something else, deviate and write the reason down in the project's `AGENTS.md` or README.

## When to use it

- The product has an API (REST, GraphQL, RPC) and wants a CLI over it, new or a rework of an old one.
- A thin wrapper over someone else's API for the user's team.
- Reviewing an existing CLI: skip to [references/checklist.md](references/checklist.md).

**Don't build one** for a one-page site, a one-off script (keep it in `scripts/` until a second caller shows up), or a job the provider's own CLI already covers. Say so and stop.

## How to work

- **Read the product first:** its API (OpenAPI, GraphQL schema, routes), its auth, and its language. Ask the user only what the code can't tell you, mainly the first job (step 1). If nobody can answer, make the sensible assumption, write it down next to the job card, and flag it in the final report.
- **Open the step's reference when you reach the step,** and follow its links to other steps when it points there. Reading them all first is fine on a big build; skipping one is not.
- **Ship one job end to end** before widening the command tree.
- **Logic stays in the service.** The CLI is argv → API request → output. Business rules, authorization and empty-value rules belong on the server, where every client gets them. The line: the CLI checks **shape** (types, ranges, required flags, ID patterns, incompatible flags) so a bad call fails fast with exit 3; the server owns **business rules and enums**. Don't hard-code an enum the server owns (no argparse `choices` copied from the API) unless the CLI reads it from the server.
- Where a reference shows code, it is Python stdlib; the same shapes work in Node. Match the product's stack when the user prefers.

## Build order

| #   | Step                                                                                                                                                                 | Done when                                                                   | Reference                                                 |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1   | **One job first.** Write the job card: job, commands, evidence, failure. Pick the kind of CLI.                                                                       | the card is in the repo and the user agreed                                 | [01-job-card.md](references/01-job-card.md)               |
| 2   | **Commands.** Curated `<noun> <verb>` commands over the existing API for that job, plus one guarded passthrough with schema search. Help that shows a first command. | `--help` works offline; the job's verbs exist                               | [02-commands.md](references/02-commands.md)               |
| 3   | **Output contract.** stdout vs stderr, JSON, the list envelope with `truncated`, exit codes 0–3, JSON errors with a hint.                                            | every command obeys it; tests check it                                      | [03-output-contract.md](references/03-output-contract.md) |
| 4   | **Omitted vs blank vs zero.** Keep them distinct from argv to the database.                                                                                          | the omitted / null / blank / value matrix is tested on the wire             | [04-empty-values.md](references/04-empty-values.md)       |
| 5   | **Login.** Device flow preferred, env token for CI, hardened 0600 credential file, `whoami`, `logout`.                                                               | `whoami` reports the identity and its source                                | [05-login.md](references/05-login.md)                     |
| 6   | **Writes.** Classify every write; never retry an uncertain one; dry runs and confirmations.                                                                          | each write verb has its class written next to it                            | [06-writes.md](references/06-writes.md)                   |
| 7   | **Product skill.** A skill bundled in the CLI, `<cli> skill install`, a contract test against the parser.                                                            | the contract test passes                                                    | [07-product-skill.md](references/07-product-skill.md)     |
| 8   | **Package, test, publish.** Test the installed artifact outside the checkout; publish to PyPI or npm.                                                                | a clean install runs the job (from the registry once publishing is allowed) | [08-ship.md](references/08-ship.md)                       |
| 9   | **Read real usage.** Mine transcripts and logs; evolve without breaking.                                                                                             | a usage review is scheduled                                                 | [09-real-usage.md](references/09-real-usage.md)           |
| ✓   | **Design review.** Run the checklist before calling the CLI done.                                                                                                    | every item passes or has a written reason                                   | [checklist.md](references/checklist.md)                   |

Steps 2–6 are one pass over the first job's commands, not five passes over the whole API. For a first smoke pass, do step 1, the job's curated commands and step 3's contract first, then add step 2's passthrough and schema search. Do step 5 before any command that needs auth can be tested against a real server; on a fake server, an env token is enough until then.

## References

- [example-product.md](references/example-product.md): Billow, the made-up invoicing SaaS the references use as their running example.
- [01-job-card.md](references/01-job-card.md): the job card, when not to build, the four kinds of CLI.
- [02-commands.md](references/02-commands.md): grammar, verbs, flags, help, the passthrough and its guard, partial reads.
- [03-output-contract.md](references/03-output-contract.md): streams, formats, list envelope, empty results, exit codes, error shape, long operations, TTY.
- [04-empty-values.md](references/04-empty-values.md): omitted, null, blank, false and zero.
- [05-login.md](references/05-login.md): choosing the login, device flow, credential store, precedence, `whoami`/`logout`, secret and network hygiene, agent identities.
- [06-writes.md](references/06-writes.md): write classes, uncertain writes, idempotency keys, preconditions, dry runs, confirmations, plans and receipts.
- [07-product-skill.md](references/07-product-skill.md): why the CLI needs a skill, what goes in it, `skill install`, the contract test, a template.
- [08-ship.md](references/08-ship.md): package layout (Python and Node), startup time, tests, installed-artifact check, PyPI and npm release, updates.
- [09-real-usage.md](references/09-real-usage.md): usage mining, evolving the surface, diagnostics, telemetry.
- [checklist.md](references/checklist.md): the design review.

## When the case doesn't fit

If the product's constraints break these defaults (no API yet, regulated data, an on-prem install with no browser, a CLI that must not have a passthrough), say which rule doesn't fit and why, pick the nearest safe option, and record the deviation. The author takes questions at https://potapov.dev/.
