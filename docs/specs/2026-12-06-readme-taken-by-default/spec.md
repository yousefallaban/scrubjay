---
id: 2026-12-06-readme-taken-by-default
kind: fix
status: building
summary: "The pack README says spec-start asks only the real choices a request leaves open and lists the rest under Taken by default"
request: "Yousef, on 2026-12-06, after the 0.7.0 canon sync showed that the pack README still described spec-start before D14: Yes, open it"
---
# Say that only real choices are asked

## Why
Step 3 of the pack README says the agent asks every decision the sentence left open. Since D14 of ask-before-assuming, spec-start asks only a real choice and lists a decision with one sensible answer in words under Taken by default. A reader expecting a question for every gap is surprised by the list, and the README is the first page a new user reads.

## What changes
No behavior change.

## Not doing
Changing any skill; the root README, whose spec-start row still holds; a version bump (D1).
