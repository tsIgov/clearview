---
name: explore-domain
description: "Explores an idea that might change the project's domain model, and keeps the model up to date for the rest of the session."
argument-hint: "[the domain idea to explore]"
disable-model-invocation: true
---

# Explore domain

## Starting

Do all five steps in the same turn. Don't wait for answers to anything a step asks before going on to the next one.

1. Invoke the `clearview:load-domain` skill with the Skill tool. It finds the model, loads the canvases the conversation touches and defines the terms this skill uses.
2. Invoke the `clearview:facilitator` skill with the Skill tool, so every question the later steps raise goes through it.
3. Read [STEPPING-IN.md](STEPPING-IN.md). It says when and how you step in, and it applies for the rest of the session.
4. Fix what `load-domain` found:
   - **No model at all.** Create the model from what you can infer, right away, following [CREATING-THE-MODEL.md](CREATING-THE-MODEL.md).
   - **A `BOUNDED-CONTEXT.md` at the root alongside others in subfolders.** Point it out once and propose moving it into its bounded context's code folder, following [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md).
   - **A `BOUNDED-CONTEXT.md` that doesn't follow the canvas format.** Point it out once and propose converting it, keeping all of its content.
5. Invoke the `clearview:product-manager` skill with the Skill tool, passing the idea as its argument: $ARGUMENTS

## Writing to the model

Before writing, read the reference for what you're touching:

- a `BOUNDED-CONTEXT.md`: [WHAT-BELONGS.md](WHAT-BELONGS.md), on top of the canvas format
- a decision that may need an ADR: [ADR-FORMAT.md](ADR-FORMAT.md)
- adding, splitting, merging or removing a bounded context: [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md)

Agreement is not the test for writing something down. Before writing a rule or a term, check it against its test in WHAT-BELONGS. Writing a user's answer or a name from the code into the canvas is the default failure, so when a rule or a term fails the check, leave it out and say nothing.

Before writing anything to a canvas, check that every business concept in it has a term in the ubiquitous language, as "A term for every concept" in WHAT-BELONGS describes. When one is missing, add the term in the same change. When its definition isn't settled, ask for it before writing.

When a term is renamed, update every mention of it in every canvas, and move it to its new alphabetical place in the ubiquitous language.

When you and the user agree on something the model should hold, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.

Re-read a file before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
