# Wiki token routing

A URL like `/wiki/<token>` uses a wiki node token, which may differ from the underlying object token.

## Recommended

Use `drive +inspect` first to resolve canonical object token and type.

## Manual fallback

Call wiki node API and read:

- `node.obj_type`
- `node.obj_token`
- `node.node_token`
- `node.space_id`

## Routing map

- `docx` / `doc`: document content tools
- `sheet`: spreadsheet tools
- `bitable`: base tools
- `slides`: slides tools
- `file`: drive/file tools
- `mindnote`: drive + wiki node operations

For wiki hierarchy/member operations, use wiki node token, not underlying object token.
