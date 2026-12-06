---
name: grilling
description: How to ask the owner what only they can decide, with options and a recommended answer, and list what the agent took by default. Loaded by spec-start, spec-plan, spec-build and docs-map.
user-invocable: false
---

# Grilling

Settle what only the owner can settle, in rounds, and write each answer down as soon as it lands.

## Process

1. Before asking anything, look it up. The docs path's `index.md`, `glossary.md`, `behavior/`, `architecture/` and `decisions/`, then the code and its tests. A question the code or the docs can answer is never put to the owner; the answer is used and, when it matters, quoted with its source.
2. Ask in numbered rounds of up to 4 questions. Every question is answerable now, by the owner, from what they know. Each has 2 to 4 options, lettered `a)`, `b)` and on, the recommended one first, written `a) <option> (recommended: <why, in one line>)`. When several options can apply together, the question ends in `(any that apply)`, every recommended option comes first with its own reason, and the answer takes several letters, such as `3ab`; options are never combined into made-up choices such as "a and b only". Ask with the agent's own question tool when it has one, a question per entry and the options as its choices with the recommended one first, and a multi-select for a question whose options combine; otherwise in plain text, so one reply such as `1a 2b` answers the round, and the reply hint shows several letters for a question that takes them, such as `1ab 2a`. The rounds move from the goal and who it is for, to scope and boundaries, to edge cases and data, to what is deliberately out.
3. A decision about what a user of the product can observe, that the request does not state and that the docs and the code do not answer, is never settled silently. Before asking for the go, go through every drafted claim and every line under Not doing, one by one, and ask of each: did the request, the docs or the code state this? For every no, ask next: could a reasonable owner choose differently? Test it by naming the best other option: it is a real choice when a shop would ship that option as readily and it changes what a user can do or what happens to their data, as with guests or signed-in only, or whether a product leaves the list once ordered; it is a default when the other option only makes the product worse or only changes a look that has a common convention, as with an error on a harmless repeat, one list for every customer, or newest first. A real choice is a question of its own, about that one decision, never folded into another: under Open questions in `spec.md` naming the claim, `1. <question> (claim #<id>)` with its options under it, until the owner answers. If only one answer is sensible, and the other options would be ones nobody picks, write the claim and list it in words, numbered `D1.` and on with its claim, under Taken by default: in the reply when asking for the go, where a reply such as `D2 oldest first` changes one, and under `## Taken by default` in `spec.md` while the owner is away, numbered the same way. After the go, in spec-plan, spec-build or docs-map, a default is named in words in the reply that asks for the owner's new go or confirmation. A line under Not doing goes through the same test. Every drafted claim ends in exactly one of three places: stated by the request, the docs or the code; a question; or a default line. A capability the request did not name, such as removing what it saves, is never one sensible answer: it is a question.
4. Write each answer where its topic belongs the moment it settles, before the next round: the why and the what into `spec.md`, as claims in the claim format; the how into `plan.md` or a `reference/` file; a lasting choice into a decision record; a settled term into `glossary.md`, sorted. Nothing waits for the end of the interview.
5. Stop when nothing is left that only the owner can answer. What remains answerable from the code is looked up, not asked. When the owner is not in the session and questions remain, they go under Open questions in `spec.md` in the same form, options and recommendation included, and the spec stays a draft until the owner answers. An answer removes its question and settles the claim it names. The go removes Taken by default, and its claims stand.
6. Never ask filler, never ask twice, and never ask what the owner already said. A recommended answer is a real recommendation, not a hedge.

## Verification

- Every question, in the transcript or under Open questions, has 2 to 4 lettered options with the recommended one first and its reason, and no round holds more than 4.
- A question whose options can apply together says `(any that apply)` and takes several letters.
- Every draft claim that rests on the agent's own choice is named under Open questions or, when only one answer is sensible, in words under Taken by default.
- No question was answerable from the docs or the code.
- Every settled answer is in a file before the round after it.
- The interview ended with Open questions empty, or with each remaining question being one only the owner can answer.

## Rationalizations and red flags

| Excuse | Rule |
| --- | --- |
| "The answer is obvious, I'll assume it." | Write it and list it in words under Taken by default, so the owner sees it and one word changes it. Never assume silently. |
| "The request reads as complete, so there is nothing to ask." | Who may do it, what happens the second time, what a removed item shows: a decision the request does not state is asked, even when the sentence sounds finished. |
| "I wrote the claim on my best guess; the owner can correct it when reading." | A guess looks like a stated claim. Put it under Open questions, or under Taken by default when only one answer is sensible, so the owner sees it without reading every line. |
| "Removing goes with saving, so it is part of the feature." | A capability the request did not name is a choice, and a question. A claim the reply does not mention, as a question or a default, is a hidden guess. |
| "Every claim the request did not state gets a question, to be safe." | A question whose other options nobody would pick is filler. List that claim under Taken by default and keep the questions for real choices. |
| "The duplicates claim hangs on the guest question, so naming it there covers it." | Each decision stands on its own, as its own question or its own default line. One entry or a count is not answered by who may save. |
| "Not doing is scope, I'll pick it and mention it in chat." | A line under Not doing the request did not state is a decision too, and takes the same test: a question when it is a real choice, otherwise a line under Taken by default. Never only in chat. |
| "An open question is enough; options are extra." | Without options the owner has to write an answer to each question. Give 2 to 4, the recommended one first. |
| "I'll offer 'a and b only' and 'all of them' as options." | Options that apply together make one question that takes several letters: end it in `(any that apply)`, so `3ab` answers it. |
| "I'll ask everything in one big round to save time." | Up to 4 per round. A wall of questions gets skimmed, and a question card holds no more. |
| "Let me ask which database they use." | That is in `architecture/stack.md` or the code. Look it up. |
| "I'll write it all down at the end." | Each answer is written when it settles. A session can end at any moment. |
| "They said 'just build it', so no questions." | Open questions that only the owner can answer stay open, and the spec stays a draft. |

## Fallbacks

- No question tool: ask in plain text, numbered, each question with its lettered options and the recommended one first, and wait for one reply; a question whose options combine takes several letters, such as `3ab`.
- No owner in the session: write the remaining questions under Open questions and stop.
