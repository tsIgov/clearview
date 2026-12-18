# BOUNDED-CONTEXT.md format

A `BOUNDED-CONTEXT.md` holds one bounded context canvas.

Every `BOUNDED-CONTEXT.md` contains all sections below, in this order. A section that is only a heading has nothing settled yet.

```markdown
# Billing

## Purpose

Turns delivered **orders** into **invoices** and tracks whether **customers** have paid them, so the business gets paid for what it delivers and the **finance team** can see who owes what.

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

**Due date**

The last day a **customer** can pay an **invoice** on time.

Avoid: deadline

**Finance team**

The people in the business who track what **customers** owe and collect payment.

**Invoice**

A request for a **customer** to pay for one **order**.

Avoid: bill, statement

**Open invoice**

An **invoice** that's been issued and not yet paid.

**Order**

A purchase by a **customer** that Billing learns about from Ordering. Billing keeps only what it needs to invoice it.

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

**Purpose.** Why the bounded context exists and what it does, in a few sentences of business language with no technical details. Name its main concepts and responsibilities, and the key actors it provides value to. It's what a discussion is matched against to decide which canvases to load.

**Strategic classification.** Three values that say how the bounded context matters to the business:

- Domain, meaning how important it is to the business's success: core for a key strategic initiative, supporting for something necessary but not a differentiator, generic for a capability many businesses need.
- Business model, meaning the role it plays in how the business works: revenue when people pay for it directly, engagement when users like it but don't pay for it, compliance when it protects the business's reputation and existence, cost reduction when it cuts the business's costs or effort.
- Evolution, meaning how evolved the concept is, as on a Wardley map: genesis for a new, unexplored domain, custom built when companies build their own versions, product when off-the-shelf versions exist with differentiation, commodity when highly standardized versions exist.

**Domain roles.** The roles that describe how the bounded context behaves. Naming them shows when one bounded context has taken on responsibilities that belong apart. Pick from these, or name another role in a few words when none fits:

- Specification model: produces a description of a job or request to be carried out.
- Execution model: carries out or tracks a job.
- Analysis model: monitors how jobs are carried out.
- Approver: decides whether a request moves to the next step.
- Enforcer: makes sure other bounded contexts carry out certain operations.
- Interchange: translates between ubiquitous languages.
- Gateway: sits at the edge of the system and handles communication in or out.
- Bubble: puts a new, cleaner model in front of a legacy system while it's replaced.
- Funnel: collects documents from several upstream bounded contexts and passes them on to one downstream in a standard format.
- Engagement: provides features that keep users coming back.

**Inbound communication.** One subsection per collaborator that sends messages to this bounded context: another bounded context, a frontend, an external system, or users acting directly. Each has:

- Relationship: which side is upstream and which is downstream, and the pattern each side takes, from **Relationship patterns** below. A mutual relationship names both sides and the pattern instead, like "Relationship: Ordering and Billing are partners." When the collaborator has no `BOUNDED-CONTEXT.md`, name its pattern only when it's known. For users acting directly, leave out the Relationship line.
- Messages: each one labeled as one of these kinds:
  - Command: asks the receiver to do something, and the receiver can refuse.
  - Query: asks for information and changes nothing.
  - Event: announces something that already happened, so it's named in the past tense, like `OrderDelivered`.

**Outbound communication.** One subsection per collaborator this bounded context sends messages to, with its messages labeled the same way. The relationship is recorded in the receiving bounded context's inbound communication, so look for it there. Only when the receiver has no `BOUNDED-CONTEXT.md` is the Relationship line here. Every message between two bounded contexts appears in both canvases, under the sender's outbound and the receiver's inbound communication, with the same name and kind.

**Ubiquitous language.** One entry per term, sorted alphabetically by term:

- The term in bold on its own line.
- A one or two sentence definition of what the thing is. Bold other terms only when they're defined in the same `BOUNDED-CONTEXT.md`.
- An "Avoid:" line with words not to use in its place, when there are any.

**Business decisions.** The key business decisions the bounded context enforces, meaning rules the business chose and could have chosen differently. When a decision also has an ADR, the entry links to it with the path relative to the canvas, like `../../docs/adr/0007-use-event-sourcing-for-invoices.md` from `src/billing/`.

**Assumptions.** What the design takes as true without having verified it, where the design would have to change if it turned out wrong.

**Verification metrics.** Signals the team can measure that show whether the bounded context's boundaries fit, so they can be revisited as the team learns. Take them from what's already measurable, like version control, the issue tracker, CI/CD or the live system. Good metrics count coupling across the boundary, such as the share of changes that also need a change in another bounded context, or how often a release has to be coordinated with another one.

**Open questions.** Questions nobody can settle yet whose answer would be a key business decision, like "Can a customer dispute part of an invoice?"

## Relationship patterns

A relationship says how two collaborators' models and teams influence each other. In most relationships one side is upstream, meaning its model shapes what the other side has to work with, and the other is downstream. Each side takes a pattern.

Patterns an upstream takes:

- **Open host service.** The upstream offers a protocol that any downstream can use, instead of building a separate integration for each.
- **Published language.** The data exchanged follows a documented format that both sides use, owned by neither side's internal model.

Patterns a downstream takes:

- **Conformist.** The downstream adopts the upstream's model as it is, with no translation.
- **Anticorruption layer.** The downstream translates the upstream's model into its own at the boundary, so the upstream's terms don't leak in.

Patterns both sides take together:

- **Customer-supplier.** The upstream (supplier) plans its changes around the downstream's (customer's) needs, and the downstream has a say in what the upstream delivers. Unlike the two patterns below, it still has an upstream and a downstream.
- **Shared kernel.** A piece of model that both sides own and change only by agreement. It's mutual and has no upstream.
- **Partnership.** The two teams plan and release changes together, and each side fails if the other does. It's mutual and has no upstream.

## Reading the language

Everything in a canvas is written in its ubiquitous language. In prose, each term is in bold, like "An **invoice** is issued only after its **order** is delivered." Message names, Relationship lines and "Avoid:" lines get no bold.
