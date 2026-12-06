---
name: grilling
description: How to settle intent before any code. Question rounds of up to 4 where every question is answerable now and comes with 2 to 4 options, the recommended one first with its reason and several pickable when they combine, asked with the agent's question tool when it has one; facts looked up in the code and docs instead of asked; a decision the agent made on its own kept under Open questions until the owner answers; and each answer written where it belongs the moment it settles. Loaded by spec-start, spec-plan, spec-build and docs-map whenever something only the owner can answer is still open.
user-invocable: false
---

# Grilling

Settle what only the owner can settle, in rounds, and write each answer down as soon as it lands.

## Process

1. Before asking anything, look it up. The docs path's `index.md`, `glossary.md`, `behavior/`, `architecture/` and `decisions/`, then the code and its tests. A question the code or the docs can answer is never put to the owner; the answer is used and, when it matters, quoted with its source.
2. Ask in numbered rounds of up to 4 questions. Every question is answerable now, by the owner, from what they know. Each has 2 to 4 options, lettered `a)`, `b)` and on, the recommended one first, written `a) <option> (recommended: <why, in one line>)`. When several options can apply together, the question ends in `(any that apply)`, every recommended option comes first with its own reason, and the answer takes several letters, such as `3ab`; options are never combined into made-up choices such as "a and b only". Ask with the agent's own question tool when it has one, a question per entry and the options as its choices with the recommended one first, and a multi-select for a question whose options combine; otherwise in plain text, so one reply such as `1a 2b` answers the round, and the reply hint shows several letters for a question that takes them, such as `1ab 2a`. The rounds move from the goal and who it is for, to scope and boundaries, to edge cases and data, to what is deliberately out.
3. A decision about what a user of the product can observe, that the request does not state and that the docs and the code do not answer, is asked, never settled on the agent's own choice. Before asking for the go, go through every drafted claim and every line under Not doing, one by one, and ask of each: did the request, the docs or the code state this? Every no is a question of its own, about that one decision, never folded into another question: under Open questions in `spec.md` naming the claim, `1. <question> (claim #<id>)` with its options under it, until the owner answers. A line under Not doing that the request did not state is asked the same way.
4. Write each answer where its topic belongs the moment it settles, before the next round: the why and the what into `spec.md`, as claims in the claim format; the how into `plan.md` or a `reference/` file; a lasting choice into a decision record; a settled term into `glossary.md`, sorted. Nothing waits for the end of the interview.
5. Stop when nothing is left that only the owner can answer. What remains answerable from the code is looked up, not asked. When the owner is not in the session and questions remain, they go under Open questions in `spec.md` in the same form, options and recommendation included, and the spec stays a draft until the owner answers. An answer removes its question and settles the claim it names.
6. Never ask filler, never ask twice, and never ask what the owner already said. A recommended answer is a real recommendation, not a hedge.

## Verification

- Every question, in the transcript or under Open questions, has 2 to 4 lettered options with the recommended one first and its reason, and no round holds more than 4.
- A question whose options can apply together says `(any that apply)` and takes several letters.
- Every draft claim that rests on the agent's own choice is named by a question under Open questions.
- No question was answerable from the docs or the code.
- Every settled answer is in a file before the round after it.
- The interview ended with Open questions empty, or with each remaining question being one only the owner can answer.

## Rationalizations and red flags

| Excuse | Rule |
| --- | --- |
| "The answer is obvious, I'll assume it." | If only the owner can answer it, ask it, with the obvious answer as the recommended option. |
| "The request reads as complete, so there is nothing to ask." | Who may do it, what happens the second time, what a removed item shows: a decision the request does not state is asked, even when the sentence sounds finished. |
| "I wrote the claim on my best guess; the owner can correct it when reading." | A guess looks like a stated claim. Put it under Open questions naming the claim, so the owner sees it without reading every line. |
| "The duplicates claim hangs on the guest question, so naming it there covers it." | Each decision is its own question. One entry or a count is not answered by who may save. |
| "Not doing is scope, I'll pick it and mention it in chat." | A line under Not doing the request did not state is a decision too. It is an open question like any claim. |
| "An open question is enough; options are extra." | Without options the owner has to write an answer to each question. Give 2 to 4, the recommended one first. |
| "I'll offer 'a and b only' and 'all of them' as options." | Options that apply together make one question that takes several letters: end it in `(any that apply)`, so `3ab` answers it. |
| "I'll ask everything in one big round to save time." | Up to 4 per round. A wall of questions gets skimmed, and a question card holds no more. |
| "Let me ask which database they use." | That is in `architecture/stack.md` or the code. Look it up. |
| "I'll write it all down at the end." | Each answer is written when it settles. A session can end at any moment. |
| "They said 'just build it', so no questions." | Open questions that only the owner can answer stay open, and the spec stays a draft. |

## Fallbacks

- No question tool: ask in plain text, numbered, each question with its lettered options and the recommended one first, and wait for one reply; a question whose options combine takes several letters, such as `3ab`.
- No owner in the session: write the remaining questions under Open questions and stop.
