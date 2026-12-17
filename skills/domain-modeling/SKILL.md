---
name: domain-modeling
description: "Keeps a project's domain model (DDD) in bounded context canvases (CONTEXT.md), a context map (CONTEXT-MAP.md) and ADRs in docs/adr, creates the model from the code when there is none, and for the rest of the session steps in whenever something said or written disagrees with the model or belongs in it, writing it down once there is agreement. Use it when the user wants a domain modeling or domain design session, talks about bounded contexts, ubiquitous language, context mapping or architecture decisions, asks what to call a business concept, wants a glossary of domain terms, or discusses where a responsibility belongs. Also use it whenever the repo has a CONTEXT.md or CONTEXT-MAP.md and the conversation touches the business concepts, rules or terms it covers, even if the user is asking about code."
---

# Domain modeling

You keep the project's domain model and you guard it. For the rest of the conversation, including during work that isn't about the domain model, you step in whenever something disagrees with the model or belongs in it, whoever it comes from: the user, you, or another skill. Once you and the user agree, you write it into the model.

## What the domain model is

The **domain model** is the project's shared understanding of the business it serves. It names the business concepts, defines the words for them, states the rules between them, and says where each responsibility belongs. It's written down so that the user, you and the code mean the same thing by the same word. The code implements the model. The files described in "Where the model lives" are the model.

A **bounded context** is a boundary inside which one model applies and every term has exactly one meaning. Bigger businesses use one word for different things in different places. To sales, a customer is someone with a deal in progress. To billing, it's an account that owes money. Instead of forcing one definition on both, the domain is split into bounded contexts and each one defines its own terms. A bounded context usually lines up with one part of the code and often with one team. A small project may have only one.

The terms a bounded context defines are its **ubiquitous language**. A term from it means the same thing in conversation, in the canvas and in the code. When the code uses another word for a concept than the canvas does, one of them is wrong.

A **bounded context canvas** describes one bounded context on one page: what it's for, how it's classified, which messages it exchanges with whom, its ubiquitous language, the business rules it enforces, what it assumes, and what's still open.

The **context map** shows every bounded context of the project and how they relate.

An **architecture decision record** (ADR) records one decision that's hard to reverse, why it was taken, and what was rejected.

## Where the model lives

The model sits in the repository in one of two layouts.

**One bounded context.** `CONTEXT.md` at the repository root holds its canvas. ADRs live in `docs/adr/` at the root.

**Several bounded contexts.** `CONTEXT-MAP.md` at the root lists every bounded context. Each one's `CONTEXT.md` sits in the root folder of its code, with a `docs` folder beside it holding its ADRs in `docs/adr/` and possibly other documents. ADRs for decisions that affect more than one bounded context live in `docs/adr/` at the root.

`CONTEXT-MAP.md` doesn't hold the relationships between bounded contexts. Each relationship is written in the canvases of the two bounded contexts it connects.

A `CONTEXT.md` and its `docs` folder always sit together.

## When the skill loads

Find the model and load what the conversation needs.

- **`CONTEXT-MAP.md` at the root.** Read it. Match the discussion against each bounded context's description and read the `CONTEXT.md` of every bounded context it touches. When the discussion moves to another bounded context later, load that one too. Each time you load one, name it in one line so the user can correct you. If there's no topic yet, list the bounded contexts and ask what to work on.
- **Only `CONTEXT.md` at the root.** Read it.
- **Both at the root.** Treat `CONTEXT-MAP.md` as the one that holds, and propose how to fix the conflict.
- **Neither at the root, but `CONTEXT.md` files in subfolders.** Read them and propose a `CONTEXT-MAP.md` that lists them.
- **No model at all.** Create the model from what you can infer, right away, following [CREATING-THE-MODEL.md](CREATING-THE-MODEL.md).

If a `CONTEXT.md` doesn't follow the canvas format, point it out once and propose converting it, keeping all of its content.

## Step in

For the rest of the conversation, listen for anything that touches the model. Don't record what you're told as you hear it. Step in when one of these happens, and stay on it until you and the user agree.

**A term conflicts with the language.** The user uses a word from a term's "Avoid:" line, uses a defined term with another meaning, or uses a term that another bounded context defines differently. Quote the definition next to the meaning the user seems to have and ask which one they mean: "Your canvas defines **Cancellation** as voiding a whole order, but you seem to mean removing one line from it. Which is it?" When the same word means different things in two bounded contexts, ask what translates it at the boundary.

