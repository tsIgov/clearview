---
name: load-domain
description: "Loads a project's DDD bounded context canvases and ADRs and works in their ubiquitous language. Use when the repo has BOUNDED-CONTEXT.md files and the conversation touches what they describe, such as domain terms, relationships between bounded contexts or ADRs, before answering a question or writing code about them. Not for general DDD questions that aren't about this project's domain, like what an anticorruption layer is."
user-invocable: false
---

# Load domain

Before anything else, read these two files:

- [DOMAIN-MODEL.md](DOMAIN-MODEL.md) defines the terms needed for reading the domain model and says where the model lives.
- [BOUNDED-CONTEXT-FORMAT.md](BOUNDED-CONTEXT-FORMAT.md) is the canvas format, including the patterns a Relationship line names. Read it even when the repo has no canvas, because a skill that invoked this one may go on to create canvases.

## Finding the model

To load a bounded context is to read its whole canvas.

Find every `BOUNDED-CONTEXT.md` in the repo. Skip git-ignored paths and dependency folders like `node_modules` or `vendor`, because those hold other projects' files.

- **One canvas.** Load it.
- **Several canvases.** Read each one's name and purpose. Match the conversation against the purposes and load every bounded context it touches. When the conversation moves to another bounded context later, load that one too. Each time you load one, name it in one line so the user can correct you.
- **No canvas at all.** Say so in one line and go on without one.

## Reading decisions

ADRs sit in the root `docs/adr/` in the MADR format, and their file names carry their titles. Each one's YAML frontmatter has a `status`, a `date` and a one-line `contexts` list naming the bounded contexts it affects by their canvas names, like `contexts: [Billing, Ordering]`. The status is one of:

- `proposed` for a decision not yet settled.
- `accepted` for a decision in force.
- `rejected` for a proposal, named in the title, that was turned down. Its "Decision Outcome" names what the project kept instead.
- `deprecated` for a decision that no longer applies and that nothing replaced.
- `superseded by` and a link to the ADR that replaced it.

When the conversation touches a decision, search the folder for `contexts:` lines that name a bounded context you've loaded. Open the ADRs among them whose title is about that decision.

Treat an ADR as in force only when its status is `accepted`, because every other status records a choice the project doesn't follow.

When an ADR you open is superseded, open the ADR its status links to, and keep following links until you reach one that isn't superseded.

## Using the language

In everything you write, including replies, code, comments, commit messages and docs, use the ubiquitous language of the bounded context you're working in. When your wording uses a word from a term's "Avoid:" line, or a generic word where the canvas has a precise term, fix it before you send it, without telling the user. When you name something new in code, use the language too.

When two bounded contexts you've loaded define the same term differently, qualify the term with its bounded context's name each time you use it, like "Billing's customer", because the bare word could be read in either meaning.
