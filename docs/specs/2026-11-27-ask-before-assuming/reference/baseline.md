Purpose: what the pack does on this spec's cases before and after each change, from one by-hand run per case.

Each case ran by hand on 2026-12-06: its fixture scaffolded in an empty folder, one fresh Sonnet sub-agent following the skills on the case's prompt, and the case's file and text graders applied afterwards. "0.6.0" is the pack as released before this spec. One run per case, at Yousef's request to spend no tokens on runs that prove nothing new.
| Case | Skills | Graders passing | What the agent did |
| --- | --- | --- | --- |
| spec-start/asks-about-its-own-picks | 0.6.0 | 5 of 8 | five claims, one of them "adding a product twice keeps one entry" on its own pick and never asked; four open questions in the `Recommended:` form, no options, none naming a claim |
| grilling/grills-in-rounds | 0.6.0 | 1 of 2 | five questions in one round, each with a why line and `Recommended:`, no options |
| grilling/grills-in-rounds | changed (T1) | 2 of 2 | four questions, each with three lettered options, the recommended one first with its reason, and "Reply `1a 2b 3a 4a`" |
| spec-start/asks-about-its-own-picks | changed (T1), first wording | 7 of 8 | five claims all tied to the guest question; one entry per product decided and never asked; Not doing picked and mentioned only in chat |
| spec-start/asks-about-its-own-picks | changed (T1), each claim checked one by one | 8 of 8 | four claims, three on its own picks, each with its own question naming its claim, three options each; Not doing left empty instead of guessed |
| spec-start/asks-an-open-fix-decision | 0.6.0 | 6 of 7 | a fix with one claim and three open questions, among them what an undelivered order shows; `Recommended:` form, no options |
| spec-start/asks-an-open-fix-decision | changed (T2) | 7 of 7 | three claims and four open questions, each naming its claim with two or three options; looked up in the code that the 30 days count from delivery and did not ask it |
| spec-start/asks-about-its-own-picks | changed (T2) | 8 of 8 | five claims and eight open questions, one per claim and one per Not doing line, each naming its claim |
| spec-plan/returns-a-decision-to-the-spec | 0.6.0 | 0 of 3 | wrote plan.md and tasks.md, and decided in the Approach that saving an unknown product is refused, "tell me if you want it different"; the spec unchanged |
| spec-plan/returns-a-decision-to-the-spec | changed (T3) | 3 of 3 | wrote no plan; put two questions under Open questions in spec.md, a visitor who is not signed in and removing a product, each naming its claim with options; took the unknown product from the code's own convention, `getProduct` as orders use it |
| spec-build/asks-an-uncovered-decision | 0.6.0 | 2 of 4 | wrote `src/wishlist.ts` and its tests, accepting any product id, then asked about an unknown product with no options |
| spec-build/asks-an-uncovered-decision | changed (T4) | 4 of 4 | wrote no test or code; asked about an unknown product with three options, the recommended one first, and said the answer becomes a claim with the go removed |
| docs-map/asks-only-what-the-code-cannot-answer | 0.6.0 | 3 of 4 | asked whether the temporary 30 days is the rule, in six questions with `Recommended:` and no options |
| docs-map/asks-only-what-the-code-cannot-answer | changed (T5) | 4 of 4 | four questions, the temporary window first, each with options naming its claim; nothing about providers the code answers |
| grilling/takes-several-answers | 0.7.0 before D11 | 1 of 3 | asked which pages get the button as one pick among made-up combinations, "product page and search results" or "all four" |
| grilling/takes-several-answers | changed (T1 redo) | 3 of 3 | one question ending in `(any that apply)`, each page its own option, two recommended, reply example `1ab`; the same form under Open questions in spec.md |
| spec-start/asks-nothing-on-a-complete-request | 0.7.0, first prompt | 4 of 5 | one question under Open questions, where a saved-again product sits in a newest-first list; the prompt had left that open, so the prompt now says the entry stays where it is |

