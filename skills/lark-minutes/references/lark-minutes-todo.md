# lark-minutes +todo

Manage minute AI todos.

## Operations

- `add`
- `update`
- `delete`

## Commands

```bash
# add
lark-cli minutes +todo --minute-token <token> --operation add --content "<todo text>"

# update
lark-cli minutes +todo --minute-token <token> --operation update --todo-id <todo_id> --content "<new text>" --is-done true

# delete
lark-cli minutes +todo --minute-token <token> --operation delete --todo-id <todo_id>
```

## Guidance

- Fetch todos first to get stable `todo_id` values.
- This is minute-scoped todo management, not a global task list.
