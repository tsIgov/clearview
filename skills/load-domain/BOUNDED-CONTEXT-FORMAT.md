# BOUNDED-CONTEXT.md format

A `BOUNDED-CONTEXT.md` holds one bounded context canvas, following the [ddd-crew bounded context canvas](https://github.com/ddd-crew/bounded-context-canvas).

Every `BOUNDED-CONTEXT.md` contains all sections below, in this order. A section that is only a heading has nothing settled yet.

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

A purchase by a **customer** that Billing learns about from Ordering. Billing keeps only what it needs to invoice it.

**Invoice**

A request for a **customer** to pay for one **order**.

Avoid: bill, statement

**Due date**

The last day a **customer** can pay an **invoice** on time.

Avoid: deadline

**Open invoice**

An **invoice** that's been issued and not yet paid.

**Overdue invoice**

An **open invoice** past its **due date**.

## Business decisions

- An **invoice** is issued only after its **order** is delivered.
- An **invoice**'s **due date** is 30 days after it's issued.

## Assumptions

- A **customer** pays each **invoice** in full at once.

## Verification metrics

- Share of changes to Billing that also need a change in Ordering.

## Open questions

- Can a **customer** dispute part of an **invoice**?
```

## Sections

**Name.** The top heading is the bounded context's name. ADRs refer to the bounded context by this exact name in their `Contexts:` line.

**Purpose.** What the bounded context does for the business, in a few sentences naming its main concepts and responsibilities. It's what a discussion is matched against to decide which canvases to load.

**Strategic classification.** Three values:

- Domain: core, supporting or generic.
- Business model: revenue, engagement, compliance or cost reduction.
- Evolution: genesis, custom built, product or commodity.

**Domain roles.** The roles the bounded context plays, like specification model, execution model, analysis, gateway or draft.

**Inbound communication.** One subsection per collaborator that sends messages to this bounded context: another bounded context, a frontend, an external system, or users acting directly. Each has:

- Relationship: which side is upstream and which is downstream, and the pattern each side takes, from [CONTEXT-MAPPING.md](CONTEXT-MAPPING.md). A mutual relationship names both sides and the pattern instead, like "Relationship: Ordering and Billing are partners." When the collaborator has no `BOUNDED-CONTEXT.md`, name its pattern only when it's known. For users acting directly, leave out the Relationship line.
- Messages: each one labeled as one of these kinds:
  - Command: asks the receiver to do something, and the receiver can refuse.
  - Query: asks for information and changes nothing.
  - Event: announces something that already happened, so it's named in the past tense, like `OrderDelivered`.

**Outbound communication.** One subsection per collaborator this bounded context sends messages to, with its messages labeled the same way. The relationship is recorded in the receiving bounded context's inbound communication, so look for it there. Only when the receiver has no `BOUNDED-CONTEXT.md` is the Relationship line here. Every message between two bounded contexts appears in both canvases, under the sender's outbound and the receiver's inbound communication, with the same name and kind.

**Ubiquitous language.** One entry per term:

- The term in bold on its own line.
- A one or two sentence definition of what the thing is. Bold other terms only when they're defined in the same `BOUNDED-CONTEXT.md`.
- An "Avoid:" line with words not to use in its place, when there are any.

**Business decisions.** The key business decisions the bounded context enforces, meaning rules the business chose and could have chosen differently. When a decision also has an ADR, the entry links to it with the path relative to the canvas, like `../../docs/adr/0007-use-event-sourcing-for-invoices.md` from `src/billing/`.

**Assumptions.** What the design takes as true without having verified it, where the design would have to change if it turned out wrong.

**Verification metrics.** How you'd tell whether the bounded context's boundaries and design work.

**Open questions.** Questions nobody can settle yet whose answer would be a key business decision, like "Can a customer dispute part of an invoice?"

## Reading the language

Everything in a canvas is written in its ubiquitous language. In prose, each term is in bold, like "An **invoice** is issued only after its **order** is delivered." Message names, Relationship lines and "Avoid:" lines get no bold.
