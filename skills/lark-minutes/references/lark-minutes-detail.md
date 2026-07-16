# lark-minutes +detail

Get minute details and AI products.

## Command

```bash
lark-cli minutes +detail --minute-tokens <token> --summary --todo --chapter --keyword --transcript
```

## Product flags

- `--summary`
- `--todo`
- `--chapter`
- `--keyword`
- `--transcript`

Without product flags, only basic minute metadata is returned.

## Guidance

- Use transcript output for independent summary and key-point extraction.
- Use returned todo ids before update/delete operations.
