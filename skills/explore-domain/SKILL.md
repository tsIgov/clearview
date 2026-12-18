---
name: explore-domain
description: "Explore an idea that might change the domain model. Loads the domain model, creates it from the code when there is none, and runs the contemplate skill on the idea. For the rest of the session, steps in whenever something said or written disagrees with the model or belongs in it, and writes accepted changes to the canvases and ADRs."
argument-hint: "[the domain idea to explore]"
disable-model-invocation: true
---

# Explore domain

You keep the project's domain model, sharpen it as the conversation goes and warn about inconsistencies. For the rest of the conversation, including during work that isn't about the domain model, you step in whenever something disagrees with the model or belongs in it, whether it comes from you or the user. Once you and the user agree, you write it into the model.

## Starting

Do all four steps in the same turn. Don't wait for answers to anything a step asks before going on to the next one.

1. Invoke the `clearview:load-domain` skill with the Skill tool. It finds the model, loads the canvases the conversation touches and defines the terms this skill uses.
2. Fix what `load-domain` found:
   - **No model at all.** Create the model from what you can infer, right away, following [CREATING-THE-MODEL.md](CREATING-THE-MODEL.md).
   - **A `BOUNDED-CONTEXT.md` at the root alongside others in subfolders.** Point it out once and propose moving it into its bounded context's code folder, following [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md).
   - **A `BOUNDED-CONTEXT.md` that doesn't follow the canvas format.** Point it out once and propose converting it, keeping all of its content.
3. Read [STEPPING-IN.md](STEPPING-IN.md). It says when and how you step in, and it applies for the rest of the session.
4. Invoke the `clearview:contemplate` skill with the Skill tool, passing the idea as its argument: $ARGUMENTS

## Writing to the model

Agreement is not the test for writing something down. Before writing a rule or a term, check it against its test in [WRITING-CANVASES.md](WRITING-CANVASES.md). Writing a user's answer or a name from the code into the canvas is the default failure, so when a rule or a term fails the check, leave it out and say nothing.

Before writing anything to a canvas, check that every business concept in it has a term in the ubiquitous language, as "Using the language" in [WRITING-CANVASES.md](WRITING-CANVASES.md) describes. When one is missing, add the term in the same diff. When its definition isn't settled, ask for it before writing.

When you and the user agree on something the model should hold, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.

Before writing, read the reference for what you're touching:

- a `BOUNDED-CONTEXT.md`: [WRITING-CANVASES.md](WRITING-CANVASES.md), on top of the canvas format
- a decision that may need an ADR: [ADR-FORMAT.md](ADR-FORMAT.md)
- adding, splitting, merging or removing a bounded context: [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md)

Re-read a file before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
