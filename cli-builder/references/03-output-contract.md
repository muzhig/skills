# Step 3: the output contract

The contract is what a script or an agent branches on: which stream, which shape, which exit code. Fix it before the second command exists, and test it.

## Streams

- **stdout carries the result and nothing else.** Progress, hints, warnings, prompts, login URLs and errors go to stderr. A login banner on stdout breaks every parser downstream.
- **Flush stdout before a trailing hint on stderr,** so ordering survives a merged stream.
- **Hosts mangle streams:** a harness may merge them, clip long output, or report only the last command's status in a pipe. The product skill tells agents to use `set -o pipefail` with `| jq` and to trust the exit code, not the text.
- **A child process keeps its stderr and exit status** when the CLI wraps one.

## Formats and modes

- **Agent-first CLI: JSON by default** (pretty is fine), `--compact` for one line. **Human-first CLI: readable by default, `--json` for machines.** Pick one per CLI by who the main caller is. Human output stays grep-able: one record per line.
- **`--raw` returns the whole response envelope** (`{status, headers, body}` for REST, `data` + `errors` + `extensions` for GraphQL) for debugging.
- **Unwrap the same way everywhere.** If `list` returns `.rows`, every list does.
- **Plain text is a documented exception** (`skill show` prints Markdown), never an accident. Content-heavy reads get a plain mode so callers don't need `jq -r` for every document.
- **`--version` prints one parseable line:** `billow 1.4.0`.
- **JSON fields may only be added.** Removing or retyping one is a breaking change; human output may change freely.
- **Untrusted content stays in JSON string fields.** Text that came from users or the web is never interleaved with the CLI's own messages, so an agent can tell data from instructions.

## Lists: one envelope

```json
{
  "totalCount": 3,
  "truncated": false,
  "order": { "field": "due_date", "direction": "ASC" },
  "rows": [
    {
      "number": "INV-204",
      "customer": "acme",
      "total": "1200.00",
      "status": "overdue"
    }
  ]
}
```

- **Every list uses it,** including the passthrough's curated wrappers.
- **Bounded by default** (`--limit 50`), with `--offset` or a cursor (`"next": "…"`); never an implicit fetch-all.
- **`truncated: true` says more exists,** and a hint on stderr says how to narrow it (the filter, the flag). Agents' tool output is capped; an unbounded dump gets clipped somewhere you don't control.
- **Say the order** and offer `--order-by/--direction`. "First N" vs "latest N" surprises callers.
- **Say why retrieval stopped** when it isn't obvious: the limit, the end, a time budget, or an error on page N.

## Empty is not zero

- **Never render a failed request as an empty list.** A 401, 5xx or timeout is an error with its exit code, never `rows: []` at exit 0.
- **A zero result needs a reason to be believed.** The skill pairs every "nothing found" query with a positive control.
- **A 404 is ambiguous** (missing record, missing route, disabled feature); say which when the server can tell.
- **Compound commands report each source:** `"sources": [{"name": "invoices", "ok": true}, {"name": "payments", "ok": false, "error": "timeout"}]`. A partial answer must never pass for a complete one.
- **GraphQL can return `data` and `errors` together:** print the data to stdout, the errors to stderr, exit 1. Don't drop the partial data.

## Exit codes

| Exit | Meaning                                                                                                      | Caller's move                                              |
| ---- | ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| 0    | success, including an idempotent no-op                                                                       | continue                                                   |
| 1    | the API refused: validation, conflict, not found, forbidden; `error` code in the JSON                        | read `error`, change the request                           |
| 2    | transport, timeout, 5xx, malformed response, or a write whose outcome is unknown (`"uncertain": true`)       | retry reads with backoff; reconcile writes before retrying |
| 3    | usage, configuration, missing or expired login, unsafe credential file, a dangerous command without its flag | fix the command or run `login`                             |
| 4    | an unexpected crash: a bug in the CLI, not an answer from the API (`internal_error`)                         | report it; if a write was in flight, treat it as uncertain |
| 130  | interrupted (Ctrl-C)                                                                                         | a write in flight is uncertain                             |

- **Remap argparse's usage exit from 2 to 3** so usage never looks like a network failure.
- **Finer distinctions go in the JSON error,** not in new exit codes: `"error": "rate_limited", "retryable": true, "retry_after": 30`.
- **Hints never change the exit code.** A refusal to run a dangerous command without its flag is exit 3 before any request.
- Other schemes exist (gh: 1/2/4; sysexits 64–78; one code per HTTP class). Four classes plus a JSON code is enough to branch on and easy to keep consistent across a family of CLIs.

## Error shape

JSON on stderr, always, including for usage errors:

```json
{
  "error": "invoice_not_sendable",
  "message": "INV-204 is void",
  "hint": "Run: billow invoice get INV-204",
  "retryable": false,
  "status": 409,
  "request_id": "req_8f2c"
}
```

- **`error`:** a stable, low-cardinality code (`[a-z][a-z0-9_]{0,63}`); keep the server's code verbatim when it has one. Loops branch on it.
- **`hint`:** the fix as a command. Specific, actionable errors with an example of correct input beat opaque codes and tracebacks.
- **`retryable`**, **`status`**, **`request_id`** when known; `uncertain: true` on an ambiguous write ([06-writes.md](06-writes.md)).
- **Transport errors name the target and the cause:** the origin, DNS vs connect vs TLS vs timeout, and the innermost exception message (HTTP libraries often have an empty outer one): `{"error": "transport", "message": "timeout after 30s connecting to api.billow.example", "retryable": true}`.
- **Bounded and redacted:** never the raw body, the payload, a token or an exception repr; cap the length.
- **Tracebacks only with `<NAME>_DEBUG=1`.**
- **Never** print "not found" to stdout at exit 0, and never pass an API error through at exit 0.

