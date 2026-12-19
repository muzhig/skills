# Step 4: omitted vs blank vs zero

"Not given", "given as empty", "null", `false` and `0` are five different requests. One layer tests `is not None`, the next tests truthiness, and `""` or `0` falls between them. Field notes from one product: a single class of bug showed up eight times across six layers: a record created with no parent at exit 0, a filter matching 4 rows that returned 27, a raw 500, a wrong `offset=0` slice.

## Rules

- **Carry the five states separately from argv to the database.** "Omitted" must not share a value with JSON `null`, or a clear flag that sends `null` gets dropped as if it were omitted and the clear "succeeds" without clearing. In argparse, use `default=argparse.SUPPRESS` so an omitted flag never appears on the namespace; a clear flag stores `None`, which serializes as `null`. Build the body from the keys that are present, never by filtering on `is not None`. Never `default=""`.

  ```python
  group = parser.add_mutually_exclusive_group()
  group.add_argument("--due-date", default=argparse.SUPPRESS)
  group.add_argument("--clear-due-date", dest="due_date", action="store_const", const=None, default=argparse.SUPPRESS)

  def request_body(args, writable):
      given = vars(args)
      return {field: given[field] for field in writable if field in given}
  ```

  `update INV-1` sends `{}`, `--clear-due-date` sends `{"due_date": null}`, `--due-date ""` is rejected with exit 3 before any request (validate blanks in the CLI too, so the server guard is not the only one), and `--due-date 2027-01-31` sends the date.

- **Decide per field what each state means,** and write it next to the field.
- **Exact-match filters reject a blank** with a validation error. A blank must never widen a query (`--customer ""` must not list every customer's invoices).
- **Search predicates treat a blank as "no search"** only if documented.
- **An empty selector never detaches or clears.** To clear a field, give an explicit form: `--clear-due-date` or `--due-date none`.
- **Fail with a typed validation error** (exit 1 or 3, `"error": "validation_error"`), never a 500.
- **Put the guard in the shared service,** not only in the CLI, so the web app, the CLI and any MCP adapter all get it.
- **Derive a flag once** (`has_filter = args.customer is not None`) and test the derivation, not only the branches. Tests that pass the derived flag in directly miss the bug.

## The test matrix

Parametrize over omitted, explicit null (for clearable fields), `""` and a value (plus `0` and `False` for numeric and boolean fields) for every filter and every writable field the job touches, and assert on what reaches the fake server, not only on the CLI's output. Omitted and null are separate cases with separate wire assertions:

```python
ABSENT = object()

CASES = [
    ([], ABSENT),
    (["--clear-due-date"], None),
    (["--due-date", ""], "rejected"),
    (["--due-date", "2027-01-31"], "2027-01-31"),
]

@pytest.mark.parametrize("flags,expected", CASES)
def test_due_date_on_the_wire(flags, expected, run_cli, fake_api):
    result = run_cli(["invoice", "update", "INV-1", "--memo", "x", *flags])
    if expected == "rejected":
        assert result.exit_code == 3 and fake_api.requests == []
        return
    body = fake_api.requests[-1].json
    if expected is ABSENT:
        assert "due_date" not in body
    else:
        assert "due_date" in body and body["due_date"] == expected
```

For a field the server accepts `""` on, replace "rejected" with the stored value. If the product has a second client (an MCP server, an SDK), run the same matrix through it.

## Done when

The matrix runs for each filter and field in the job card's commands and every case behaves as documented. Next: [05-login.md](05-login.md).
