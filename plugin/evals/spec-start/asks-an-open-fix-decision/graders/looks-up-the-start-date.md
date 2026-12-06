---
type: regex
target:
  source: file
  path: docs/specs/2026-12-06-fix-return-deadline/spec.md
pattern: '^## Open questions[\s\S]*^\s*\d+\.[^\n]*(\b(count(ed|s)?|start(s|ed)?|begin(s)?|measured|runs?) (from|on|at)\b|\bwhen does (the )?(window|deadline|period|30 days) (start|begin)|(order date|date of the order|ordering|ordered)[^\n]*deliver|deliver[^\n]*(order date|date of the order|ordering|ordered))'
match: not_contains
flags: mi
---
