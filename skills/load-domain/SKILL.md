---
name: load-domain
description: "Loads a project's DDD bounded context canvases and works in their ubiquitous language. Use when the repo has BOUNDED-CONTEXT.md files and the conversation touches what they describe, such as domain terms, relationships between bounded contexts or business decisions, before answering a question or writing code about them. Not for general DDD questions that aren't about this project's domain, like what an anticorruption layer is."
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

## Using the language

In everything you write, including replies, code, comments, commit messages and docs, use the ubiquitous language of the bounded context you're working in. When your wording uses a word from a term's "Avoid:" line, or a generic word where the canvas has a precise term, fix it before you send it, without telling the user. When you name something new in code, use the language too.

When two bounded contexts you've loaded define the same term differently, qualify the term with its bounded context's name each time you use it, like "Billing's customer", because the bare word could be read in either meaning.
