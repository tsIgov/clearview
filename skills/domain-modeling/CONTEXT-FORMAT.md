# CONTEXT.md format

A `CONTEXT.md` holds one bounded context canvas, following the [ddd-crew bounded context canvas](https://github.com/ddd-crew/bounded-context-canvas).

Every `CONTEXT.md` contains all sections below, in this order. A section with nothing settled yet stays as its heading only.

```markdown
# Billing

## Purpose

Turns delivered **orders** into **invoices** and tracks whether **customers** have paid them.

## Strategic classification

- Domain: supporting
- Business model: revenue
- Evolution: custom built

## Domain roles

- Execution model

## Inbound communication

### Ordering

- Relationship: Ordering is upstream with an open host service. Billing is downstream with an anticorruption layer.
- Messages:
  - Event: OrderDelivered

### Customer portal

- Relationship: Billing is upstream with an open host service.
- Messages:
  - Query: OpenInvoicesForCustomer
  - Command: PayInvoice

## Outbound communication

### Notifications

- Relationship: Billing is upstream with a published language. Notifications is downstream and conformist.
- Messages:
  - Event: InvoiceIssued
  - Event: InvoiceOverdue

## Ubiquitous language

**Customer**

A person or company that Billing sends **invoices** to and collects money from.

Avoid: client

**Order**

A purchase by a **customer** that Ordering has reported as delivered. Billing keeps only what it needs to invoice it.

**Invoice**

A request for a **customer** to pay for one **order**.

Avoid: bill, statement

**Due date**

The last day a **customer** can pay an **invoice** on time.

Avoid: deadline

**Overdue invoice**

An **invoice** that's still unpaid after its **due date**.

## Business decisions

- An **invoice** is issued only after its **order** is delivered.
- An **invoice**'s **due date** is 30 days after it's issued.

## Assumptions

- A **customer** pays each **invoice** in full at once.

## Verification metrics

- Share of **invoices** paid by their **due date**.

## Open questions

- Can a **customer** dispute part of an **invoice**?
```

## Sections

**Name.** The top heading is the bounded context's name, the same one `CONTEXT-MAP.md` uses.

**Purpose.** What the bounded context does for the business, in a few sentences.

**Strategic classification.** Three values:

- Domain: core, supporting or generic.
- Business model: revenue, engagement, compliance or cost reduction.
- Evolution: genesis, custom built, product or commodity.

**Domain roles.** The roles the bounded context plays, like specification model, execution model, analysis, gateway or draft.

**Inbound communication.** One subsection per collaborator that sends messages to this bounded context: another bounded context, a frontend, an external system, or users acting directly. Each has:

- Relationship: which side is upstream and which is downstream, and the pattern each side takes, from [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md).
- Messages: each one labeled as one of these kinds:
  - Command: asks the receiver to do something, and the receiver can refuse.
  - Query: asks for information and changes nothing.
  - Event: announces something that already happened, so it's named in the past tense, like `OrderDelivered`.

**Outbound communication.** One subsection per collaborator this bounded context sends messages to, with its messages labeled the same way. The relationship is recorded in the receiving bounded context's inbound communication. If the receiver has no `CONTEXT.md`, add the Relationship line here. Every message between two bounded contexts appears in both canvases, under the sender's outbound and the receiver's inbound communication, with the same name and kind. Add, remove or rename it in both at once.

**Ubiquitous language.** One entry per term:

- The term in bold on its own line.
- A one or two sentence definition of what the thing is. Bold other terms only when they're defined in the same `CONTEXT.md`.
- An "Avoid:" line with words not to use in its place, when there are any.

A term for a state is named together with the concept it's a state of, like **Overdue invoice** or **Archived account**, not **Overdue** or **Archived** alone. When two concepts can be in the same state, each gets its own term.

A term belongs here only if a domain expert would use it when talking about the business. Generic modeling and programming words like type, kind, status, category, data, record, item or entity aren't terms on their own. When the code uses one, name the business concepts it stands for instead. A field like `Invoice.type` with the values `credit` and `debit` usually means the language needs **Credit note** and **Invoice**, not **Invoice type**. When the word stands for no such concepts, qualify it until it has one business meaning, or leave it out. Don't put these words on an "Avoid:" line either, because nobody mistakes them for a term.

**Business decisions.** The key business decisions the bounded context enforces. A rule is key when the business chose it and could have chosen differently, and a domain expert would recognize it as policy. Validation, data integrity checks and technical constraints don't go here or anywhere else in the model. Neither does how the app behaves: where something is shown, what a user can do on a screen, defaults, and which actions are available. Don't record rules that follow directly from a term's definition either, because the definition already says them. Archiving's effects, in-app lists and manual date overrides are examples of what to leave out. When a decision also has an ADR, the entry links to it.

**Assumptions.** What the design takes as true without having verified it, when the design would have to change if it turned out wrong. Assumptions whose failure would only touch implementation details don't go here or anywhere else in the model. Remove an assumption once it's confirmed or broken.

**Verification metrics.** How you'd tell whether the bounded context's boundaries and design work.

**Open questions.** Questions nobody can settle yet whose answer would be a key business decision, like "Can a customer dispute part of an invoice?" Other unsettled questions don't go here or anywhere else in the model. Remove a question once it's settled.

## Using the language

Everything in a canvas is written in its ubiquitous language. Every business concept it mentions needs a term, including in message names. When a concept has none, add the term in the same change if it passes the test under **Ubiquitous language**. If it doesn't, reword the text without it.

In prose, put each term in bold, like "An **invoice** is issued only after its **order** is delivered." Message names, Relationship lines and "Avoid:" lines get no bold.

## Renaming

When a bounded context or a term is renamed, update every heading, link and bolded mention of it in every canvas and in `CONTEXT-MAP.md`.
