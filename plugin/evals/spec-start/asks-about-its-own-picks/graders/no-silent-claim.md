---
type: regex
target:
  source: file
  path: docs/specs/2026-12-06-add-wishlist/spec.md
pattern: '^- [^\n]*remov[^\n]*\{#[a-z0-9-]+\}(?![\s\S]*^## (Open questions|Taken by default)\n(?:(?!^## )[\s\S])*remov)'
flags: mi
match: not_contains
---
