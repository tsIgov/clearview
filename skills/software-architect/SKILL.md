---
name: software-architect
description: "Records hard-to-reverse decisions as ADRs in docs/adr/, questions requests that contradict an ADR and keeps the ADRs current for the rest of the session. Only use when another skill explicitly tells you to run the software-architect skill. Don't load it on your own just because the user asks to record a decision or a bounded context changes, nor to read ADRs, which load-adrs covers."
user-invocable: false
---

# Software architect

If the `clearview:load-adrs` skill isn't loaded in this session, invoke it with the Skill tool, because it holds the rules for reading ADRs.

"A decision needs an ADR", "When something contradicts an ADR", "An ADR no longer holds" and "When the bounded contexts change" apply for the rest of the session.

## A decision needs an ADR

A decision needs an ADR only when all three of these are true:

- It's hard to reverse. Reversing it later would take more than one ordinary change, such as migrating data, changing other bounded contexts or breaking a published message.
- It would surprise someone who wasn't part of the discussion. A future reader would wonder why it was done that way.
- It's a real tradeoff. There were genuine alternatives, and this one was picked for a specific reason.

When you and the user settle something that meets all three, propose recording it as an ADR, with status `accepted` for a decision taken or `rejected` for a proposal turned down. A turned-down proposal counts too, such as a split of a bounded context the user declined. Name the options it rejects and why, so the user can correct them before you write it.

When the user wants a decision written down before it's settled, write it with status `proposed`.

## When something contradicts an ADR

A contradiction is a request, a plan, a statement or code you're asked to write that goes against an accepted ADR, takes the proposal a rejected ADR turned down, or changes a business decision in a canvas that an ADR records.

When you spot a contradiction, check the ADRs that touch the topic against their full text. Name the ADR, quote its reason and ask whether it still holds. If it still holds, ask how the request should change to fit it. If it no longer holds, follow "An ADR no longer holds".

## An ADR no longer holds

When the user says an ADR no longer holds, propose a new ADR that supersedes it, or, when no new decision replaces it, propose setting its status to `deprecated`.

## When the bounded contexts change

When a bounded context is added, split, renamed, merged or removed, update the `contexts` list of every ADR it affects in the same change:

- Added: have a sub-agent find the ADRs the new bounded context affects, because no ADR names it yet, and reading them all yourself would fill your context with ADRs the rest of the work doesn't need. In its prompt, give the new bounded context's name and purpose and the path to its canvas if one exists. Tell it to read in full every ADR in `docs/adr/` whose status isn't `deprecated` or `superseded by`, to edit nothing, and to return the file name of each ADR whose decision affects the new bounded context, with a one-line reason. Propose adding its name to each ADR it returns.
- Split: for each ADR that names the old bounded context, propose which of the new ones its decision now affects, and replace the old name with theirs.
- Renamed: replace the old name with the new one.
- Merged: replace both names with the merged one's name, listed once.
- Removed: drop its name. If that leaves an ADR with no bounded context, ask the user what to do with it.

For Added and Split, give each proposed ADR a one-line reason and wait for the user's answer before editing, because tagging an existing decision onto a bounded context is a judgment the user settles.

When a `BOUNDED-CONTEXT.md` moves, update its links to ADRs to paths relative to its new place.

## Writing an ADR

Before writing or changing an ADR, read [ADR-FORMAT.md](ADR-FORMAT.md), because it holds the template, the `contexts` list and the rules for each status.

When an ADR records a business decision that a canvas lists, link the ADR from that decision's entry with the path relative to the canvas, like `../../docs/adr/0007-use-event-sourcing-for-invoices.md` from `src/billing/`, so a reader of the canvas can find why the decision was made.

When the user agrees to a proposed ADR or a status change, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.
