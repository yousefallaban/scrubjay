---
capability: practice/grilling
---
# Grill the intent

- Questions come in numbered rounds of up to 4, and every question, asked in a round or written under Open questions, is answerable now and has 2 to 4 options with the recommended one first and one line on why; a question where several options can apply says so, puts every recommended option first, and takes more than one letter {#rounds}
  e.g. `3. Saving the same product twice? a) One entry (recommended: a wishlist is a set, not a cart) b) Keep a count` -> the owner replies `3a`; an agent with a question tool shows the same question with its options to pick; a question left for an owner who is not in the session stands under Open questions in the same form; `4. Where does the save button show? (any that apply) a) Product page (recommended: where customers decide) b) Search results (recommended: saves a click) c) Category page` -> the owner replies `4ab`, and a question tool shows checkboxes
- Facts are looked up in the code and docs, never asked {#looks-up-facts}
  e.g. "which database?" -> answered from `architecture/stack.md`, not put to the user
- Each answer is written where its topic belongs the moment it settles: why and what to `spec.md`, how to `plan.md` or `reference/`, lasting choices to `decisions/`, new terms to `glossary.md` {#writes-as-it-settles}
  e.g. storing wishlists on the server is agreed -> `decisions/2026-10-12-wishlist-stored-server-side.md` exists before the round ends
- A decision about what a user of the product can observe, that the request does not state and that the docs and the code do not answer, is put to the owner as a question with a recommended answer when a reasonable owner could choose differently, and the claim that rests on it stays under Open questions until the owner answers; a decision with only one sensible answer is written as a claim and listed in words under Taken by default, where one word from the owner changes it {#asks-what-it-would-assume}
  e.g. "customers can save items to a wishlist" says nothing about guests -> the drafted claim `#save` is followed by the open question `1. Can a guest save items? a) Signed-in only (recommended: guests have no account to keep the list on) b) Guests too, kept in the browser`, and the go waits for the answer; saving the same product twice keeps one entry -> `#no-duplicates` is written, and `Saving a product twice keeps one entry (#no-duplicates)` stands under Taken by default, with no question