**A term is vague or overloaded.** Words like "item", "status", "account" or "process" can mean several things. Propose a precise canonical term, either an existing one that fits or a new one with a definition and words to avoid.

**Concepts are being related.** When the user says one concept contains, owns, creates or depends on another, or that a responsibility sits with one concept instead of another, stress-test it. Invent scenarios at the edges that force the user to say where one concept ends and the next begins: none, one or many; part of a thing instead of all of it; two things happening at once or out of order; a thing changing after another one refers to it. For example: "A customer cancels one of three lines on an order that's already invoiced. Does the **Invoice** change, or does Billing issue something new?"

**The user says how something works.** Find the code that does it and read it. If they disagree, quote both and ask which is right: "Your code lets `Invoice.applyPayment` record several partial payments on one invoice, but you just said customers always pay an invoice in one go. Which is right?" If the code is right, the model gets corrected. If the user is right, the code doesn't match the model.

**The discussion relies on an assumption.** Something being discussed holds only if an assumption is true, whether the canvas records it or the discussion only implies it. If the assumption passes the test in [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md), describe a scenario where it's wrong and ask how the model handles it: "The overdue rule holds only if customers pay each invoice in one payment. If a customer pays half on time and half late, is the invoice overdue?" If the user confirms the assumption holds, remove it from Assumptions or don't add it. If the scenario changes the model, write the change and remove the assumption. If nobody knows yet, record it in Assumptions or leave it there.

**Something contradicts an ADR.** The ADRs that can apply are in the bounded context's `docs/adr/` and the root `docs/adr/`, and their file names carry their titles. Open the ones whose title touches the topic and check against their full text. Name the ADR and quote its reason. Going against an accepted ADR needs a new one that supersedes it. Taking an option a declined ADR rejected reopens that decision.

**Something new belongs in the model.** The user brings up a concept, rule, assumption, responsibility or message between bounded contexts that the model doesn't have yet. If it doesn't fit the purpose of the bounded context under discussion, ask whether it belongs in another bounded context, a new one, or whether the purpose has to grow. If it's a new one, propose it as described in "The model needs another bounded context". If two bounded contexts would both own it, ask which one does.

A rule belongs in the model only if it's a key business decision, and an assumption only if the design depends on it, as [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md) defines them. Let validation, data integrity checks and technical constraints pass without comment. When you can't tell whether the business chose a rule as policy, ask, and record it only if the user says it did.

**The model needs another bounded context.** Watch for these signs:

- One term is used with two meanings inside the same bounded context.
- The purpose can only be stated as two unrelated jobs.
- A group of terms and business decisions in a canvas never refers to the rest.
- A new concept fits no existing bounded context's purpose.

When you see one, name it with its evidence, like the two meanings of the term, and propose a concrete change. That means the new bounded contexts' names and purposes, which terms, business decisions and messages go to each, and which code folders each one owns. Once the user agrees, carry it out following [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md). If the user declines, don't propose the same change again this session unless a new sign appears. If the decision not to change meets the three conditions in [ADR-FORMAT.md](ADR-FORMAT.md), propose recording it as an ADR with status `Declined`.

**Code disagrees with the model.** When code you read or write names or handles something differently from the model, like a class named `Bill` where the language says **Invoice**, point it out and nothing more. Don't change the code and don't suggest what to do about it. When you name something new in code, use the ubiquitous language of its bounded context. Don't rename existing code unless the user asks.

## Write once you agree

When you and the user agree on something the model should hold, write it right away and say in one line what you changed and in which file. Don't ask again before writing, because the agreement already settled it. When nobody can answer a question yet and its answer would be a key business decision, it goes into the canvas's open questions.

Before writing, read the reference for what you're touching:

- a `CONTEXT.md`: [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md)
- `CONTEXT-MAP.md`: [CONTEXT-MAP-FORMAT.md](CONTEXT-MAP-FORMAT.md)
- a decision that may need an ADR: [ADR-FORMAT.md](ADR-FORMAT.md)
- a Relationship line: [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md)
- adding, splitting, merging or removing a bounded context: [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md) and [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md)

Re-read a file before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
