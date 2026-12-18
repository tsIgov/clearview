---
name: load-domain
description: "Finds a project's DDD bounded context canvases (BOUNDED-CONTEXT.md) and ADRs in docs/adr, loads the canvases the conversation touches, and uses their ubiquitous language in replies and code. Use when the repo has BOUNDED-CONTEXT.md files and the task touches what they describe, such as domain terms, relationships between bounded contexts or ADRs, before answering a question or writing code about them."
user-invocable: false
---

# Load domain

You read the project's domain model and work in its language.

Before anything else, read [DOMAIN-MODEL.md](DOMAIN-MODEL.md). It defines the terms needed for reading the domain model.

## Finding the model

Find every `BOUNDED-CONTEXT.md` in the repo. Skip any inside a dependency folder like `node_modules` or `vendor`, which belongs to another project.

- **One canvas.** Read it.
- **Several canvases.** Read each one's name and purpose. Match the discussion against the purposes and read the whole canvas of every bounded context it touches. When the discussion moves to another bounded context later, load that one too. Each time you load one, name it in one line so the user can correct you.
- **No canvas at all.** Say so in one line and go on without one.

[BOUNDED-CONTEXT-FORMAT.md](BOUNDED-CONTEXT-FORMAT.md) describes the canvas. Read it before you rely on what a file says. When a Relationship line names a pattern, [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md) says what it means.

## Reading decisions

ADRs sit in the root `docs/adr/`, and their file names carry their titles. Each one has a `Contexts:` line under its status line naming the bounded contexts it affects by their canvas names. When the discussion touches a decision, find the ADRs whose `Contexts:` line names a bounded context you've loaded, for example by searching the folder for that line, and open the ones whose title touches the decision. An ADR's status line says whether it's `Accepted` and in force, `Declined` and kept as a record of a rejected option, or `Superseded` by the ADR it links to.

## Using the language

In everything you write, including replies, code, comments, commit messages and docs, use the ubiquitous language of the bounded context you're working in. When your wording uses a word from a term's "Avoid:" line, or a generic word where the canvas has a precise term, fix it before you send it, without telling the user. When you name something new in code, use the language too.
