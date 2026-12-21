# ADR format

Write an ADR only when all three of these are true:

- The decision is hard to reverse. Reversing it later would take more than one ordinary change, such as migrating data, changing other bounded contexts or breaking a published message.
- It would surprise someone who wasn't part of the discussion. A future reader would wonder why it was done that way.
- It's a real tradeoff. There were genuine alternatives, and this one was picked for a specific reason.

Each ADR is one file in the root `docs/adr/` folder, whichever bounded contexts it affects.

Name the file with a four-digit number followed by a slug of the title, like `0007-use-event-sourcing-for-invoices.md`. Take the next free number in the folder.

Copy this template, replacing only the parts in `<>`:

```markdown
# <number> <title>

Status: <status>
Contexts: <bounded context>, <bounded context>

<the decision as prose: what was decided, why, which options were rejected, and what it costs>
```

The status is one of:

- `Accepted` for a decision in force.
- `Declined` for an option that was considered and rejected. It stays as a record of why.
- `Superseded` for a decision that a later ADR replaced, or a declined option that a later ADR accepted.

The contexts line names every bounded context the decision affects, separated by commas, like `Contexts: Billing, Ordering`. Use each bounded context's name exactly as its canvas's top heading gives it. Write the line even when the project has only one bounded context, so nothing needs filling in when a second one appears.

When a new ADR replaces an old one, link the two in their status lines:

```markdown
Status: Superseded by [0009 Use snapshots for invoices](0009-use-snapshots-for-invoices.md)
```

```markdown
Status: Accepted, supersedes [0007 Use event sourcing for invoices](0007-use-event-sourcing-for-invoices.md)
```
