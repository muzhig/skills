# Step 1: one job first

A CLI built from a list of endpoints mirrors the API and helps nobody finish anything. Build it from one real job, ship that path end to end, then widen.

## Should there be a CLI at all?

A CLI pays off when someone other than a person in the web UI operates the product: scripts, cron, CI, a support engineer at 3 a.m., or a coding agent with a shell. Agents compose a CLI cheaply: they read `--help`, pipe JSON through `jq`, write to files and loop in code instead of spending a model turn per call. It also turns know-how into code: a rule the tool enforces beats a rule a prompt asks for.

Don't build one when:

- the product is a one-page site or has no API;
- the need is a one-off script (keep it in `scripts/` until a second caller appears);
- the provider's own CLI already covers the job.

## Write the job card

Ask the user for the one job that matters most, or propose one from the product's main use and confirm it. If the user can't be reached, pick the job the API is clearly built around, mark the card "assumed, not confirmed", and carry on. Write the card into the repo (for example `cli/JOBS.md`) before any code:

```text
Job:       <one thing a caller must finish, in the caller's words>
Commands:  <the exact commands they would type, in order>
Evidence:  <what proves it worked: output fields, a follow-up read, exit 0>
Failure:   <one failure the CLI must detect and report, with its exit code>
Negative:  <a query that should return nothing, plus a positive control that should not>
```

Rules for a good card:

- **A job, not an endpoint.** "Remind a customer about overdue invoices, once each", not "call POST /reminders".
- **Evidence is checkable by a script.** A field and an exit code, not "looks right".
- **The failure is a real one** the caller would otherwise miss: an expired login that would print an empty list, a lost response on a write, a filter that silently matched everything.
- **A negative and a positive control.** An empty result is only believable next to a query that should return rows.

See [example-product.md](example-product.md) for a filled card. When real usage exists (support tickets, API logs, scripts the team already runs), mine it for the job instead of guessing.

## Pick the kind

| Kind                                     | When                                           | Prepare                                                                                                     |
| ---------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Product CLI**, installed on its own    | customers or their agents use it               | a PyPI or npm package, device-flow login, profiles, `whoami`, a bundled skill, a clean-install test         |
| **Tool inside a repo**                   | only the team uses it, from a checkout         | one runtime owner (a symlinked launcher or a declared venv), the skill next to the code, a fresh-clone test |
| **Thin wrapper over someone else's API** | the team needs a provider's API from the shell | keep the provider's filters, a raw passthrough, a positive control in the docs, and still a repo with tests |
| **Tool inside an agent session**         | an agent works through a long task with it     | binding to one session, cheap inspect and verify verbs, completion gates in code, durable artifacts         |

Most "add a CLI to my product" requests are the first kind; the rest of the references assume it and note where the others differ.

## Then

Open [02-commands.md](02-commands.md). Build only the card's commands first; `--version` and `--help` come before anything that touches the network.
