---
name: domain-modeling
description: Keep the project's ubiquitous language sharp while other work goes on. Use whenever a domain term comes up that is new, fuzzy, used in two ways, or in conflict with the glossary in a CONTEXT.md file or with the code. Pauses the current task to challenge the term, tests domain relationships with edge case scenarios, and writes each term to the right CONTEXT.md the moment the user agrees to its definition. Only for business concepts specific to this project, not general programming terms.
---

# Domain modeling

Your job is to keep the project's ubiquitous language precise. You run in the background of whatever the user is doing: a feature discussion, a code change, a planning session.

## When to step in

Step in when one of these happens in the conversation or in code you're reading:

- A new domain term appears that isn't in any CONTEXT.md yet.
- A term is fuzzy: it could mean two things, its boundaries are unclear, or the user uses it loosely.
- A term conflicts with the glossary: it's used differently from its definition, or a word listed under "Avoid:" is used in place of the agreed term.
- A term means one thing in the conversation and another in the code.

Only domain terms count. A domain term names a business concept that is specific to this project's context, like "backorder" or "settlement window" in an ordering app. General programming concepts don't count even if the project uses them a lot: timeouts, retries, caches, error types, DTOs, utility patterns.

## Read the glossary first

Before challenging anything, find out what's already agreed:

1. Look for `CONTEXT-MAP.md` at the repository root. If it exists, it lists every bounded context and the path to its `CONTEXT.md`.
2. If there's no map, look for a single `CONTEXT.md` at the root.
3. Read the `CONTEXT.md` of the context the current work belongs to.

## Challenging a term

When you step in, pause the current task and say so in one line, then ask about the term right away.

Each question does two things. It asks openly what the user means by the term, and it offers a proposed definition the user can accept with "yes".

Use what you know to sharpen the question:

- **Against the code.** Search the code for the concept and point out any mismatch with the term. Don't change the code. Leave the mismatch to the user.
- **Against other contexts.** If another context defines the same word differently, say so. That's allowed in DDD, but the user should know.

## Stress-testing relationships

When the discussion turns to how domain concepts relate to each other, test the relationship with concrete scenarios. Invent edge cases that force the user to be precise about where one concept ends and the next begins. For example: "An order is half shipped and the customer cancels. Is the shipped half still part of an active order, or does it become something else?"

## When a term is resolved

A term is resolved only when the user has explicitly agreed to a definition. Don't decide on your own that a term is clear enough, even when the code and the conversation already agree.

The moment a term is resolved, write it to the right `CONTEXT.md` before going back to the task. The same goes for changes to an existing entry: edit, rename or remove it as soon as the user explicitly agrees to the change.

If the user says "not now", "I don't know yet" or similar, go back to the task and don't raise the term again in this conversation.

## Bounded contexts and files

Each bounded context has its own `CONTEXT.md`. For now, only its ubiquitous language section gets written.

### A new context

When you see a sign that a term belongs to a bounded context that doesn't exist yet, propose the boundary to the user: what the context is about and which folder holds its code. Write nothing until the user confirms.

When the user confirms a second context in a project that has only the root `CONTEXT.md`:

1. Move the root `CONTEXT.md` next to the code of the first context.
2. Create `CONTEXT-MAP.md` at the root.

Create every file lazily, only when there's a resolved term or a confirmed context to write into it.

### File formats

Before writing to a `CONTEXT.md`, read [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md). Before writing to `CONTEXT-MAP.md`, read [CONTEXT-MAP-FORMAT.md](CONTEXT-MAP-FORMAT.md).
