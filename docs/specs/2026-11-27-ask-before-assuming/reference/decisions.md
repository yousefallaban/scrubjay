Purpose: lasting choices made while specifying and building ask-before-assuming, appended as they are made, never edited.

## D1 The line is what a user of the product can observe
2026-11-27. Asked: where does the rule stop? Yousef took the recommendation. A decision about what a user of the product can observe is asked when the request, the docs and the code leave it open. How the product is built stays the agent's choice, guided by `architecture/` and the project's own rule files. spec-plan's grilling on a real choice of approach is unchanged. The line keeps the number of questions down and matches the claim format, which already holds observable behavior only.

## D2 A mid-build answer follows the existing recheck and renewed go
2026-11-27. An answer to a question asked while building adds a claim, so `spec.md` changes. Two paths were put to Yousef: keep the rules that exist, the task recheck and the removal of `approved` until a new go, or let the owner's answer in the session count as the go for that claim. He kept the existing rules. A go is never inferred, and the cost falls only on a decision the start missed, which is the reason to catch it at the start.

## D3 The rule holds for a fix as well as a feature
2026-11-27. A fix with claims changes behavior, so a decision its request leaves open is asked. A fix with "No behavior change" has no such decision and stays one pass with no question. The fast path's "grills only on what is ambiguous" is replaced by the same trigger the feature path uses, so there is one definition of what gets asked.

## D4 docs-map loads grilling
2026-11-27. grilling's description named docs-map as a loader and docs-map never loaded it. Yousef chose to make docs-map load it over dropping it from the description. Its drafts already end in questions with recommended answers, so the change is the lookup rule: what the code answers is not asked.

## D5 The design gets its own spec, built first
2026-11-27. The one real case Yousef could describe was an agent that began a task without confirming the architecture. A look at a project built with the pack showed the cause: every feature had a plan and his OK, and no plan showed a contract or a dependency, so the OK covered a list of paths. That is a gap in what the plan holds, and D1 leaves how the product is built with the agent. He chose to fix it in a spec of its own, `2026-11-27-plan-shows-design`, built before this one. This spec keeps to what a user of the product can observe. D1 stands for this spec.

## D6 Draft the claims first, and the agent's own picks wait under Open questions
2026-12-06. Open question 1 asked whether spec-start lists the open decisions before any claim exists, or drafts the claims first and asks about the ones that rest on its own pick. Yousef agreed to the draft. An agent asked for "what is still open" on a clear request finds nothing, which is the failure this spec fixes; writing the claims makes it decide each point, and a point it decided without the request is one it can name. The picks go under Open questions, naming the claim, so the existing rule that no go is asked while Open questions has an entry holds them, and no new mark is added to the claim format. machinist's headless agent lists its guesses in `assumptions.md` for the pull request; this asks the same picks before any code.

## D7 Questions carry options; the agent decides how they look
2026-12-06. Yousef wanted to answer each question without typing a reply to it. Each question now has 2 to 4 options, the recommended one first with one line on why, and a round holds up to 4 questions, so one round fits the question tools that exist: Claude Code's takes up to 4 questions with 2 to 4 options, and Codex's is available in Plan mode only. The pack defines no look and does not switch the agent into plan mode: Codex lets only the user switch modes, and plan mode is read-only, which would stop grilling from writing each answer as it settles. In plain text the options are lettered, so one reply such as `1a 2b` answers a round.

## D8 Open questions take the same form as asked questions
2026-12-06. Yousef asked why a question written under Open questions keeps the old form. A question waits there when the owner is not in the session, and the owner who reads it later should answer it the same way as in a round, with one reply such as `1a`. So `#rounds` covers both, and this spec's own open question is written in that form.

## D9 The rule stays out of the AGENTS.md block
2026-12-06. Asked whether the block in each project's AGENTS.md should carry the rule, so it holds in a session that loads no skill. Yousef chose no, the recommendation. spec-start, spec-plan and spec-build load the rule, every code change belongs to a spec, and a line in the block would make every project rerun docs-init.

## D10 The runner runs each new or changed case once
2026-12-06. T7 planned three runs per case and the baseline arm for new cases, about 42 runs. Yousef chose one run per case and no baseline arm: the by-hand runs in `reference/baseline.md` already show each case failing on 0.6.0 and passing after its change, and he asked twice that no run be spent that proves nothing new. The runner pass checks that the cases work in the real runner, with its own graders and tool limits.

## D11 A question can take more than one answer
2026-12-06, after T1 to T7 were built. Yousef asked whether a question whose options can apply together is handled as checkboxes rather than one pick. It was not: every question took one letter. He chose to add it to 0.7.0, the recommendation, so the question form changes once, in this release, rather than again in a later one. No real run had shown the failure yet; he decided it on the form alone. The question says that several apply, every recommended option comes first, the reply takes several letters such as `4ab`, and a question tool shows the options as a multi-select where it has one.

## D12 A question waits for the answers it depends on
2026-12-06, after D11 was built. Asked to compare grilling with Matt Pocock's grilling skill, which asks only the questions whose prerequisites are settled. The runner run of grilling/takes-several-answers had asked where the save button goes and, in the same round, what happens to the basket line if the basket gets it, with a "doesn't apply" option. I recommended shipping and parking this; Yousef chose to add it to 0.7.0. A question that depends on an answer still open goes to a later round, and is dropped when the answer makes it moot. His one-round-for-the-whole-frontier, yes-accepts-the-recommendation wording and fact-finding sub-agent were not taken: the 4-question cap, lettered options and an agent-neutral lookup stay.

## D13 The dependency rule is parked
2026-12-06. The case for D12 did not fail without the rule: in three by-hand runs on the skills before D12, each agent held a dependent question back on its own, one saying it would ask about friends' prices only if sharing was picked. The only failure seen was one runner run of grilling/takes-several-answers, about one in four runs. With no case that fails on demand, Yousef chose to park it and ship, the recommendation. The claim is back to its D11 wording, which carries his go, and the rule is one line in `reference/follow-ups.md`.
