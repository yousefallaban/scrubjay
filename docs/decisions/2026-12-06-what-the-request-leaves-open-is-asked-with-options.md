---
id: 2026-12-06-what-the-request-leaves-open-is-asked-with-options
status: accepted
spec: 2026-11-27-ask-before-assuming
date: 2026-12-06
---
# A real choice the request leaves open is asked with options, an obvious one is listed in words, and nothing is settled silently

## Context
On a clear prompt, spec-start asked nothing and wrote the agent's own choices as claims, which looked the same as the ones the owner stated. spec-build had no rule for a decision the spec did not cover, and spec-plan settled such decisions inside the plan. Questions came as open text with a recommended answer, so the owner wrote an answer to each, and a choice the app offered as buttons did not match the question.

## Options
- A fixed checklist of topics, or a minimum number of questions: lost; a request that settles everything should get no question.
- Asking every pick in chat only: lost; an owner away from the session never sees them, so they stand under Open questions in the spec.
- Switching the agent to its planning mode for the questions, or a look of the pack's own: lost; no pack can switch an agent's mode, and the agent's own question tool already draws options.
- A line in the AGENTS.md block of every project: lost; the skills that write claims or code load the rule.
- A question that waits for the answers it depends on: parked; it fails about one run in four and no case fails on demand.
- Asking every decision a drafted claim makes, as first built: lost after an independent review of the dogfood runs, where one question in four or five was a real choice and the rest offered options nobody would pick.
- Defaults named by claim ID only: lost; the owner would skim past them and lose the cases the agent found.
- Drafting the claims first, asking each real choice the request left open with 2 to 4 lettered options and the recommended one first, and listing the obvious ones in words under Taken by default: won.

## Decision
spec-start drafts the claims, goes through each claim and each Not doing line, and sorts every decision the request, the docs and the code leave open. A real choice, one that changes what a user can do or what happens to their data and whose other option a shop would ship as readily, goes under Open questions naming its claim. An obvious one is written as a claim and listed in words, numbered `D1.` and on, under Taken by default, in the reply at the go and in spec.md while the owner is away; one word changes it, and the go removes the section. Questions come in rounds of up to 4, each with 2 to 4 lettered options, the recommended one first with its reason; a question whose options can apply together says so and takes several letters. The agent's own question tool shows them when it has one. spec-plan sends a user-facing decision back to the spec, spec-build stops before the code for a case the spec does not cover, and docs-map asks only what the code cannot answer, all in the same form.

## Consequences
A clear wishlist request gets three or four real questions in the runner runs and about six defaults in words, where 0.7.0 as first built asked four or five questions, most of them filler. Telling a real choice from an obvious one is the agent's judgment: one model asked five with the test worded vaguely, so the test names what a real choice changes. A request that states everything still gets none. Whether the questions show as a card is drawn by the app and no eval sees it; the next interactive use is its check. Cases on this spec ran once each in the runner rather than three times, at Yousef's request to spend nothing on runs that prove nothing new. Watch for rounds that ask what the code answers, for a claim neither asked nor listed, and for a question asked in a round before the answer it depends on.
