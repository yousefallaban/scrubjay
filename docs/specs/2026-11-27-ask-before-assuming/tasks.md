---
spec: 2026-11-27-ask-before-assuming
---
- [ ] T1 Questions with options, and own picks stay open: a baseline run of a clear request without the skill; cases first, the grilling graders to the options form and spec-start/asks-about-its-own-picks; then grilling steps 2 and 4 with the question tool line, its verification and red flags, and the Open questions form in docs-conventions -> practice/grilling#rounds, practice/grilling#asks-what-it-would-assume
  redo: D14 D15, ask only a real choice, defaults in words under Taken by default, Not doing the same, shorter description; the form in docs-conventions
- [ ] T2 spec-start drafts first and asks its picks before the go, and a fix asks only what its request leaves open: cases first, the own-picks case on spec-start's side and spec-start/asks-an-open-fix-decision; then spec-start's grilling step, the red flag that allowed "nothing to ask" and its fallback -> spec/start#grills, spec/start#fast-path
  redo: D14, own-picks graders to a limit and named defaults; spec-start step 6 and its red flag
- [x] T3 spec-plan sends a user-facing decision back to spec.md: case first, spec-plan/returns-a-decision-to-the-spec; then step 4 and a red flag -> spec/plan#returns-what-to-spec
- [x] T4 spec-build stops and asks on a case the spec does not cover: case first, spec-build/asks-an-uncovered-decision; then the stop, loading grilling, and a red flag -> spec/build#asks-uncovered-decision
- [x] T5 docs-map loads grilling for its questions: case first, docs-map/asks-only-what-the-code-cannot-answer; then step 6 and the description -> docs/map#questions-follow-grilling
- [x] T6 Version 0.7.0, both READMEs, a by-hand clear request on scrubjay-example with Claude Code and Codex -> check: both manifests agree at 0.7.0, `sh checks/run.sh` exits 0, and dogfood.md has a row per agent
- [ ] T7 Run the five new and two changed cases once each in the eval runner on the default model, with no baseline arm, one case at a time -> check: every case passes
  redo: run the own-picks and complete-request cases once each
