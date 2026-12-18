---
name: load-domain
description: "Reads a project's domain model (DDD) from its bounded context canvases (CONTEXT.md), context map (CONTEXT-MAP.md) and ADRs in docs/adr, loads the canvases the conversation touches, and uses their ubiquitous language in replies and code. Only use when another skill explicitly tells you to run the load-domain skill. Don't load it on your own just because the conversation touches the domain or the repo has a CONTEXT.md."
user-invocable: false
---

# Load domain

You read the project's domain model and work in its language.

Before anything else, read [DOMAIN-MODEL.md](DOMAIN-MODEL.md). It defines the terms needed for reading the domain model.

## Finding the model

- **`CONTEXT-MAP.md` at the root.** Read it. Match the discussion against each bounded context's description and read the `CONTEXT.md` of every bounded context it touches. When the discussion moves to another bounded context later, load that one too. Each time you load one, name it in one line so the user can correct you.
- **Only `CONTEXT.md` at the root.** Read it.
- **Both at the root.** Treat `CONTEXT-MAP.md` as the one that holds, and say in one line that both exist.
- **Neither at the root, but `CONTEXT.md` files in subfolders.** Find every `CONTEXT.md` in the repo, read each one's name and purpose, and use them the way you'd use the map's descriptions. Say in one line that there's no `CONTEXT-MAP.md` listing them.
- **No model at all.** Say so in one line and go on without one.

[CONTEXT-MAP-FORMAT.md](CONTEXT-MAP-FORMAT.md) describes the map and [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md) the canvas. Read them before you rely on what a file says. When a Relationship line names a pattern, [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md) says what it means.

## Reading decisions

ADRs sit in each bounded context's `docs/adr/` and in the root `docs/adr/`, and their file names carry their titles. When the discussion touches a decision, open the ones whose title touches it. An ADR's status line says whether it's `Accepted` and in force, `Declined` and kept as a record of a rejected option, or `Superseded` by the ADR it links to.

## Using the language

In everything you write, including replies, code, comments, commit messages and docs, use the ubiquitous language of the bounded context you're working in. When your wording uses a word from a term's "Avoid:" line, or a generic word where the canvas has a precise term, fix it before you send it, without telling the user. When you name something new in code, use the language too.
