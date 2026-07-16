---
name: lark-shared
version: 1.0.0
description: "Shared rules for lark-cli authentication, identity, permissions, update notices, and safety gates."
---

# lark-shared

This skill defines common lark-cli operational rules.

## Initial setup

Run once:

```bash
lark-cli config init
```

## Authentication quick reference

- Login by domain:
  - `lark-cli auth login --domain all --no-wait --json`
  - `lark-cli auth login --domain docs --domain drive --no-wait --json`
- Login by scope:
  - `lark-cli auth login --scope "<scope>" --no-wait --json`
- Check status:
  - `lark-cli auth status --json --verify`
- Who am I:
  - `lark-cli whoami`
- Logout local user session:
  - `lark-cli auth logout --json`

## Identity model

- `--as user`: access user-owned resources
- `--as bot`: access app/bot-owned resources

Do not run `auth login` to fix bot scope issues. Bot scopes must be enabled in developer console.

## Permission errors

- If response includes `missing_scopes`, grant those scopes.
- For bot identity, provide `console_url` and ask user to enable scopes in the app console.
- For user identity, re-run auth login with domain or exact scope.

## Split-flow auth for agents

1. Start auth and return URL immediately:
   - `lark-cli auth login --scope "<scope>" --no-wait --json`
2. Share `verification_url` with the user (URL must remain unchanged).
3. After user confirms completion, finish login:
   - `lark-cli auth login --device-code <device_code>`

Do not start `--device-code` polling in the same response turn where URL is first shown.

## Notice handling

If `_notice.update` appears, finish current user task first. Then optionally suggest:

```bash
lark-cli update
```

## JSON contract

- Success: JSON envelope on stdout, exit code 0
- Error: JSON envelope on stderr, non-zero exit code

Use `ok == true` (or exit code 0) as success signal. Do not rely on top-level `code == 0`.

## Safety rules

- Never print secrets in plain text.
- Confirm user intent before write/delete operations.
- Prefer `--dry-run` for dangerous requests.
- Path arguments should use safe relative paths.

## High-risk write gate (exit code 10)

When command returns exit code `10` with confirmation error:

1. Explain action/risk to user.
2. Wait for explicit user approval.
3. Retry same command with `--yes` appended.
4. If user declines, stop.

Never auto-append `--yes` without explicit user consent.
