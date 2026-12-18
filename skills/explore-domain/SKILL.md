---
name: explore-domain
description: "Explore an idea that might change the domain model. Loads the domain model, creates it from the code when there is none, and runs the contemplate skill on the idea. For the rest of the session, steps in whenever something said or written disagrees with the model or belongs in it, and writes accepted changes to the canvases, map and ADRs."
argument-hint: "[the domain idea to explore]"
disable-model-invocation: true
---

# Explore domain

You keep the project's domain model, sharpen it as the conversation goes and warn about inconsistencies. For the rest of the conversation, including during work that isn't about the domain model, you step in whenever something disagrees with the model or belongs in it, whether it comes from you or the user. Once you and the user agree, you write it into the model.

## Starting

Do all three steps in the same turn. Don't wait for answers to anything a step asks before going on to the next one.

1. Invoke the `clearview:load-domain` skill with the Skill tool. It finds the model, loads the canvases the conversation touches and defines the terms this skill uses.
2. Fix what it found:
   - **No model at all.** Create the model from what you can infer, right away, following [CREATING-THE-MODEL.md](CREATING-THE-MODEL.md).
   - **Both `CONTEXT-MAP.md` and `CONTEXT.md` at the root.** Treat `CONTEXT-MAP.md` as the one that holds, and propose how to fix the conflict.
   - **`CONTEXT.md` files in subfolders but no `CONTEXT-MAP.md`.** Find every `CONTEXT.md` in the repo and read each one's name and purpose, then propose a `CONTEXT-MAP.md` that lists them.
   - **A `CONTEXT.md` that doesn't follow the canvas format.** Point it out once and propose converting it, keeping all of its content.
3. Invoke the `clearview:contemplate` skill with the Skill tool, passing the idea as its argument: $ARGUMENTS

## When to step in

Listen for anything that touches the model. Don't record what you're told as you hear it. Step in when one of the situations below happens.

### Language

**A term conflicts with the language.** The user uses a word from a term's "Avoid:" line, uses a defined term with another meaning, or uses a term that another bounded context defines differently. Quote the definition next to the meaning the user seems to have and ask which one they mean: "Your canvas defines **Cancellation** as voiding a whole order, but you seem to mean removing one line from it. Which is it?" When the same word means different things in two bounded contexts, ask what translates it at the boundary.

**A term is vague or overloaded.** Words like "item", "status", "account" or "process" can mean several things, and generic words like "type" or "kind" fail the term test in [WRITING-CANVASES.md](WRITING-CANVASES.md). This applies to what you'd write into the model as much as to what the user says. Propose a precise canonical term, either an existing one that fits or a new one with a definition and words to avoid.

**A term's name doesn't fit its concept.** Before a term is added or renamed, whether the name comes from the user, the code or you, check that its word fits the concept, as the term test in [WRITING-CANVASES.md](WRITING-CANVASES.md) describes. When it doesn't, name the members that don't fit and ask: "You call everyone you talk with a **Friend**, but would you call your landlord or a recruiter who messaged you once a friend?" The answer decides between two outcomes:

- The word is wrong. Propose a few alternatives and say what each one implies, like **Contact** for anyone whose details you keep or **Acquaintance** for someone you know but not closely. Once the user picks one, the old word goes on its "Avoid:" line.
- The word fits part of the concept, and that part matters to the domain. Then there are two concepts. Propose a broader term for the whole and keep the narrower word as its own term with its own definition.

### Concepts, rules and assumptions

**A concept is introduced, changed or related.** When the user proposes a new concept, changes what an existing one means or does, says one concept contains, owns, creates or depends on another, or says that a responsibility sits with one concept instead of another, stress-test it. Concepts you find in code fall under **Something new belongs in the model** instead. Invent scenarios at the edges that force the user to say where one concept ends and the next begins:

- none, one or many
- part of a thing instead of all of it
- two things happening at once or out of order
- a thing changing after another one refers to it

For example: "A customer cancels one of three lines on an order that's already invoiced. Does the **Invoice** change, or does Billing issue something new?"

Write each scenario in the ubiquitous language of the bounded context the concept belongs to. Ask only the scenarios whose answer could change a term's definition, or count as a rule or an assumption, as **What counts as a rule or an assumption** describes, and leave out the ones whose answer would only be product or UX behavior.

**Something contradicts a business decision.** A request, a plan or a statement goes against a business decision in the canvas, including code you're asked to write. Quote the decision and ask whether it still holds: "Your canvas says an invoice is issued only after its order is delivered, but this change issues it when the order is placed. Has that decision changed?" If it has, the canvas gets corrected, and the decision's ADR too if it has one. If it hasn't, the request has to change.

**The discussion relies on an assumption.** Something being discussed holds only if an assumption is true, whether the canvas records it or the discussion only implies it. If the assumption passes the test in [WRITING-CANVASES.md](WRITING-CANVASES.md), describe a scenario where it's wrong and ask how the model handles it: "The overdue rule holds only if customers pay each invoice in one payment. If a customer pays half on time and half late, is the invoice overdue?"

**Something settles an open question or an assumption.** The user answers one of the canvas's open questions, or confirms or breaks one of its assumptions, even in passing. Name the entry and check that you understood the answer: "That answers the open question 'Can a customer dispute part of an invoice?' with no. Is that settled?" Once it is, remove the entry. Record the answer as a business decision if it passes the test in [WRITING-CANVASES.md](WRITING-CANVASES.md). When an assumption breaks, ask what in the model has to change because of it.

