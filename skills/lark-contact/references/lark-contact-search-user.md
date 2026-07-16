# lark-contact +search-user

Search users by name or email.

## Command

```bash
lark-cli contact +search-user --query "<name_or_email>"
```

## Tips

- If multiple users match, confirm with email or department before proceeding.
- Use the selected `open_id` for downstream actions.

## Common pattern

1. Search user
2. Pick exact record
3. Call `+get-user` if you need full profile details
