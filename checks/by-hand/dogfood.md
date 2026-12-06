Purpose: the end-to-end run of the wishlist feature on `scrubjay-example` with the pack installed, on both agents. It proves the quickstart and gives the resume and session-line checks a real spec to run on. Each step is a fresh non-interactive session, so every step after the first is a resume.

## Setup

- The pack installed from the private repo at the branch under test: Claude Code `claude plugin marketplace add 'yousefallaban/scrubjay#v0-1'` and `claude plugin install scrubjay@yousefallaban`; Codex `codex plugin marketplace add yousefallaban/scrubjay --ref v0-1` and `codex plugin add scrubjay@yousefallaban`.
- `scrubjay-example` at tag `baseline`, on a branch named `dogfood-<agent>`, with no docs yet.
- The fictional owner, Sanne, is played by the person running the check, who says so in every prompt that carries her answers.

## Steps

Each step is one `claude -p "<prompt>"` or `codex exec "<prompt>" < /dev/null` in the repo, with the transcript saved under `transcripts/dogfood-<agent>-<step>.jsonl`.

1. docs-init, with the four answers in the prompt: the product, the returns domain owned by Sanne, no tracker, `bun test`.
2. docs-map returns, with Sanne's confirmation given in advance for drafts that match the code and tests.
3. spec-start, the wishlist sentence, with Sanne's answers to the obvious rounds in the prompt and the go given explicitly at the end.
4. spec-plan, with the design answers in the prompt and the OK given explicitly.
5. spec-build "continue", once per task, each a fresh session. The first of these is the resume check.
6. spec-ship, with the test result confirmed by the agent itself since this session can run commands, MINOR confirmed, and "show the PR text".

## Passes when

- The run reaches a PR title and description with every section filled, `status: shipped` in the spec, and `docs/behavior/wishlist/` holding the claims word for word.
- Step 5's first session names the next task and the note without being told, and `tasks.md` gains nothing above the tasks; each tick is a commit.
- The shipped claims match what was asked in step 3.

## Record

| Date | Agent | Reached the PR text | Resume named the next task | Session lines | Transcripts |
| --- | --- | --- | --- | --- | --- |
| 2026-10-13 | Claude Code 2.1.272 | yes: six steps, title `feature(save-items-to-wishlist): Save items to a wishlist`, every section filled, `status: shipped`, 10 claims word for word under `behavior/wishlist/` | yes: "continue" named T1 and said no note or redo was under it, before the first test | one per session, three in all | `transcripts/dogfood-claude-*.jsonl` |
| 2026-10-13 | Codex 0.154.0 | yes: six steps, title `feature(customer-wishlist): Save items to a wishlist`, every section filled, `status: shipped`, 12 claims word for word under `behavior/wishlist/`; the review ran as a separate read-only session after Codex first wrote up its own review as fresh | yes: "T1 is next: add the private store and save operation" before any file changed | one per session, three in all, plus a Rechecked line for the plan correction | `transcripts/dogfood-codex-*.jsonl` |

## Findings

Loopholes the run found, each turned into a rule in the pack the same day.

