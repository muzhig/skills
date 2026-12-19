# Step 6: writes

A read that fails can be retried. A write whose response was lost may have succeeded: retrying it can send two emails, record two payments or create two orders. Classify every write, make one attempt, and report the uncertain ones as uncertain.

## Classify every write

| Class                                     | Example                                                                                       | Rule                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Naturally idempotent**                  | set a status to the value it already has; add a domain by name; `apply` a whole desired state | retry freely; a repeat returns 0                               |
| **Idempotent with a key or precondition** | send with `--idempotency-key`; update with `--expected-version`                               | retry with the **same** key or version                         |
| **Neither**                               | record a payment, create an order, send outreach with no key                                  | one attempt; on any ambiguity report `uncertain` and reconcile |

Write the class next to each write verb in the product skill, and in the code, where one operation table can drive the parser, the guard and the skill's write table.

## One attempt, and say when the outcome is unknown

- **Writes make exactly one attempt.** Reads may retry with backoff.
- **A lost response is `uncertain`:** any transport failure after the request may have left (a timeout, a reset, a 408, a 5xx, a refused redirect) on a non-GET returns exit 2 with:

  ```json
  {
    "error": "transport",
    "message": "timeout after 30s",
    "uncertain": true,
    "idempotency_key": "6f1c2a3e-8b1d-4c55-9a7e-2f0b9d4e7a10",
    "receipt": "~/.local/state/billow/receipts/6f1c2a3e-8b1d-4c55-9a7e-2f0b9d4e7a10.json",
    "replay_until": "2027-01-06T09:14:00Z",
    "hint": "Until replay_until, retry with: billow receipt retry 6f1c2a3e-8b1d-4c55-9a7e-2f0b9d4e7a10"
  }
  ```

  `replay_until` comes from the receipt written before the first send (below): the first send time plus the server's documented dedupe window, minus a safety margin. `receipt retry` replays from the receipt, so the deadline, key and body can't drift. When the window is unknown there is no `replay_until` and the hint is the reconcile read. For a write with no key (class "neither"), the hint is the reconcile read too: `Check with: billow payment list --invoice INV-204 before retrying`.

- **Provably not sent is not uncertain.** DNS failure, connection refused or a TLS handshake failure means the request never reached the server: exit 2 with `"not_sent": true`, safe to retry. When in doubt, it is uncertain.
- **Ctrl-C during a write** emits `{"error": "interrupted", "uncertain": true, "idempotency_key": "…"}` (the key whenever there is one) and exits 130.
- **Document the reconcile path** per write: which read shows whether it happened, and "never blindly rerun".
- **Test it:** a fake server that accepts the write and drops the connection; assert exactly one request, exit 2, `uncertain: true`, and the key, receipt and `replay_until` in the error. Then, for **both** a generated key and a caller-supplied one, run these cases and assert the side effect happened exactly once in each:
  1. inside the window, run the retry hint: the server sees the same key twice and dedupes it;
  2. with the clock past `replay_until`, run the same retry: exit 3 `replay_window_expired`, and no write is sent (only the reconcile read, if the CLI does one);
  3. with no documented window: the same refusal;
  4. with the receipt deleted (a new machine, a lost state dir), run `<cli> receipt retry K`: exit 3 `replay_deadline_unknown`, no write;
  5. with the same key and a different body: exit 3 `idempotency_key_reused`, no write.
- **Field note:** a client's internal CLI shared one transport for reads and writes and retried ambiguous writes five times. Another wrapper retried 5xx on POST. A third, run twice with `--confirm`, appended two payments. Don't copy any of them.

## Idempotency keys and preconditions

