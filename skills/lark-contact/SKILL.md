---
name: lark-contact
version: 1.0.0
description: "Lark/Feishu contact lookup: resolve a person name or email to open_id, and reverse lookup user profile info by open_id."
metadata:
  requires:
    bins: ["lark-cli"]
---

# lark-contact

Use this skill for contact resolution in Lark/Feishu.

## When to use

- Resolve `name` or `email` to `open_id`
- Resolve `open_id` to basic profile information
- Prepare user identity before other operations (message, calendar, speaker mapping)

## Out of scope

- Department tree traversal
- Listing all users by department
- Full org chart exploration

Use native OpenAPI for those org-level tasks.

## Common flow

1. Search by name or email to find the target user.
2. Confirm the correct user by email/department if multiple matches exist.
3. Use `open_id` in downstream commands.

## Shortcuts

- See [references/lark-contact-search-user.md](references/lark-contact-search-user.md)
- See [references/lark-contact-get-user.md](references/lark-contact-get-user.md)
