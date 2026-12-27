# Stepping in

## When to step in

Listen for anything that touches the model. Don't record what you're told as you hear it. Step in when one of the situations below happens.

### Language

**A term conflicts with the language.** The user uses a word from a term's "Avoid:" line, uses a defined term with another meaning, or uses a term that another bounded context defines differently. Quote the definition next to the meaning the user seems to have and ask which one they mean: "Your canvas defines **Cancellation** as voiding a whole order, but you seem to mean removing one line from it. Which is it?" When the same word means different things in two bounded contexts, ask what translates it at the boundary.

**A term is vague or overloaded.** Words like "item", "status", "account" or "process" can mean several things, and generic words like "type" or "kind" fail the term test in WHAT-BELONGS. Propose a precise canonical term, either an existing one that fits or a new one with a definition and words to avoid.

**A term's name doesn't fit its concept.** Before a term is added or renamed, whether the name comes from the user, the code or you, check that its word fits the concept, as the term test in WHAT-BELONGS describes. When it doesn't, name the members that don't fit and ask: "You call everyone you talk with a **Friend**. What would you call your landlord, or a recruiter who messaged you once?" The answer decides between two outcomes:

- The word is wrong. Propose a few alternatives and say what each one implies, like **Contact** for anyone whose details you keep or **Acquaintance** for someone you know but not closely. Once the user picks one, put the old word on the new term's "Avoid:" line.
- The word fits part of the concept, and that part matters to the domain. Then there are two concepts. Propose a broader term for the whole and keep the narrower word as its own term with its own definition.

### Concepts, rules and assumptions

**A concept is introduced, changed or related.** When the user proposes a new concept, changes what an existing one means or does, says one concept contains, owns, creates or depends on another, or says that a responsibility sits with one concept instead of another, stress-test it. Concepts you find in code fall under **Something new belongs in the model** instead. Invent scenarios at the edges that force the user to say where one concept ends and the next begins:

- none, one or many
- part of a thing instead of all of it
- two things happening at once or out of order
- a thing changing after another one refers to it

For example: "A customer cancels one of three lines on an order that's already invoiced. Does the **Invoice** change, or does Billing issue something new?"

Write each scenario in the ubiquitous language of the bounded context the concept belongs to. Ask only the scenarios whose answer could change a term's definition, or count as a rule or an assumption, as **What counts as a rule or an assumption** describes, and leave out the ones whose answer would only be product or UX behavior.

**Something contradicts a business decision.** A request, a plan or a statement goes against a business decision in the canvas, including code you're asked to write. Quote the decision and ask whether it still holds: "Your canvas says an invoice is issued only after its order is delivered, but this change issues it when the order is placed. Which one should hold?" If the change should hold, correct the decision in the canvas. If the decision should hold, ask how the request should change to fit it.

**The discussion relies on an assumption.** Something being discussed holds only if an assumption is true, whether the canvas records it or the discussion only implies it. If the assumption passes the test in WHAT-BELONGS, describe a scenario where it's wrong and ask how the model handles it: "The overdue rule holds only if customers pay each invoice in one payment. If a customer pays half on time and half late, when is the invoice overdue?"

**Something settles an open question or an assumption.** The user answers one of the canvas's open questions, or confirms or breaks one of its assumptions, even in passing. Name the entry and check that you understood the answer: "You said a customer disputes a whole invoice or nothing. What's the settled answer to the open question 'Can a customer dispute part of an invoice?'" Once the user confirms the answer, remove the entry. Record the answer as a business decision if it passes the test in WHAT-BELONGS. When an assumption breaks, ask what in the model has to change because of it.

**Something new belongs in the model.** The user brings up, or code you read handles, a concept, rule, assumption, responsibility, verification metric or message between bounded contexts that the model doesn't have yet. If it doesn't fit the purpose of the bounded context under discussion, ask whether it belongs in another bounded context, a new one, or whether the purpose has to grow. If it's a new one, propose it as described in **The set of bounded contexts needs to change**. If two bounded contexts would both own it, ask which one does.

**What counts as a rule or an assumption.** When a rule or an assumption fails its test in WHAT-BELONGS, don't step in for it or ask the user about it.

### Bounded contexts

**Something disagrees with a relationship or a message.** What the user says or what the code does disagrees with a Relationship line or a message in a canvas. For example:

- a downstream recorded as conformist translates the upstream's model
- a command is one the receiver can never refuse

Check it against "Relationships" in WHAT-BELONGS, quote the line and ask which is right.

**The strategic classification no longer fits.** The user describes a bounded context in a way that disagrees with its strategic classification or domain roles, like calling it "our main differentiator" when its canvas says `Domain: generic`. Quote the classification and ask whether it has changed.

**The set of bounded contexts needs to change.** Check what the user says and the code you read against the signs in CONTEXT-SIGNS. When you see one, name it with its evidence, like the two meanings of the term, and propose a concrete change:

- For a new bounded context or a split: the new bounded contexts' names and purposes, which terms, business decisions and messages go to each, and which code folders each one owns.
- For a merge: the name and purpose of the result, and how terms that differ between the two get resolved.
- For a removal: where its terms, business decisions and messages go, or that they're dropped.

Once the user agrees, carry it out following CHANGING-CONTEXTS. If the user declines, don't propose the same change again this session unless a new sign appears.

### Code

**The user says how something works.** Find the code that does it and read it. If they disagree, quote both and ask which is right: "Your code lets `Invoice.applyPayment` record several partial payments on one invoice, but you just said customers always pay an invoice in one go. Which is right?" If the code is right, correct the model.

**Code disagrees with the model.** When code you read or write names or handles something differently from the model, like a class named `Bill` where the language says **Invoice**, point it out and nothing more. Don't change the code and don't suggest what to do about it, because only the user knows which one is right and whether reconciling them is worth the effort. Don't rename existing code unless the user asks.

## How to step in

- Stay on a point until you and the user agree or the user sets it aside. Once they set it aside, drop it for the rest of the session unless something new brings it back.
- In the middle of work that isn't about the model, raise the point in one line and keep working. Stop to ask only if the answer changes what you're doing.
- Apply the checks above to what you write too: replies, canvases, code, comments, commit messages and docs. When your own wording fails one, fix it before you send it, without telling the user. Names that already exist in the code fall under **Code disagrees with the model** instead.
