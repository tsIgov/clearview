# Writing canvases

What may go into a canvas, on top of the format in the `load-domain` skill's [CONTEXT-FORMAT.md](../load-domain/CONTEXT-FORMAT.md).

## Terms

A term belongs in the ubiquitous language only if a domain expert would use it when talking about the business. Generic modeling and programming words like type, kind, status, category, data, record, item or entity aren't terms on their own. When the code uses one, name the business concepts it stands for instead. A field like `Invoice.type` with the values `credit` and `debit` usually means the language needs **Credit note** and **Invoice**, not **Invoice type**. When the word stands for no such concepts, qualify it until it has one business meaning, or leave it out. Don't put these words on an "Avoid:" line either, because nobody mistakes them for a term.

A term for a state is named together with the concept it's a state of, like **Overdue invoice** or **Archived account**, not **Overdue** or **Archived** alone. When two concepts can be in the same state, each gets its own term.

A term's word has to fit every member of its concept. List the kinds of things the concept covers and check that a domain expert would use the word for each one. A word that fits only some of them is either the wrong word or a sign of two concepts.

## Business decisions

A rule is key when the business chose it and could have chosen differently, and a domain expert would recognize it as policy. Validation, data integrity checks and technical constraints don't go here or anywhere else in the model. Neither does how the app behaves: where something is shown, what a user can do on a screen, defaults, and which actions are available. Don't record rules that follow directly from a term's definition either, because the definition already says them. For example, leave out "An **invoice**'s amount is a positive number" (validation), "**Open invoices** are listed above paid ones" (app behavior) and "An **overdue invoice** is one past its **due date**" (follows from the definition).

## Assumptions

An assumption goes in only when the design would have to change if it turned out wrong. Assumptions whose failure would only touch implementation details don't go here or anywhere else in the model. Remove an assumption once it's confirmed or broken.

## Open questions

Only questions that pass the test in [CONTEXT-FORMAT.md](../load-domain/CONTEXT-FORMAT.md) go in. Other unsettled questions don't go here or anywhere else in the model. Remove a question once it's settled.

## Messages

Add, remove or rename a message in the sender's and the receiver's canvas at once. If the receiver has no `CONTEXT.md`, add the Relationship line to the sender's outbound communication.

## Relationships

The patterns are defined in the `load-domain` skill's [CONTEXT-MAPPING.md](../load-domain/CONTEXT-MAPPING.md). A relationship has to pass these checks:

- When both sides' patterns are recorded, they must agree with each other. A downstream can't be both conformist and behind an anticorruption layer. A shared kernel or partnership names both sides, not only one.
- The patterns must agree with who shapes the messages. The side whose model defines a message is usually upstream of the side that has to accept it. When it isn't, ask why.
- A conformist downstream uses the upstream's terms. If its canvas defines those concepts differently, something has to translate, which makes it an anticorruption layer. Ask which one it is.

## Using the language

Every business concept a canvas mentions needs a term, including in message names. When a concept has none, add the term in the same change if it passes the test under **Terms**. If it doesn't, reword the text without it.

## The context map

Keep each bounded context's description in `CONTEXT-MAP.md` in step with the purpose section of its canvas, following the `load-domain` skill's [CONTEXT-MAP-FORMAT.md](../load-domain/CONTEXT-MAP-FORMAT.md).

## Renaming

When a bounded context or a term is renamed, update every heading, link and bolded mention of it in every canvas and in `CONTEXT-MAP.md`.