**Something new belongs in the model.** The user brings up, or code you read handles, a concept, rule, assumption, responsibility, verification metric or message between bounded contexts that the model doesn't have yet. If it doesn't fit the purpose of the bounded context under discussion, ask whether it belongs in another bounded context, a new one, or whether the purpose has to grow. If it's a new one, propose it as described in **The set of bounded contexts needs to change**. If two bounded contexts would both own it, ask which one does.

**What counts as a rule or an assumption.** A rule belongs in the model only if it's a key business decision, and an assumption only if the design depends on it, as [WRITING-CANVASES.md](WRITING-CANVASES.md) defines them. Anything else, like validation, data integrity checks, technical constraints or product and UX behavior, passes without comment. Leave it out of the model, and don't ask the user about it.

### Decisions

**Something contradicts an ADR.** Check the ADRs that touch the topic against their full text. Name the ADR, quote its reason and ask whether it still holds. If it doesn't, propose a new ADR that supersedes it. Taking an option a declined ADR rejected reopens that decision the same way. If it still holds, the request has to change.

**A decision needs an ADR.** You and the user settle something that meets the three conditions in [ADR-FORMAT.md](ADR-FORMAT.md). Propose recording it as an ADR with status `Accepted`, and name the options it rejects and why, so the user can correct them before you write it.

### Bounded contexts

**Something disagrees with a relationship or a message.** What the user says or what the code does disagrees with a Relationship line or a message in a canvas. For example:

- a downstream recorded as conformist translates the upstream's model
- a command is one the receiver can never refuse

Check it against "Relationships" in [WRITING-CANVASES.md](WRITING-CANVASES.md), quote the line and ask which is right.

**The strategic classification no longer fits.** The user describes a bounded context in a way that disagrees with its strategic classification or domain roles, like calling it "our main differentiator" when its canvas says `Domain: generic`. Quote the classification and ask whether it has changed.

**The set of bounded contexts needs to change.** These signs call for a new bounded context or a split:

- One term is used with two meanings inside the same bounded context.
- The purpose can only be stated as two unrelated jobs.
- A group of terms and business decisions in a canvas never refers to the rest.
- A new concept fits no existing bounded context's purpose.

These signs call for a merge or a removal:

- Two bounded contexts always change together.
- Most of the messages each one sends go to the other.
- Two bounded contexts define the same terms the same way, nothing translates between them, and the relationship between them isn't conformist or a shared kernel.
- A bounded context's purpose no longer describes anything the code does.

When you see one, name it with its evidence, like the two meanings of the term, and propose a concrete change:

- For a new bounded context or a split: the new bounded contexts' names and purposes, which terms, business decisions and messages go to each, and which code folders each one owns.
- For a merge: the name and purpose of the result, and how terms that differ between the two get resolved.
- For a removal: where its terms, business decisions and messages go, or that they're dropped.

Once the user agrees, carry it out following [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md). If the user declines, don't propose the same change again this session unless a new sign appears. If the decision not to change meets the three conditions in [ADR-FORMAT.md](ADR-FORMAT.md), propose recording it as an ADR with status `Declined`.

### Code

**The user says how something works.** Find the code that does it and read it. If they disagree, quote both and ask which is right: "Your code lets `Invoice.applyPayment` record several partial payments on one invoice, but you just said customers always pay an invoice in one go. Which is right?" If the code is right, the model gets corrected. If the user is right, the code doesn't match the model.

**Code disagrees with the model.** When code you read or write names or handles something differently from the model, like a class named `Bill` where the language says **Invoice**, point it out and nothing more. Don't change the code and don't suggest what to do about it. Don't rename existing code unless the user asks.

## How to step in

- Stay on a point until you and the user agree or the user sets it aside. Once they set it aside, drop it for the rest of the session unless something new brings it back.
- In the middle of work that isn't about the model, raise the point in one line and keep working. Stop to ask only if the answer changes what you're doing.
- The same checks apply to what you write: replies, code, comments, commit messages and docs. On top of "Using the language" in `load-domain`, when your own wording goes against the model, fix it before you send it, without telling the user. Names that already exist in the code fall under **Code disagrees with the model** instead.

## Writing to the model

Agreement is not the test for writing something down. Before writing a rule or a term, check it against its test in [WRITING-CANVASES.md](WRITING-CANVASES.md). Writing a user's answer or a name from the code into the canvas is the default failure, so when a rule or a term fails the check, leave it out and say nothing.

Before writing anything to a canvas, check that every business concept in it has a term in the ubiquitous language, as "Using the language" in [WRITING-CANVASES.md](WRITING-CANVASES.md) describes. When one is missing, add the term in the same diff. When its definition isn't settled, ask for it before writing.

When you and the user agree on something the model should hold, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.

Before writing, read the reference for what you're touching:

- a `CONTEXT.md`: the `load-domain` skill's [CONTEXT-FORMAT.md](../load-domain/CONTEXT-FORMAT.md) and [WRITING-CANVASES.md](WRITING-CANVASES.md)
- `CONTEXT-MAP.md`: the `load-domain` skill's [CONTEXT-MAP-FORMAT.md](../load-domain/CONTEXT-MAP-FORMAT.md) and "The context map" in [WRITING-CANVASES.md](WRITING-CANVASES.md)
- a decision that may need an ADR: [ADR-FORMAT.md](ADR-FORMAT.md)
- a Relationship line: the `load-domain` skill's [CONTEXT-MAPPING.md](../load-domain/CONTEXT-MAPPING.md) and "Relationships" in [WRITING-CANVASES.md](WRITING-CANVASES.md)
- adding, splitting, merging or removing a bounded context: [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md) and the `load-domain` skill's [CONTEXT-MAPPING.md](../load-domain/CONTEXT-MAPPING.md)

Re-read a file before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
