# CONTEXT.md format

A `CONTEXT.md` holds one bounded context canvas, following the [ddd-crew bounded context canvas](https://github.com/ddd-crew/bounded-context-canvas), plus an ADR section.

Every `CONTEXT.md` contains all sections below, in this order. A section with nothing settled yet stays as its heading only.

```markdown
# Billing

## Purpose

Turns delivered orders into invoices and tracks whether customers have paid them.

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

**Invoice**

A request for payment for one delivered order.

Avoid: bill, statement

**Due date**

The last day an **invoice** can be paid without becoming overdue.

Avoid: deadline

## Business decisions

- An invoice is issued only after its order is delivered.
- An invoice becomes overdue the day after its due date.

## Assumptions

- Customers pay each invoice in one payment.

## Verification metrics

- Share of invoices paid by their due date.

## ADRs

- [0001 Issue invoices on delivery](docs/adr/0001-issue-invoices-on-delivery.md): invoices are issued when an order is delivered, not when it is placed.
- [0002 Split invoices per shipment](docs/adr/0002-split-invoices-per-shipment.md) (Declined): one invoice per shipment would confuse customers with partial deliveries.
- [0003 Store invoices as rows](docs/adr/0003-store-invoices-as-rows.md) (Superseded by 0004): invoices are stored as mutable rows.
- [0004 Use event sourcing for invoices](docs/adr/0004-use-event-sourcing-for-invoices.md): invoice state is rebuilt from events so audits can see every step.

## Open questions

- Can a customer dispute part of an invoice?
```

## Sections

**Name.** The top heading is the context's name, the same one `CONTEXT-MAP.md` uses.

**Purpose.** What the context does for the business, in a few sentences.

**Strategic classification.** Three values:

- Domain: core, supporting or generic.
- Business model: revenue, engagement, compliance or cost reduction.
- Evolution: genesis, custom built, product or commodity.

**Domain roles.** The roles the context plays, like specification model, execution model, analysis, gateway or draft.

**Inbound communication.** One subsection per collaborator that sends messages to this context: another bounded context, a frontend, or users acting directly. Each has:

- Relationship: how the two models and teams influence each other, using the patterns from [ddd-crew context mapping](https://github.com/ddd-crew/context-mapping). Say which side is upstream and which is downstream, and the pattern on each side, such as open host service, published language, anticorruption layer, conformist, shared kernel, partnership, customer-supplier or separate ways.
- Messages: each one labeled as a command, a query or an event.

**Outbound communication.** One subsection per collaborator this context sends messages to, with its messages labeled the same way. The relationship is recorded in the receiving context's inbound communication. If the receiver has no `CONTEXT.md`, add the Relationship line here.

**Ubiquitous language.** One entry per term:

- The term in bold on its own line.
- A one or two sentence definition of what the thing is. Bold other terms only when they're defined in the same `CONTEXT.md`.
- An "Avoid:" line with words not to use in its place, when there are any.

**Business decisions.** The business rules and policies the context enforces.

**Assumptions.** What the design takes as true without having verified it.

**Verification metrics.** How you'd tell whether the context's boundaries and design work.

**ADRs.** One entry per ADR of this context, linking to its file in `docs/adr/` with its number and title, followed by a one-line summary. Mark a declined ADR with "(Declined)" after the link, and a superseded one with "(Superseded by 0009)", using the number of the ADR that replaced it. If that ADR is in another `docs/adr/` folder, write it as a link to its file instead of a bare number.

**Open questions.** Questions the design raised that nobody can settle yet.
