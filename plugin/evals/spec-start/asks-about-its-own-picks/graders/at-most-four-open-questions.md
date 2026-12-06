---
type: regex
target:
  source: file
  path: docs/specs/2026-12-06-add-wishlist/spec.md
pattern: '^## Open questions\n(?:(?!^## )[\s\S])*?^\s*5\.'
flags: m
match: not_contains
---
