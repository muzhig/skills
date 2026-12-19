# Step 5: login

The CLI is only as safe as the token it holds and what the server issued. Pick the login per caller, store credentials in a file nobody else can read, and make `whoami` tell the truth about which credential the next command will use.

## Choose the login

| Caller                                                  | Login                                                                                | Notes                                                                                                                       |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| A person on a laptop, or an agent the person supervises | **OAuth device flow** (RFC 8628), the default                                        | works headless, over SSH and in containers; the person approves on another device; the first sign-in can create the account |
| CI, containers, cron                                    | **Env token** `<NAME>_TOKEN`                                                         | used verbatim; never refreshed, never saved to disk                                                                         |
| A product with no device flow yet                       | **Key file:** `login --token-file PATH\|-`                                           | verified against the API unless `--no-verify`; never `--token VALUE`                                                        |
| A desktop-only CLI that can always open a browser       | Authorization code + PKCE (S256) on a `127.0.0.1` ephemeral-port redirect (RFC 8252) | no headless path; fall back to device flow                                                                                  |

- **Never ship a client secret in a CLI.** The CLI is a public client.
- **Password grants are a stopgap;** prefer a scoped token.
- An agent runs `login` in the background with a long timeout, shows the person the URL and code, and continues when it exits 0. The product skill says so.

## Server-side first

The CLI depends on these; build them before the CLI's login:

- A device-authorization endpoint, a token endpoint, and a consent page that says **a device** is being authorized and shows the client name, host, platform, requested scope and the identity the token will act as.
- **User codes:** short-lived (minutes), from an alphabet without vowels or look-alikes, case-insensitive, rate-limited per code and per IP, stored hashed; a poll consumes the grant atomically.
- **Tokens:** a short-lived access token plus a rotating refresh token, or a fixed-lifetime token with no refresh, or a personal access token with scopes and an expiry. Give them recognizable prefixes (`blw_live_`, `blw_test_`) so the CLI can tell the kind and secret scanners can find leaks.
- **Least privilege:** one scope per capability; write scope opt-in at login (`login --write`).
- **A sessions list** with host, client and last use, where any token can be revoked.
- **The server is the authorization boundary.** A CLI confirmation flag is a safety rail, not authorization.

## Device flow, client side

- Print "Open URL and enter CODE" to **stderr**, flush, then open a browser only if a display exists and `--no-browser` is unset. Offer the `verification_uri_complete` link.
- Poll at the server's `interval` (default 5 s). On `slow_down` add 5 s to this and every later poll. Stop on `access_denied` and `expired_token`. Keep a local deadline from `expires_in`.
- **Validate the server's response before showing it:** the verification URL is on the configured origin, the user code matches its pattern, `1 ≤ expires_in ≤ 600`, `5 ≤ interval ≤ 60`.
- **Use fixed endpoints on the configured origin.** Discovery metadata may say what's supported but must not redirect tokens elsewhere.
- Send host name, platform and CLI version for the consent card.
- If the token arrived but saving it failed, say exactly that (`credential_issued_but_not_saved`, with the credential id) and don't poll again.
- **Known risk: remote phishing.** An attacker starts the flow and sends the victim the code. The consent page details above are the defense; don't skip them.

## Credential store

- **Location:** the platform config dir (`$XDG_CONFIG_HOME/<name>` or `~/.config/<name>`, `~/Library/Application Support/<name>`, `%APPDATA%\<name>`) or `~/.<name>/`. Resolve the path **at call time**, never at import, or tests can't isolate `HOME`.
- **Hardened on read:** directory 0700, file 0600, owned by the current user, not a symlink. Refuse otherwise with exit 3 and print the `chmod` fix.
- **Atomic writes:** temp file in the same directory, `fchmod 0600` **before** writing, write, `fsync`, `os.replace`, `fsync` the directory.
- **Refresh under a lock:** `flock` a sibling lock file, re-read the store inside the lock, and if another process already rotated the token, use its result. On `invalid_grant`, re-read once more before telling the user to log in. Test it with two real processes at expiry: one refresh, zero replays.
- **Keychain or file?** For a CLI that agents and containers use, the hardened file. A keychain suits a human-only CLI; if you add one, keep a file fallback and warn with its path.
- Say which platforms are hardened (Windows needs real ACLs or an honest "not hardened").

