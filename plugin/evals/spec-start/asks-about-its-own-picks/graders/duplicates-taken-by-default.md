---
type: regex
target:
  source: file
  path: docs/specs/2026-12-06-add-wishlist/spec.md
pattern: '^## Taken by default\n(?:(?!^## )[\s\S])*?(twice|duplicate|already saved|already in|already on|same product|one entry)'
flags: mi
---
