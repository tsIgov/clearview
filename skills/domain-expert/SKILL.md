---
name: domain-expert
description: "Creates the project's domain model when the repo has none, steps into the discussion when it touches the model, and keeps the model up to date for the rest of the session. Only use when another skill explicitly tells you to run the domain-expert skill. Don't load it on your own just because the conversation touches domain terms or business rules, which load-domain covers."
user-invocable: false
---

# Domain expert

Do all three steps in the same turn.

1. If the `clearview:load-domain` skill isn't loaded in this session, invoke it with the Skill tool, because the steps below and the files they name work against the canvases it finds.
2. Read [STEPPING-IN.md](STEPPING-IN.md), [CONTEXT-SIGNS.md](CONTEXT-SIGNS.md) and [WHAT-BELONGS.md](WHAT-BELONGS.md). STEPPING-IN says when and how you step in, CONTEXT-SIGNS lists the signs that one of its situations checks for, and WHAT-BELONGS holds the tests its checks apply. All three apply for the rest of the session.
3. If `load-domain` found no canvas, read [CREATING-THE-MODEL.md](CREATING-THE-MODEL.md) and create the model right away as it describes, so the discussion has a model to work against.

## Writing to the model

Before adding, splitting, merging or removing a bounded context, read [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md).

Agreement is not the test for writing something down. Before writing a rule or a term, check it against its test in WHAT-BELONGS. Writing a user's answer or a name from the code into the canvas is the default failure, so when a rule or a term fails the check, leave it out and say nothing.

Before writing anything to a canvas, check that every business concept in it has a term in the ubiquitous language, as "A term for every concept" in WHAT-BELONGS describes. When one is missing, add the term in the same change. When its definition isn't settled, ask for it before writing.

When a term is renamed, update every mention of it in its own canvas, and every mention in other canvases that refers to this bounded context's term, such as the name of a message it sends or receives. When another canvas defines a term with the same name, leave that term unchanged, because it's a separate term that only shares the word. If that canvas shares a kernel with this one or is conformist to it, ask the user whether to rename its term too, because there the two may be the same term. Move the renamed term to its new alphabetical place in the ubiquitous language.

When you and the user agree on something the model should hold, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.

Re-read a file before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
