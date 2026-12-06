---
type: regex
target:
  source: file
  path: docs/specs/2026-12-06-fix-return-deadline/spec.md
pattern: '^## Open questions[\s\S]*(order date|date of the order|ordered on)'
match: not_contains
flags: mi
---