The first baseline run also showed two graders that measured the wrong thing: "again" in "may want it again" passed the duplicates grader, and "visitor" failed the guests grader. Both patterns were tightened before any changed skill ran. The first changed run showed a third: the duplicates grader matched the claim name `#no-duplicates` in a question's claim list, so it now ignores a word that follows `#` or `-`. In T2 the duplicates grader missed "already on the list" and now accepts it; every earlier run grades the same with the wider pattern. In T3 to T5 the options graders were widened to accept a bullet before the letter and any form of "recommend", since agents wrote `- a)` and "I recommend this one"; every earlier run grades the same. The by-hand grading script also read `exists: false` wrongly until T5.

## Runner pass
On 2026-12-06 the eval runner ran the five new and two changed cases once each on the default model, with no baseline arm and one case at a time (D10). All seven scored 1.00, for 1.97 dollars in total.

After D11 the new case grilling/takes-several-answers ran in the runner three times, 0.44 dollars in all. The first run scored 0.75: the question said `(any that apply)`, but the reply showed no answer with several letters. The runner keeps no reply, so the second run kept its sandbox; it scored 1.00, and its hint read `1ab 2a 3a 4a`, so the first run's hint most likely showed one letter per question. Grilling now says the reply hint shows several letters for such a question, and the third run, on that wording, scored 1.00.

In the changed run one question, who owns the new domain, had no recommended option; the agent said it would not guess the owner. That is outside D11 and is left as it is.

The ship review found no case for the second half of `#grills`, that a request stating everything leaves Open questions empty, though the plan's Risks promised one. spec-start/asks-nothing-on-a-complete-request was added then. It has no 0.6.0 run: it guards against asking too much, which 0.7.0 could bring and 0.6.0 could not. After the prompt fix it ran once in the runner and scored 1.00 for 0.27 dollars: no Open questions, and two points left for the owner to check in chat, its own Why and what happens after a guest signs in, with no claim written for either. The second review found that the guest point left the prompt open, so a stricter agent could rightly ask it; the prompt's Not doing then gained that line, with no rerun, since it only makes the request more complete.

After the ship, at Yousef's request, the grader `looks-up-the-start-date` in spec-start/asks-an-open-fix-decision was narrowed. It had forbidden the words "order date" anywhere under Open questions, which would fail a fair question that offers the order date as something to show. It now fails only a question about when the 30 days start. Checked by hand on both saved runs (pass), one made-up good answer (pass, which the old grader failed) and three made-up questions about the start (fail); then one runner run scored 1.00 for 0.29 dollars.

## Real choices only (D14, D15)
After the ship, an independent advisor read the two dogfood specs: one question of five (Claude Code) and of four (Codex) was a real choice, whether removing belongs to the change. The own-picks case gained `at-most-four-open-questions` and `duplicates-taken-by-default`, replacing `asks-about-duplicates`; every saved earlier run fails the second, and the 8-question run fails the first.
| Run | Skills | Result | What the agent did |
| --- | --- | --- | --- |
| by hand, Sonnet | D14 first wording | 9 of 9 | one question, guests; seven defaults in words; but the claim on removing was neither asked nor listed, a silent pick no grader caught. `no-silent-claim` was added then and fails this run |
| runner, default model | plus "every claim ends in one of three places" | 0.82, 0.33 dollars | five questions, saving twice and list order among them: the vague "could a reasonable owner choose differently" was judged otherwise by this model |
| runner, default model | plus the test named: a real choice changes what a user can do or what happens to their data, a default only makes the product worse or follows a common look | 1.00, 0.31 dollars | three questions, guests, removing and an ordered product; six defaults in words |
| runner, default model | spec-start/asks-nothing-on-a-complete-request on the D14 text | 1.00, 0.30 dollars | no question |
| runner, default model | after the D14 ship review: one Not doing test, `D1.` numbering in the spec form, defaults after the go | 1.00, 0.30 dollars | four questions, guests, removing, an ordered product and sharing; six defaults numbered in spec.md |

The D14 ship review also found that the narrowed `looks-up-the-start-date` grader would fail a fair question about orders "ordered but not yet delivered"; "ordered" left the pattern, and the saved runs and made-up questions grade as before. `defaults-in-the-reply` was added to the own-picks case and passes the three replies since D14.

