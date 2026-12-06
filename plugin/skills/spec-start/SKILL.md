---
name: spec-start
description: Start a spec from a sentence, a ticket or commits already made. Creates the spec folder and the branch, sets the kind, feature or fix, settles why and what by drafting the claims and asking every decision they rest on that the request leaves open, with options and a recommended answer, for a feature and for a fix that changes behavior, writes the claims under Add, Change and Remove, offers to map a domain that has no behavior docs, and records the owner's go only when the user reports one. Use when a user describes something to build, change or fix, asks to start or write a spec, runs spec-start, or reports that the owner approved a spec, so the go gets recorded.
---

# spec-start

From an intent to a spec the owner can say go to, with nothing left open that only the owner can answer.

## Process

1. Load docs-conventions and grilling. `references/spec.md` and the claim format apply.
2. Read what the spec starts from: a sentence, a ticket key with a sentence, or the commits on the current branch when the user says the work is already done. Derive a kebab-case slug of two to five words and the id `<today>-<slug>`. Record the start as `request:`, and the ticket key as `issue:` when there is one.
3. Set the kind. A `feature` adds or changes behavior and gets grilled, planned and needs the owner's go before planning. A `fix` is a bug, a small change, a chore or a refactor: one pass, a failing test first when it changes behavior, and the owner's go before ship only when it has claims. When unsure, ask with a recommendation.
4. Create the branch named after the slug from the main branch, unless the branch already exists or the user is already on it. Create `<docs-path>/specs/<id>/spec.md` from the template.
5. Find the domain. Read `index.md`. If the domain has no row, ask who owns it and what it covers, and add the row now, before any go is asked. If the spec touches a domain with no `behavior/<domain>/` folder, offer to map it first: "Map <domain> first?" and run docs-map when the user says yes.
6. Settle why and what. Draft the why and the claims into `spec.md` first, from the request and what the code and the docs answer. Then, for a feature and for a fix that changes behavior, go through each drafted claim, and for a feature each line under Not doing, as grilling says: every decision about what a user can observe that the request did not state and the code and docs do not answer goes under Open questions naming its claim when a reasonable owner could choose differently, and is asked in rounds before the go; one with only one sensible answer goes in words under Taken by default. A request that leaves nothing open gets no question. A fix with no behavior change is written in one pass with no question. Why is 2 to 5 lines, the problem and its cost, no solution.
7. Write What changes as claims under `### Add · <domain>/<capability>`, `### Change · ...` and `### Remove · ...`, only the headings that apply. A Change carries `was:` with the current text from `behavior/`. A Remove carries `reason:`. A fix with no behavior change writes "No behavior change." So does a fix for code that breaks a claim `behavior/` already states: the claim doesn't change, the code catches up with it, so write "No behavior change." and name the claim the fix restores, as `restores: <domain>/<capability>#<id>`, so the failing test carries that reference. For a feature, write Not doing. Questions only the owner can answer and that the session didn't settle go under Open questions in grilling's form, each naming the claim it settles, with its options and the recommended one first.
8. The go. The owner is the one `index.md` lists for the domain. When asking for the go, show the Taken by default list in words. Record `approved: {by: <owner>, via: <in session | link | PR>}` only when the user reports a go, and only when Open questions is empty; the go removes the Taken by default section. When the user is the owner, their "go" in the session is the go, recorded as `via: in session`. Never infer a go from enthusiasm, silence or "looks good".
9. Report: the spec path, the branch, the kind, and the next step, spec-plan for a feature with its go, spec-build for a fix.

## Verification

- The spec folder and the branch exist, the branch name is the slug, and `spec.md` has `request:` and, when given, `issue:`.
- `kind` is feature or fix, and a feature has Not doing.
- Every claim has an ID and an `e.g.` line, every Change has `was:`, every Remove has `reason:`.
- Every drafted claim the request did not state is named by an open question or in words under Taken by default, or was settled by the owner's answer.
- `approved` is present only if the user reported a go and Open questions is gone.
- No `<!--` guidance left in `spec.md`.

## Rationalizations and red flags

| Excuse | Rule |
| --- | --- |
| "The request is clear enough, I'll skip the rounds." | Draft the claims and check each one. A claim the request did not state is a question when a reasonable owner could choose differently, and a line under Taken by default otherwise; only a request that settles every claim gets neither. |
| "It's a fix, so I write it in one pass and ask nothing." | A fix that changes behavior asks the decisions its request leaves open. Only a fix with no behavior change asks nothing. |
| "They sounded happy, that counts as the go." | A go is reported, never inferred. |
| "One open question is fine, I'll record the go anyway." | Open questions must be empty first. |
| "I'll describe how to build it in the spec, it helps." | The spec holds why and what. How goes to plan.md. |
| "No behavior file for this domain, I'll write claims from memory." | Offer docs-map first, or look up the code before writing a `was:`. |
| "The block says every session starts at tasks.md, so I'll create one now." | tasks.md is written by spec-plan. Until the plan has the owner's OK, the spec folder holds spec.md and reference/ only. |

## Fallbacks

- No question tool: grill in plain text, numbered, each question with its lettered options and the recommended one first, and wait for one reply.
- No git: create the folder and tell the user which branch to create.
