# Design review checklist

Run it before calling a CLI done, and to audit an existing one. For each item, write **pass**, **fail** (with the fix), **deferred** (allowed only when the user ruled it out, such as publishing; write what remains) or **n/a / deviation** (with the reason). Report the filled list to the user. "Probably" is a fail: check by running the command.

1. **One real job is written down** with its commands, expected evidence, one failure, and a negative control paired with a positive one. ([01](01-job-card.md))
2. **Caller, kind, entry point and runtime owner are chosen:** product CLI, repo tool, wrapper or session tool; who installs and updates it. ([01](01-job-card.md))
3. **Commands are `<noun> <verb>` with consistent verbs;** the job's verbs exist; one bounded passthrough (or a written reason for none) has schema search and refuses unflagged writes; help shows a first successful command and works offline. ([02](02-commands.md))
4. **stdout, stderr, exit codes and the error shape are specified and tested:** data only on stdout; JSON errors on stderr with `error`, `message`, `hint`; exit 0/1/2/3 (usage is 3, not argparse's 2), a crash never exits 1 and shows no traceback without the debug flag; lists use the envelope with `truncated`; an incomplete, empty or denied result is distinguishable from success. ([03](03-output-contract.md))
5. **Omitted, null, blank and zero stay distinct;** the matrix is tested on the wire for every filter and writable field in the job, with separate assertions that an omitted field is absent from the request and a cleared one is sent as `null`; a blank never widens a query or clears a field. ([04](04-empty-values.md))
6. **Login and credentials:** the precedence (env token > profile, origin pinned) is documented; `whoami` shows the effective identity, source and target; the credential file is 0600 in a 0700 directory and a looser one is refused; no secret on argv or in output. ([05](05-login.md))
7. **Every write is classified:** safe to repeat, needs a key or precondition, or one attempt plus reconcile; a lost response gives exit 2 with `uncertain: true` after exactly one request, and the error carries the idempotency key, its `replay_until` and a retry command that causes no second side effect; caller-supplied and generated keys both get a receipt with `replay_until` fixed at the first send; the CLI refuses a replay past the deadline, with no documented window, with no receipt, or with a different body, and points to the reconcile read; dangerous routes are listed with their reasons and need a named flag. ([06](06-writes.md))
8. **Mechanical workflow rules live in the tool,** not in prose. **A skill ships with the CLI:** its description carries the trigger words, its body the recipes, write classes, error table and limitations; `skill install` is safe and idempotent; a contract test checks it against the parser. ([06](06-writes.md), [07](07-product-skill.md))
9. **Tests run the installed artifact outside the checkout** with isolated config and no network: help, version, `skill show`, identity, the normal job, and the job's failure. ([08](08-ship.md))
10. **If a second adapter exists** (MCP, SDK), parity is tested on values and denials, not only names. ([09](09-real-usage.md))
11. **Release checks are in CI:** tag on main, tag equals version, artifact contents checked, skill contract test, post-release install from the registry. ([08](08-ship.md))
12. **A usage review is planned** and the skill states known limitations honestly. ([09](09-real-usage.md))

## Common misses

- `whoami` that ignores the env token and says "not logged in" in CI.
- Credential paths computed at import time, so tests write into the real home directory.
- Usage errors at exit 2, colliding with transport failures.
- API errors passed through at exit 0, or "not found" printed to stdout.
- A list with no `truncated` flag, or a failed request rendered as an empty list.
- Ambiguous writes retried by a shared transport.
- Login URLs or banners printed to stdout.
- A skill that names flags the parser doesn't have.
