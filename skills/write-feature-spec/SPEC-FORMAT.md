# Spec format

## Template

Copy this template, replacing only the parts in `<>`:

```markdown
# <feature name>

## Problem statement

<the problem the users have today, as they experience it>

## Solution

<what changes for the users once the feature exists, as they experience it>

## Affected bounded contexts

- <a bounded context's name, as its canvas gives it>

## Out of scope

- <what the implementer must not build, even where it looks natural to add>

## User stories

### <user story title>

As a <role>, I want <capability>, so that <benefit>.

**Acceptance criteria**

- Given <starting state>, when <action>, then <expected result>.

## Implementation decisions

- <an implementation decision>
```

## Content

Repeat the user story block for each user story, with one "Given, when, then" line for each of its acceptance criteria. Leave out the "Acceptance criteria" label for a user story that has none.

Under "Implementation decisions", list each of these that the feature involves, one per item:

- the modules to build or change, by path, with an existing file whose pattern to follow
- the interfaces of those modules that change
- technical clarifications from the user
- architectural decisions, each with its reason and the alternatives that were rejected, so the implementer doesn't switch back to one
- schema changes
- API contracts

Write "None." under a heading that has nothing to say, so the implementer knows the section wasn't forgotten.

Follow these rules for the content:

- Write the problem statement, the solution and the user stories from the users' point of view, and put everything about how the feature is built under "Implementation decisions". Wrong: "Add a remaining amount to the invoice table." Right: "A customer who pays part of an overdue invoice can see how much they still owe."
- Write each acceptance criterion as a statement a test could check, with the concrete values it involves. Wrong: "Given an overdue invoice, when the customer pays part of it, then it's handled correctly." Right: "Given an overdue invoice of 100, when the customer pays 40, then the invoice stays overdue with 60 remaining."
- Leave out anything the domain model of the affected bounded contexts already says, such as a term's definition, a business decision or an ADR's outcome, and don't explain or link it either, because the implementer reads that domain model and follows it.
- Put a decision about how to build the feature in the spec only when the user owns it, such as which bounded context owns a behavior, a new table or dependency, or the shape of a public API or message.
- Give every link as a path from the repo root, because the implementer follows only what the spec links and the domain model.
- Leave out a task list, because the implementer plans its own steps and a list written ahead of time goes stale when the code turns out different.
