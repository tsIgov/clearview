# ADR format

Write an ADR only when all three of these are true:

- The decision is hard to reverse. Reversing it later would take more than one ordinary change, such as migrating data, changing other bounded contexts or breaking a published message.
- It would surprise someone who wasn't part of the discussion. A future reader would wonder why it was done that way.
- It's a real tradeoff. There were genuine alternatives, and this one was picked for a specific reason.

Each ADR is one file in the root `docs/adr/` folder, whichever bounded contexts it affects.

Name the file with a four-digit number followed by a slug of the title, like `0007-use-event-sourcing-for-invoices.md`. Take the next free number in the folder.

## Template

ADRs follow the MADR format. Copy this template, replacing only the parts in `<>`:

```markdown
---
status: <status>
date: <YYYY-MM-DD>
contexts: [<bounded context>, <bounded context>]
---

# <title>

## Context and Problem Statement

<the problem the decision solves and the situation that forced it, in two or three sentences>

## Considered Options

* <option>
* <option>

## Decision Outcome

Chosen option: "<option>", because <the reason it was chosen>.

### Consequences

* Good, because <a benefit of the chosen option>
* Bad, because <a cost of the chosen option>

## Pros and Cons of the Options

### <option>

* Good, because <argument>
* Neutral, because <argument>
* Bad, because <argument>
```

Write the title as the solution to the problem, like "Use event sourcing for invoices", because the file name carries the title and "Reading ADRs" in SKILL.md picks which ones to open by it.

List every option that was genuinely considered, the chosen one included. Give each one a `###` subsection under "Pros and Cons of the Options", with as many bullets of each kind as there are arguments, so a reader can see why each rejected option lost. Leave out a kind of bullet that has no argument.

Set the date to today whenever you write the ADR or change its status or its `contexts` list, because MADR's date records the last update.

## Contexts

The `contexts` list names every bounded context the decision affects, like `contexts: [Billing, Ordering]`. Keep it on one line, because "Reading ADRs" in SKILL.md finds them by searching for that line. Use each bounded context's name exactly as its canvas's top heading gives it, and put it in double quotes if it contains a comma, colon or bracket, so the frontmatter still parses. Write the list even when the project has only one bounded context, so nothing needs filling in when a second one appears.

## Status

The status is one of:

- `proposed` for a decision written down before the user has settled it, such as when they want to review it first.
- `accepted` for a decision in force.
- `rejected` for a proposal that was considered and turned down. It stays as a record of why.
- `deprecated` for a decision that no longer applies and that no later ADR replaces, such as one about a feature that was removed.
- `superseded by` and a link, for a decision that a later ADR replaced, or a rejected proposal that a later ADR accepted.

When a proposed ADR is settled, change its status to `accepted` or `rejected`.

In a rejected ADR, the title names the proposal that was turned down. Under "Decision Outcome", write the option the project keeps instead as the chosen option, and give why the proposal was turned down as the reason, so the record says both what was rejected and what holds.

When a new ADR replaces an old one, set the old one's status to a link to the new one. Put it in double quotes so YAML can't read the brackets as a list:

```markdown
status: "superseded by [ADR-0009](0009-use-snapshots-for-invoices.md)"
```

In the new ADR, link the old one in "Context and Problem Statement" and say what changed since it was decided, like "This replaces [ADR-0007](0007-use-event-sourcing-for-invoices.md), because invoice histories grew too long to replay."
