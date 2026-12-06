---
spec: 2026-11-27-ask-before-assuming
---
## Approach
- **A clear request:** spec-start drafts the claims first, then checks each decision it made on its own. A real choice, one that changes what a user can do or what happens to their data, goes under Open questions naming its claim and is asked before the go; an obvious one is listed in words under Taken by default, where one word changes it. A request that settles everything gets neither.
- **The question form:** every question, asked in a round or written under Open questions, has 2 to 4 lettered options, the recommended one first with a reason. A round holds up to 4 questions, so one round fits one question card. A question whose options can apply together says so and takes several letters, such as `4ab`, shown as checkboxes in a card.
- **The question card:** grilling says to ask with the agent's own question tool when it has one, the options as its choices, and in lettered plain text otherwise, answered in one reply such as `1a 2b`. Today no skill says to use the tool at all; they only say what to do without one. **Not checked:** Codex's card takes about 3 questions and only in Plan mode, from a community source.
- **A fix:** a fix with no behavior change still gets no question. A fix that changes behavior asks only what its request leaves open.
- **While planning:** a decision about what a user sees that turns up while planning is asked and becomes a claim in spec.md, not a line in plan.md. A new claim removes the go until the owner gives it again, as the existing rules already say.
- **While building:** spec-build stops before writing code for a case the spec does not cover and asks it with options. The answer goes through the existing change of course: a new claim, a task recheck and a new go.
- **Skills that start loading grilling:** spec-build at that stop and docs-map for its questions, so docs-map looks up what the code answers and asks only the rest. Both are command skills, which may already depend on grilling.
- **Eval cases:** each claim gets a case written before its rule, the first one from a baseline run of a clear request without the skill. Two existing graders that look for the old `Recommended:` form change to the options form.
- **Version:** 0.7.0, a minor release, since behavior is added and changed and nothing is removed.

## How it works
```mermaid
sequenceDiagram
  autonumber
  participant O as Owner
  participant S as spec-start
  participant G as grilling
  participant F as spec.md
  O->>S: one sentence about the change
  S->>F: drafted claims
  S->>F: own picks under Open questions
  G->>O: up to 4 questions with options
  alt owner answers
    O->>G: one reply, such as 1a 2b
    G->>F: answers as claims, questions removed
    S->>O: asks for the go
  else owner not in the session
    G->>F: questions stay, spec stays a draft
  end
```
spec-plan, spec-build and docs-map ask the same way when a decision turns up in their step, and an answer that adds a claim takes the existing route to a new go.

## Contracts
An open question in spec.md, read by the owner later and by spec-start's go gate, which waits while one is left:
```markdown
## Open questions
1. Can a guest save items? (claim #save)
   a) Signed-in only (recommended: guests have no account to keep the list on)
   b) Guests too, kept in the browser

## Taken by default
- D1. Saving a product twice keeps one entry (#no-duplicates)
```
The go removes Taken by default, and its claims stand.

## Scope
```text
plugin/
  skills/
    grilling/SKILL.md               ~ options, rounds of up to 4, the question tool, own picks open
    spec-start/SKILL.md             ~ draft first, picks under Open questions, the fix path
    spec-plan/SKILL.md              ~ a user-facing decision goes back to spec.md
    spec-build/SKILL.md             ~ stop and ask on a case the spec does not cover
    docs-map/SKILL.md               ~ loads grilling for its questions
    docs-conventions/
      references/spec.md            ~ the form of an open question and of Taken by default
      assets/spec.md                ~ the Open questions and Taken by default sections
  evals/
    grilling/                       ~ graders to the options form
    spec-start/                     ~ cases for own picks, the open fix decision and a complete request
    spec-plan/                      ~ case for a decision returned to the spec
    spec-build/                     ~ case for an uncovered decision
    docs-map/                       ~ case for asking only what the code cannot answer
  README.md                         ~ the spec-start step names the options
  plugin.json                       ~ version 0.7.0
  .claude-plugin/plugin.json        ~ version 0.7.0
README.md                           ~ the spec-start row, if its wording changes
checks/by-hand/dogfood.md           ~ a clear-request row per agent
```

## Risks
- What counts as the agent's own pick is its judgment. The spec-start case pins a request with three known gaps and checks that each shows under Open questions; a case cannot prove nothing else was assumed.
- More questions on clear requests can feel like friction. The case where the request settles everything checks that no question is asked.
- The card itself is drawn by the app, so no eval can see it. The by-hand rows record how Claude Code and Codex showed the questions.
