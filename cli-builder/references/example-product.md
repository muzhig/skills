# Example product: Billow

A made-up invoicing SaaS. The references use it whenever a rule needs a concrete case. Replace it with the user's product; never ship Billow names in their CLI.

- **API:** REST at `https://api.billow.example/v1`, OpenAPI at `/v1/openapi.json`, bearer tokens.
- **Resources:** `customers`, `invoices` (states `draft → sent → paid | void`, plus a `disputed` flag), `reminders` (an email to a customer about an invoice; `draft → sent`, a draft has a review URL), `payments`.
- **CLI:** `billow`, Python package `billow-cli`, env token `BILLOW_TOKEN`, config dir `~/.config/billow/`.

## The first job

> A bookkeeper, or their agent, finds a customer's overdue invoices and sends one reminder for each, without double-sending.

```text
Job:       Remind a customer about overdue invoices, once each.
Commands:  billow invoice list --customer acme --status overdue
           billow reminder send --invoice INV-204 --idempotency-key <uuid>
Evidence:  `billow reminder list --invoice INV-204` shows exactly one new reminder,
           and the send printed {"id": "rem_…", "status": "queued"} at exit 0.
Failure:   An expired token gives exit 3 with "Run: billow login", not an empty list.
Negative:  `--customer acme --status overdue` on a customer with none returns
           {"totalCount": 0, "truncated": false, "rows": []} at exit 0, and a
           known overdue customer (positive control) returns rows.
```

## A second job: chase the right invoice, with a draft first

> "Which of Acme's overdue invoices can I chase? Draft a reminder for the oldest one."

Three stages, each a release of its own: **read** (which invoice), **prepare** (a draft with a review link, nobody gets an email), **act** (send only the approved draft).

The test account that makes this job honest:

| Invoice | Customer | Days overdue | Situation                                   |
| ------- | -------- | -----------: | ------------------------------------------- |
| INV-40  | Globex   |           61 | eligible, but outside the requested scope   |
| INV-41  | Acme     |           45 | disputed: the dashboard hides "Remind"      |
| INV-42  | Acme     |           30 | eligible: the expected answer               |
| INV-43  | Acme     |           12 | paid since the list was fetched             |

The service, not the CLI, decides eligibility and returns it on each row (`"can_remind": false, "reason": "disputed"`), so the agent gets the same rule the dashboard uses. It still rechecks at write time: a draft for INV-43 after the payment lands is refused with exit 1 and `invoice_paid`.

```text
billow invoice list --customer acme --status overdue --order oldest
billow reminder draft --invoice INV-42 --body-file reminder.txt   # prints the draft id and review URL
billow reminder list --invoice INV-42                             # finds the draft when the response was lost
billow reminder send --draft REM-7 --idempotency-key <uuid>       # only after the user approved REM-7
```

## Its command tree after step 2

```text
billow login | logout | whoami | status
billow customer list | get
billow invoice list | get
billow reminder list | get | draft | send   # draft: reversible; send: idempotent with a key
billow receipt list --pending        # write keys whose outcome is unknown
billow receipt retry <key>           # replay from the receipt, only before replay_until
billow api get|post|patch|delete <path>   # passthrough, writes need --apply
billow schema --grep <word>          # search the live OpenAPI
billow skill show | path | install
```

## Its write classes (step 6)

| Command                             | Class                          | Why                                                                 |
| ----------------------------------- | ------------------------------ | ------------------------------------------------------------------- |
| `reminder draft`                    | neither, but reversible        | no email leaves; a lost response is found with `reminder list`      |
| `reminder send --idempotency-key K` | idempotent with a key          | the API dedupes on the key for 24 h                                 |
| `invoice void --expected-version N` | idempotent with a precondition | the second call finds the version moved and refuses                 |
| `payment record`                    | neither                        | the API has no key; one attempt, then reconcile with `payment list` |