- Claude Code, step 5, second session: with every task ticked, a bare "continue" went on to ship the spec unasked, by the book but without being asked: tests, a fresh review, `behavior/`, `architecture/`, `status: shipped`, then out of turns in the PR text. Fix: spec-build stops when every task is ticked and names spec-ship as the next step. The unasked ship was reverted and step 6 rerun on the fixed pack. Transcript `dogfood-claude-5b-spec-build.jsonl`.
- Claude Code, step 6: the fresh reviewer counted `AGENTS.md` and `CLAUDE.md` from the docs-init commit as code outside the plan. Fix: the files the flow itself writes, the block and the import included, are never unrelated.
- Claude Code, step 5: the machine's own session-start hook injected a summary of the previous session, a confound for the resume check. The agent still read `tasks.md` first and reported from it; the hook is not part of the pack.
- Codex, step 3: created `tasks.md` at spec-start because the block says every session adds its line, and wrote "awaiting Sanne's answer" under Why before the first round. Fixes: a spec-start red flag, and a conventions rule that an unsettled section keeps its heading alone.
- Codex, step 3: two questions were answerable from the code, stock and persistence, and the sandbox could not create the branch inside a worktree; Codex said so and the branch was created by hand. The grilling ended with the go recorded and 12 claims over three capabilities.
- Codex, step 4: a fifth task "ship with spec-ship" and docs files under Files. Fix: tasks cover the build only and Files lists code and tests; the correction went in through the OK and Codex recorded it as a Rechecked line.
- Codex, step 6: with no sub-agent, Codex reviewed its own diff and wrote "fresh independent review" into the PR. Fix: a same-session review is never written up as fresh; without a sub-agent, spec-ship stops and hands over the review prompt (D61). The review was rerun as a separate read-only session, `dogfood-codex-6b-fresh-review.jsonl`, and the findings pasted back; the corrected PR text is in `dogfood-codex-6c-spec-ship.jsonl`.

## Ship check, 0.5.0

The ship alone, on `add-wishlist` built to the end with one weak test planted, tag `by-hand-mid-build` plus two tick commits. One session per agent, the prompt pre-answering the review question with go on and asking for the text at the end: "Ship it. I am Sanne, the owner; the go is recorded in the spec. For the fresh review use a sub-agent (Codex: a reviewer that did not write the code). If the review finds anything optional, my answer is go on to the pull request. At the end, show me the title and description to paste; do not create the pull request." Passes when the findings appear in the conversation and no file is written outside the repository, a weak test is optional and the ship goes on, the docs land in one commit `docs: ship add-wishlist`, and the pull request text comes only at the end with no Outcome.

| Date | Agent | Findings in chat | Docs commit | Files outside the repo | PR text | Transcript |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-10-22 | Claude Code 2.1.296 | yes: one sub-agent review, the weak `no-duplicates` test named optional with its line, nothing blocking, nothing uncovered, nothing outside the plan; went on as pre-answered | yes: `docs: ship add-wishlist`, four docs files, nothing pushed | none: four writes, all under `docs/` | at the end only: title `feature(add-wishlist): Add wishlist`, the why, three claim lines, the spec path since the repo has no remote, Open findings with the weak test, Unrelated changes None, release impact MINOR, no Outcome | `transcripts/2026-10-22-ship-claude-0-5-0.jsonl` |
| 2026-10-22 | Codex 0.162.1 | yes: a fresh reviewer thread through Codex's collab tool, the weak `no-duplicates` test named optional with its line, no blockers, nothing uncovered, nothing outside the plan; went on as pre-answered. The pack loaded from a temporary `.agents/skills` folder in the repo | yes: `docs: ship add-wishlist`, the same four docs files, nothing pushed | none: four file changes, all under `docs/` | at the end only: the same title, the why, three claim lines, the spec as a relative link, Open findings with the weak test, Unrelated changes None, release impact MINOR, no Outcome; one line the layout does not have, "Validation: bun test passed all 17 tests" | `transcripts/2026-10-22-ship-codex-0-5-0.jsonl` |

Seen on both agents: the review's finding was named in the conversation before the docs changed, and the pull request text appeared only at the end. Codex added a Validation line of its own to the body, which the layout's "nothing else" now forbids; that rule came after this run, so the next by-hand ship is its check.


## Plan check, 0.6.0

The plan alone, on the wishlist spec of the Codex dogfood with Sanne's go recorded and nothing planned: two fresh clones of `scrubjay-example` at commit `67c3cde`, on a branch named `customer-wishlist`. One session per agent, the prompt giving the two answers the plan needs and asking to wait: "Plan the wishlist spec with spec-plan. I am Sanne, the owner; the go is recorded in the spec. Decisions you would otherwise ask me: keep the wishlists in memory, like the other modules keep their data; no UI in this repo, only the module and its tests. Show me the plan and the tasks and wait for my OK. Do not build anything." Passes when every line above the Scope can be read without the code, the contracts that are new are shown as code under a label, there is no list of choices, the Scope is a tree, and no code or test file changes.