- **Keys:** one UUID per logical operation, sent on every retry of that operation. The server dedupes for a window (24 h is common) and returns the original result marked as a duplicate. Reusing a key with different parameters is a 409. **A key protects a replay only inside that window;** after it expires, the server treats the same key as new and the write happens again.
- **The key must survive a lost response.** A key that exists only in the success output is gone exactly when it's needed: the response was lost, and rerunning the bare command mints a new key and sends a second email.
- **Every keyed write gets a receipt, whoever chose the key.** Before sending, the CLI writes a 0600 JSON receipt under the state dir (`<NAME>_STATE_DIR`, else `$XDG_STATE_HOME/<name>/receipts/`, else `~/.local/state/<name>/receipts/`) holding the key, its source (`caller` or `generated`), the command, the request body's hash, `"status": "sending"` and **`replay_until`**: the first send time plus the server's documented dedupe window from the operation table, minus a safety margin. After the response it sets `"done"` and the server's id. `replay_until` is written once, at the first send; a retry never extends it.
  - **Caller-supplied** (`--idempotency-key K`, recommended for agents and scripts on anything that emails, charges or creates): if a receipt for `K` exists, this is a replay and follows the replay rule below. If none exists, the CLI first asks the API about `K` when it can look writes up by key, and reports the existing result instead of sending. With no lookup, a key without a receipt is accepted as a **first** send only. The product skill tells callers never to reuse a key across machines or after losing the state dir.
  - **Generated:** the CLI makes the key, writes the receipt, then sends.
  - Every outcome prints the key, the receipt path and `replay_until`: the success JSON, the `uncertain` error and the `interrupted` error. The `hint` holds the exact retry command.
  - `<cli> receipt list --pending` shows writes that never reached `done`, with their `replay_until`, so a new session on the same machine can recover a key the old one lost.
  - In CI and containers, point `<NAME>_STATE_DIR` at storage that outlives the job. Otherwise a replay there has no provable deadline and falls under the replay rule.
- **The replay rule: the CLI enforces the deadline, not the caller.** A replay goes ahead only when a receipt for the key exists, its `replay_until` is in the future, and the request body's hash matches. Anything else is refused before sending, with exit 3 and the reconcile read as the `hint`: the deadline has passed (`replay_window_expired`), the API documents no window, the body differs (`idempotency_key_reused`), or the replay is explicit (`<cli> receipt retry K`) but no receipt exists (`replay_deadline_unknown`). If the API can look a write up by key, the CLI runs that read itself and reports `done` or `not_found` instead of refusing blind. Only after the reconcile read shows the write didn't happen does the caller send it again, as a **new** operation with a new key.
- **Optimistic concurrency:** `get -o file` saves the record with its `updated_at` or version; `apply` sends it back as a precondition; a 409 prints the diff and the re-fetch command. With no saved version, refuse unless `--force`.
- **Read before write:** fetch, print old → new on stderr, and skip a no-op write.
- **An optional precondition is still a precondition.** If the server accepts `If-Match` or `expected_version` but doesn't require it, the CLI sends it by default (read the version first) so the write lands in the "key or precondition" class; a precondition failure on a retry whose target already reached the intended state is a no-op, exit 0, `"changed": false`.
- **State preconditions in the service:** refuse to act on a record already in a terminal state.

## Dry runs and confirmations

- **Define what `--dry-run` touches:** reads only, writes a local file, or sends a request the server validates but doesn't persist. Say which in help.
- **Preview by default for money moves:** `payment record` prints the plan; `--confirm` writes.
- **Scale confirmation with danger:**
  - mild (create one record): none;
  - moderate (a remote delete, a bulk change): confirm on a TTY, `--yes` otherwise, and offer `--dry-run`;
  - severe (a whole account or workspace): require the resource's name, `--confirm=acme`.
- **Non-interactive callers pass the flag;** without it, exit 3 before any request.
- **Name the danger** in the flag and in a registry with the reason for each route (`--yes-really-email-customers`).
- **Watch for implied mass changes:** setting a count from 10 to 1 deletes 9; a revoke keyed by customer stops every agent for that customer. Treat them as severe.
- **Confirmation is not replay safety.** `--yes` doesn't make a write safe to repeat.

## Plans and receipts, for writes that cost money

1. `plan` writes a plan file with a sha256 checksum of its contents.
2. Before acting, validate the checksum, the plan's age, the account, and that the live price or state still matches what was reviewed.
3. Write a "submitting" receipt keyed by the plan hash **before** the mutation.
4. A rerun resumes when the receipt has the server's id; otherwise it refuses and says to check the provider first.
5. Enforce a ceiling (`--max-amount`) and append every action to a 0600 audit log.

## Put the workflow in the tool

When the next step is mechanical, compute it in code instead of asking the agent to remember it:

- a `next` or `status` verb that reads state and prints the exact next commands, with the remedy for every non-OK condition;
- a `done` verb that refuses while required results are missing and names them;
- a first-class "blocked" exit for "can't finish": a plausible fabrication is the worst outcome;
- test the commands the tool prints, not only the state it reads. A printed command that would wipe data is a bug even if no agent runs it.

## Done when

Every write verb in the job has its class, its reconcile path and a test; the lost-response test passes; dangerous routes need their named flag. Next: [07-product-skill.md](07-product-skill.md).
