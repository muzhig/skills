# Step 9: read real usage

The first version is a guess. Real callers, and agents most of all, show what's missing within a week: verbs they guess, flags they get wrong, documents they read whole when a slice would do, writes they retry after an error.

## Where to look

- **Agent transcripts** from the team's own sessions that used the CLI. They are the richest source: the command, the output, and what the agent did next.
- **Server access logs** by `User-Agent: <cli>/<version>`: which commands and versions are in use, error rates per endpoint.
- **Support questions** and scripts people wrote around the CLI.

## What to count

| Signal                                                 | Usually means                         | Fix                                       |
| ------------------------------------------------------ | ------------------------------------- | ----------------------------------------- |
| a guessed verb that doesn't exist (`invoice search`)   | a missing verb or alias               | add it, or a "did you mean"               |
| the same usage error repeated                          | a confusing flag or help              | rename with a deprecation, add an example |
| full reads followed by `jq` slicing                    | no partial read                       | add `--fields`, `--section`, a filter     |
| a write retried after exit 2                           | the reconcile path isn't in the skill | add it to the recipe and the error table  |
| long chains of calls for one job                       | a missing workflow verb               | add a verb that does the job, or a `next` |
| the passthrough used for the same call again and again | a missing curated verb                | promote it                                |

A scripted pass over the transcripts (extract every `<cli> …` invocation with its exit code) beats reading them by hand. One product's CLI improvement plan came from about 2,100 real invocations, not from ideas. Most fixes land in the skill, not the parser: the skill is the deliverable; the CLI fixes serve it.

## Evolving without breaking

- **Commands, flags, env vars, config and JSON fields are all interface.** Adding is free; renaming or changing meaning breaks callers.
- **Deprecate for one release:** release N keeps the old form working and prints a warning on stderr (stdout untouched); release N+1 makes it a hard error naming the replacement. List deprecated forms in the skill's "Don't use" section.
- **Verify the live surface before planning a change** (`--help`, `schema`); plans and tickets go stale.
- **Compatibility shims carry a removal date** and a ticket, or they stay forever.

## Diagnostics and telemetry

- **Findable on failure:** the resolved origin, profile and credential source, the transport cause, the timeout and the server's request id.
- **`<NAME>_DEBUG=1`** for tracebacks, **`<NAME>_DEBUG=api`** for redacted HTTP traces on stderr.
- **Telemetry is opt-in,** if it exists at all: document what is collected, never raw arguments, bodies or credentials; honor `DO_NOT_TRACK`; offer a mode that prints the payload instead of sending it. Server logs plus the `User-Agent` usually answer the question first.

## MCP, later

Only after the CLI and skill work, consider an MCP server for clients with no shell. Keep both thin over one operations layer and test parity on values and denials, not only on names. On equal operations the two cost about the same; the operations decide the bill, not the transport.

## Done when

A usage review has a date and an owner (a week after release is a good first one; if you can't create a calendar entry or ticket, write the date and the method in the README and tell the user) and the skill names its known limitations. Then run [checklist.md](checklist.md).