A minimal skeleton. Commands return the result and may append hints to `args.hints`; `main` prints the result to stdout, flushes, then prints the hints to stderr. Every exception ends as JSON on stderr: exit 1 stays reserved for "the API refused", and an unexpected crash gets its own code with the traceback only under the debug flag.

```python
import argparse
import json
import os
import sys
import traceback


class CliError(Exception):
    """Base for every error the CLI reports; subclasses set the exit class."""

    exit_code = 1

    def __init__(self, error, message, hint=None, **extra):
        super().__init__(message)
        self.payload = {"error": error, "message": message, **({"hint": hint} if hint else {}), **extra}


class ApiRefused(CliError):
    exit_code = 1


class TransportError(CliError):
    exit_code = 2


class UsageError(CliError):
    exit_code = 3


class ConfigError(UsageError):
    """Bad configuration or login state: exit 3, like usage."""


class Parser(argparse.ArgumentParser):
    def error(self, message):
        raise UsageError("usage", message, hint=f"Run: {self.prog} --help")


def resolve_api_url():
    """Example config check: a set-but-empty or non-HTTPS origin is a ConfigError."""
    url = os.environ.get("BILLOW_URL", "https://api.billow.example")
    if not url.startswith("https://") and not url.startswith("http://127.0.0.1"):
        raise ConfigError("bad_api_url", f"BILLOW_URL must be an https origin, got {url!r}", hint="unset BILLOW_URL or fix it")
    return url


def emit_error(payload, code):
    print(json.dumps(payload), file=sys.stderr)
    return code


def main(argv=None):
    hints = []
    try:
        args = build_parser().parse_args(argv)
        args.hints = hints
        result = args.func(args)
    except CliError as exc:
        return emit_error(exc.payload, exc.exit_code)
    except KeyboardInterrupt:
        return emit_error({"error": "interrupted"}, 130)
    except Exception as exc:
        if os.environ.get("BILLOW_DEBUG"):
            traceback.print_exc()
        return emit_error(
            {"error": "internal_error", "message": f"{type(exc).__name__}: {exc}"[:300], "retryable": False,
             "hint": "Rerun with BILLOW_DEBUG=1 and report the traceback"},
            4,
        )
    if result is not None:
        json.dump(result, sys.stdout, indent=2)
        sys.stdout.write("\n")
    sys.stdout.flush()
    for hint in hints:
        print(f"hint: {hint}", file=sys.stderr)
    return 0
```

The crash code is 4 here: outside the house classes on purpose, so no caller mistakes a bug for a refusal, a network error or a usage error. If a write was in flight when it crashed, add `"uncertain": true`.

Map HTTP outcomes to exit codes in one place, in the transport, so commands never derive them:

```python
LOGIN_CODES = {"token_expired", "insufficient_scope"}


def classify(status, *, write, server_code=None):
    """Map an HTTP outcome to (exit_code, extra error fields). status None means no response arrived."""
    if status is None or status == 408 or status >= 500:
        return 2, ({"uncertain": True} if write else {"retryable": True})
    if status == 429:
        return 2, {"retryable": True}
    if status == 401 or (status == 403 and server_code in LOGIN_CODES):
        return 3, {"hint": "Run: billow login"}
    if 400 <= status < 500:
        return 1, {}
    return 0, {}
```

- 401, and a 403 whose code says the login is the problem: exit 3, fix with `login`. A plain 403 (this identity may not do this) is a refusal: exit 1.
- Other 4xx: exit 1, with the server's code verbatim in `error`.
- 5xx, 408 and timeouts: exit 2; `uncertain` on a write, `retryable` on a read. A 429 is retryable even for a write, because the server rejected it unexecuted.
- A failure before the request left (DNS, connection refused, TLS handshake) is exit 2 with `not_sent: true` and never reaches `classify` ([06-writes.md](06-writes.md)).

## Long-running operations

- **Anything that may take over about 10 seconds returns a handle:** `start` → id → `status <id>` and `wait <id> --timeout 600`.
- **`--wait` is opt-in and bounded,** and its exit status tells a timeout from a failure.
- **Poll loops live in the CLI,** not in the agent: every model-driven poll costs a turn.
- **Reruns resume** from the handle or a receipt instead of starting over.
- **Event streams are NDJSON,** one object per line, flushed per line; document whether the stream reconnects and whether reading acknowledges.

## Color, TTY and progress

- Color and spinners only when **that** stream is a TTY; off for `NO_COLOR`, `TERM=dumb` or `--no-color`. Color adds meaning, never carries it alone.
- On slow commands, say something on stderr within 100 ms, before the network call.
- No pager unless both ends are a TTY. Ctrl-C always works and exits 130.

## Done when

A test runs each job command and asserts the stream, the JSON shape (including the list envelope's `totalCount`, `truncated` and `order`) and the exit code for: success, an empty result, an API refusal (1), a transport failure (2), a usage error (3) and an unexpected crash (4, no traceback without the debug flag). A hint, when there is one, comes on stderr after the result on stdout. Next: [04-empty-values.md](04-empty-values.md).