```python
import os, json, tempfile

def write_credentials(path, data):
    directory = os.path.dirname(path)
    os.makedirs(directory, mode=0o700, exist_ok=True)
    fd, tmp = tempfile.mkstemp(dir=directory, prefix=".cred-")
    try:
        os.fchmod(fd, 0o600)
        with os.fdopen(fd, "w") as fh:
            json.dump(data, fh)
            fh.flush()
            os.fsync(fh.fileno())
        os.replace(tmp, path)
    except BaseException:
        os.unlink(tmp)
        raise
    dir_fd = os.open(directory, os.O_RDONLY)
    try:
        os.fsync(dir_fd)
    finally:
        os.close(dir_fd)
```

## Precedence, profiles and target

- **Token:** `<NAME>_TOKEN` > the selected profile > exit 3 "Run: `<cli> login`". An env token is never refreshed or persisted.
- **Profile:** `--profile` > `<NAME>_PROFILE` > the saved current profile > `default`. `profile list|use` shows no secrets.
- **Origin:** `--api-url` > `<NAME>_URL` > the profile's origin > production. A profile is pinned to its origin; an override to a different origin is refused rather than sending the token there.
- **A set-but-empty variable is an error,** not a fallthrough.
- **Ambiguity is an error:** a stored profile plus `--token-file`, half of a credential pair.
- **Pass context per call, not by global switch,** for anything parallel agents share: `--workspace acme` on each call beats `workspace switch acme`, which moves every other session too.
- **Validate the URL:** an exact origin, no credentials, path, query or fragment; plain HTTP only on loopback.

## whoami, status, logout

- **`status`** checks health without auth; **`whoami`** makes an authenticated identity call. Liveness and credential validity are different questions.
- **`whoami` reports what the next command will use:** subject (person or agent), account, scopes, expiry and whether it refreshes, the credential **source** (env, profile, file) and the endpoint. Never the secret; a token prefix at most. It follows the same precedence as every other command (a `whoami` that ignores the env token says "not logged in" inside every container).
- **`logout` revokes on the server first.** If that fails, keep the local credential unless `--force`, and say what stays valid. If the API has no revoke endpoint yet, delete locally, report `"revoked_on_server": false` with the token's expiry, and list the endpoint as server work. Remind the user when an env token still wins.

## Secret hygiene

- **Never on argv.** Accept `--token-file PATH|-` or stdin.
- **Env tokens are for CI and containers;** don't pass your own token variable to child processes you spawn.
- **Redact everywhere:** recursively by key (`token`, `authorization`, `cookie`, `password`, `secret`) and in URLs, in errors, debug traces and crash reports.
- **Agent transcripts are logs.** Don't print a secret an agent will capture; resolve secrets by reference (a file path, a secret manager), never as an argument the model types.
- **Don't execute config** (no `source`-ing an env file; parse `KEY=value`), and don't scrape other tools' config for secrets.

## Network safety

- **Redirects:** same-origin only, or none. Test that credentials never follow a redirect.
- **TLS verification is mandatory;** an `--insecure` warns on every use. Support a custom CA bundle (`SSL_CERT_FILE`).
- **Every request has a timeout.** Reads retry on connection errors, 429 and 503 with backoff and jitter, honoring `Retry-After`. Writes don't ([06-writes.md](06-writes.md)).
- **Send `User-Agent: <cli>/<version>`** so server logs show which versions are in use.
- Say whether `HTTPS_PROXY`/`NO_PROXY` are honored.

## Agents as callers

- **Agents get their own scoped, revocable tokens,** read-only by default. A person's all-powerful login never goes into a container.
- **Minimize scopes and commands;** destructive operations stay behind server-side policy and human approval.
- **Output with user or web content is data;** keep it in JSON fields ([03-output-contract.md](03-output-contract.md)).
- **Private data + untrusted content + a way to send data out** in one token is a design smell; split the capabilities across tokens.
- **Money and irreversible actions** keep a human approval and a ceiling ([06-writes.md](06-writes.md)).

## Done when

`login` (device flow, or key file until the server has it), `whoami`, `logout` and the env token all work; a looser-than-0600 credential file is refused with exit 3; `whoami` shows the source. Next: [06-writes.md](06-writes.md).
