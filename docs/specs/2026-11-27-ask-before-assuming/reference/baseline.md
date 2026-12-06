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

The first baseline run also showed two graders that measured the wrong thing: "again" in "may want it again" passed the duplicates grader, and "visitor" failed the guests grader. Both patterns were tightened before any changed skill ran. The first changed run showed a third: the duplicates grader matched the claim name `#no-duplicates` in a question's claim list, so it now ignores a word that follows `#` or `-`. In T2 the duplicates grader missed "already on the list" and now accepts it; every earlier run grades the same with the wider pattern.
