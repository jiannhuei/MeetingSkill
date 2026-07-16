---
name: lark-minutes
version: 1.0.0
description: "Lark Minutes: search minutes, read products (summary/todo/chapter/keywords/transcript), upload media, replace speakers/words, and update minute metadata."
metadata:
  requires:
    bins: ["lark-cli"]
  cliHelp: "lark-cli minutes --help"
---

# lark-minutes

Read `../lark-shared/SKILL.md` before using this skill.

## Identity

Use `--as user` by default for minutes operations.

## Core use cases

- Search minutes by keyword, owner, participant, or time window
- Get minute details and AI products
- Extract transcript and do independent analysis
- Replace transcript speaker mapping
- Replace transcript keywords in batch
- Edit minute AI summary and minute AI todos
- Upload media file token to generate a minute
- Download minute media

## Important routing rules

- If user asks for actions inside a minute (minute todo/summary/speaker/transcript), stay in this skill.
- Do not route minute AI todos to generic task tools.
- If user only has a meeting id, retrieve minute token first via meeting tools, then continue here.

## Common commands

```bash
# Search minutes
lark-cli minutes +search --query "<keywords>" --format json

# Get minute products
lark-cli minutes +detail --minute-tokens <token> --summary --todo --chapter --keyword --transcript

# Replace speaker (requires speaker_id and target user open_id)
lark-cli minutes +speaker-replace --minute-token <token> --from-speaker-id <speaker_id> --to-open-id <open_id>

# Edit minute AI todo
lark-cli minutes +todo --minute-token <token> --operation add --content "Follow up with client"

# Replace minute AI summary
lark-cli minutes +summary --minute-token <token> --content "<new summary>"

# Generate minute from uploaded file token
lark-cli minutes +upload --file-token <file_token>
```

## Behavior rules

- `+detail` returns only basic fields unless product flags are provided.
- For user requests like "summarize" or "key points", prioritize transcript-based analysis instead of copying existing AI summary.
- For speaker replacement, always fetch and confirm `speaker_id` before update.

## References

- [references/lark-minutes-search.md](references/lark-minutes-search.md)
- [references/lark-minutes-detail.md](references/lark-minutes-detail.md)
- [references/lark-minutes-upload.md](references/lark-minutes-upload.md)
- [references/lark-minutes-download.md](references/lark-minutes-download.md)
- [references/lark-minutes-speaker-replace.md](references/lark-minutes-speaker-replace.md)
- [references/lark-minutes-summary.md](references/lark-minutes-summary.md)
- [references/lark-minutes-todo.md](references/lark-minutes-todo.md)
- [references/lark-minutes-update.md](references/lark-minutes-update.md)
