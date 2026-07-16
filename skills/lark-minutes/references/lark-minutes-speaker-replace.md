# lark-minutes +speaker-replace

Replace transcript speaker mapping.

## Required inputs

- `minute_token`
- `from_speaker_id` (source speaker id in transcript)
- `to_open_id` (target Lark user open_id)

## Flow

1. Read minute speaker list and find exact `speaker_id`.
2. Resolve target user to `open_id`.
3. Execute replacement.

## Command

```bash
lark-cli minutes +speaker-replace --minute-token <token> --from-speaker-id <speaker_id> --to-open-id <open_id>
```

Do not use display name in place of `speaker_id`.
