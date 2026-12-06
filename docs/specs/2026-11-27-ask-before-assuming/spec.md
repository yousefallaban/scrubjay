---
id: 2026-11-27-ask-before-assuming
kind: feature
status: building
approved: {by: yousef, via: in session}
summary: "A decision about what a user of the product can observe that the request leaves open is asked with a recommended answer, at the start of a spec, while planning, while building and while mapping, instead of being assumed"
request: "Yousef, on 2026-11-26, from his own use of the pack: when the prompt to spec-start is clear, the grilling asks nothing and the agent assumes many things; grilling should be triggered in any step of the pack where it is needed"
---
# Ask what the agent would assume

## Why
A request that reads as complete still leaves decisions open: who may do the thing, what happens the second time, what a deleted item shows. The grilling rules only hold questions back, and the agent itself judges whether anything is open, so on a clear prompt it asks nothing and writes its own choices as claims. Those claims look the same as the ones the owner stated, so the owner finds them only by reading every line, or after the code is built on them. spec-build has no rule at all for a decision the spec does not cover, so the same thing happens mid-build.

## What changes

### Add · practice/grilling
- A decision about what a user of the product can observe, that the request does not state and that the docs and the code do not answer, is put to the owner as a question with a recommended answer when a reasonable owner could choose differently, and the claim that rests on it stays under Open questions until the owner answers; a decision with only one sensible answer is written as a claim and listed in words under Taken by default, where one word from the owner changes it {#asks-what-it-would-assume}
  e.g. "customers can save items to a wishlist" says nothing about guests -> the drafted claim `#save` is followed by the open question `1. Can a guest save items? a) Signed-in only (recommended: guests have no account to keep the list on) b) Guests too, kept in the browser`, and the go waits for the answer; saving the same product twice keeps one entry -> `#no-duplicates` is written, and `Saving a product twice keeps one entry (#no-duplicates)` stands under Taken by default, with no question

### Change · practice/grilling
- Questions come in numbered rounds of up to 4, and every question, asked in a round or written under Open questions, is answerable now and has 2 to 4 options with the recommended one first and one line on why; a question where several options can apply says so, puts every recommended option first, and takes more than one letter {#rounds}
  was: Questions come in numbered rounds, every question answerable now, each with a recommended answer
  e.g. `3. Saving the same product twice? a) One entry (recommended: a wishlist is a set, not a cart) b) Keep a count` -> the owner replies `3a`; an agent with a question tool shows the same question with its options to pick; a question left for an owner who is not in the session stands under Open questions in the same form; `4. Where does the save button show? (any that apply) a) Product page (recommended: where customers decide) b) Search results (recommended: saves a click) c) Category page` -> the owner replies `4ab`, and a question tool shows checkboxes

### Change · spec/start
- spec-start settles why and what by grilling: it drafts the claims, puts each real choice a drafted claim makes that the request leaves open under Open questions naming that claim, asks them before the go, and shows the claims it took by default in words when it asks for the go, under Taken by default in spec.md while the owner is away {#grills}
  was: spec-start settles why and what by grilling, and grilling ends when nothing is left that only the owner can answer
  e.g. "customers can save items to a wishlist" -> four drafted claims and two open questions naming `#save` and `#deleted-product`, asked in one round although the sentence reads as complete, and `#no-duplicates` under Taken by default; a request that states all three -> Open questions stays empty and the go is asked
- For a fix, spec-start writes the spec in one pass and asks only the decisions about what a user can observe that the request leaves open {#fast-path}
  was: For a fix, spec-start writes the spec in one pass and grills only on what is ambiguous
  e.g. `spec-start partial refunds are one cent off` -> a fix spec in a few minutes with no question, "No behavior change" and `restores: returns/submit-return#partial-refund`; `spec-start show the return deadline on the order page` -> one question first, `1. Counted from? a) The delivery date (recommended: the customer can only return what has arrived) b) The order date`

### Add · spec/plan
- A decision about what a user of the product can observe that surfaces while planning is asked and written to `spec.md` as a claim, not settled inside `plan.md` {#returns-what-to-spec}
  e.g. the data model needs to know whether saved items have a maximum and the spec names none -> `1. A maximum number of saved items? a) No limit (recommended: nothing in the request needs one) b) 100`, and the answer is a claim in `spec.md`

### Add · spec/build
- When a task meets a decision about what a user of the product can observe that `spec.md` does not cover, spec-build stops and asks it with a recommended answer before writing the code that depends on it, and the answer becomes a claim {#asks-uncovered-decision}
  e.g. T2 builds the saved list and the spec is silent on a product deleted from the catalog -> "The spec does not say what a saved item shows once its product is deleted." with `a) It stays, marked unavailable (recommended: the customer sees why it changed) b) It disappears`, and no code for that case exists before the answer

### Add · docs/map
- The questions under docs-map's drafts follow the grilling rules: what the code answers is looked up, and each question left is one only the owner can answer, with a recommended answer {#questions-follow-grilling}
  e.g. the code accepts returns for 30 days beside a comment that says "temporary" -> `1. Is 30 days the rule? a) Yes (recommended: it is what customers get today) b) No, a placeholder`, and no question about which payment provider the returns use

## Not doing
- No minimum number of questions and no fixed checklist of topics. A request that leaves nothing open is met with no questions.
- No change to spec-ship. Its two questions stay, and its reviewer still removes behavior no claim covers.
- No shortcut for the go. A claim added by a mid-build answer follows the rules that exist: the tasks are rechecked and `approved` is removed until the owner's new go.
- No new questions about how the product is built, and no design in the plan. Showing the design for the owner's OK is the spec `2026-11-27-plan-shows-design`, built before this one.
- No look defined by the pack for the questions and no switch of the agent's mode. The agent shows the options with its own question tool when it has one, and as plain text otherwise.
- No line in the AGENTS.md block. The three skills that write claims or code load the rule, and every code change already belongs to a spec, so no project needs a docs-init rerun for it.