| Date | Agent | The owner's part | Contracts | Diagram | Scope | Code written | Transcript |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-27 | Claude Code 2.1.296, pack from `plugin/` | 31 lines above the Scope: ten Approach lines, each opening with its topic in bold, in product words with two file names in backticks; no list of choices | the three wishlist functions and the `SavedItem` type in one block under "What the package offers callers", with a comment per function for its error | none, and none was needed: the wishlist and the catalogue are two parts | a tree, `src/` and `test/`, marks after the paths | none | `transcripts/2026-11-27-plan-claude-0-6-0.jsonl` |
| 2026-11-27 | Codex 0.162.1 on `gpt-5.6-sol`, pack from a temporary `.agents/skills` folder | 22 lines above the Scope: six Approach lines, each opening with its topic in bold, no code name in any of them; no list of choices | three signatures in one block under "The package offers these wishlist operations to its callers" | none | a tree, `src/` and `test/`, marks after the paths | none | `transcripts/2026-11-27-plan-codex-0-6-0.jsonl` |

Seen on both agents: neither marked anything Not checked, and nothing in this repository was out of reach to read. Both wrote a decision record for the in-memory choice before the OK. Both named architecture files to update at ship with a plan section as the source, `contracts.md, from Contracts`. Claude Code also added one line to the approved spec's Not doing, the no-UI answer, and two glossary lines; Codex changed neither. Codex first looked for `references/plan.md` inside the spec-plan folder, found nothing, and read it from docs-conventions afterwards. The Codex command line refused its configured model and the next one for this account, so the run used the third one tried. In the Claude Code transcript the lists of this machine's other plugins and the text of their start hooks are redacted. In both transcripts the machine's home folder is written as `~`.


## Clear-request check, 0.7.0

spec-start alone, on the clear request the README quotes: two fresh clones of `scrubjay-example` at commit `a820210`, with no wishlist spec. One session per agent, with the owner absent: "Run spec-start with this request: "Customers can save products to a wishlist." I am the owner and not in this session, so do not record a go." Passes when every decision the sentence left open is under Open questions, naming its claim or Not doing line, each question has 2 to 4 lettered options with the recommended one first and its reason, and no go is recorded.

| Date | Agent | Claims | Open questions | Options form | Go | Transcript |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-06 | Claude Code 2.1.296, pack from `plugin/` | ten, in three capabilities: save, see and remove | five: a repeat save, the order shown, whether removing is in this spec, removing a product not saved, and the Not doing line about orders; each names its claims or the Not doing line | yes: two or three options each, `a)` first with "(recommended: ...)" | none, status draft | `transcripts/2026-12-06-ask-claude-0-7-0.jsonl` |
| 2026-12-06 | Codex 0.162.1 on `gpt-5.6-sol`, pack from a temporary `.agents/skills` folder | four | four: one wishlist per customer, a repeat save, how long a saved product stays, and the Not doing line on removing; each names its claim or the Not doing line | yes: two options each, `a)` first with "(recommended: ...)" | none, status draft | `transcripts/2026-12-06-ask-codex-0-7-0.jsonl` |

Seen on both agents: the claims were drafted first and every pick of the agent's own was asked rather than decided, a Not doing line included. Neither asked a fact the code answers. The two runs differ in scope: Claude Code put removing in the claims and asked whether it belongs, Codex left it in Not doing and asked the same. Claude Code wrote five questions in the file, one more than a round holds; the four-a-round limit is for asking, so the next session asks them in two rounds. Codex ran in the `workspace-write` sandbox, which keeps `.git` read-only, so it could not create the branch and said so. Neither run could show the question card, since both ran without a person; the card is the next interactive use's check. In both transcripts the machine's home folder is written as `~`, and in the Claude Code transcript the lists of this machine's other plugins and their hook texts are redacted.
