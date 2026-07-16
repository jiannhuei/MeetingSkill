# lark-minutes +upload

Generate a minute from an uploaded cloud file token.

## End-to-end flow

1. Upload local media and get `file_token`.
2. Call `minutes +upload` with that token.
3. If user needs transcript/summary/todo/chapter, call `minutes +detail` with returned `minute_token`.

## Commands

```bash
# generate minute
lark-cli minutes +upload --file-token <file_token>

# then read products
lark-cli minutes +detail --minute-tokens <minute_token> --wait-ready --summary --todo --chapter --keyword --transcript
```

## Limits

- Supported common audio/video formats
- Max duration: 6 hours
- Max file size: 6 GB

`+upload` only creates the minute link/token. Product extraction is handled by `+detail`.
