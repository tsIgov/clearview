---
name: record-decision
description: "Reads the project's ADRs in docs/adr/, records new hard-to-reverse decisions as ADRs and keeps them current for the rest of the session. Use when the repo has a docs/adr/ folder and either the conversation touches a decision recorded there, before answering a question or writing code about it, or a bounded context is about to be added, split, renamed, merged or removed, or to have its BOUNDED-CONTEXT.md moved. Also use when the user asks to record a decision or write, supersede or deprecate an ADR. Not for business decisions that live only in a BOUNDED-CONTEXT.md canvas, which load-domain covers."
argument-hint: "[the decision to record]"
---

# Record decision

An **architecture decision record** (ADR) records one hard-to-reverse decision: what was chosen or rejected, why, and what the alternatives were.

## Starting

Do all three steps in the same turn.

1. If the repo has a `BOUNDED-CONTEXT.md` and the `clearview:load-domain` skill isn't loaded in this session, invoke it with the Skill tool, because each ADR names the bounded contexts it affects by their canvas names.
2. If the `clearview:facilitator` skill isn't loaded in this session, invoke it with the Skill tool, so every question this skill raises goes through it.
3. If a decision was passed as an argument, check it against the three conditions in [ADR-FORMAT.md](ADR-FORMAT.md) and propose it as described under **A decision needs an ADR**: $ARGUMENTS

"Reading ADRs", "When to step in" and "When the bounded contexts change" apply for the rest of the session.

## Reading ADRs

ADRs sit in the root `docs/adr/` in the MADR format, and their file names carry their titles. Each one's YAML frontmatter has a `status`, a `date` and a one-line `contexts` list naming the bounded contexts it affects by their canvas names, like `contexts: [Billing, Ordering]`. The status is one of:

- `proposed` for a decision not yet settled.
- `accepted` for a decision in force.
- `rejected` for a proposal, named in the title, that was turned down. Its "Decision Outcome" names what the project kept instead.
- `deprecated` for a decision that no longer applies and that nothing replaced.
- `superseded by` and a link to the ADR that replaced it.

When the conversation touches a decision, open the ADRs whose title is about it. When bounded contexts are loaded, search the folder first for `contexts:` lines that name one of them, and pick among those ADRs by title.

Treat an ADR as in force only when its status is `accepted`, because every other status records a choice the project doesn't follow.

When an ADR you open is superseded, open the ADR its status links to, and keep following links until you reach one that isn't superseded.

## When to step in

**Something contradicts an ADR.** A request, a plan, a statement or code you're asked to write goes against an ADR, or changes a business decision in a canvas that an ADR records. Check the ADRs that touch the topic against their full text. Name the ADR, quote its reason and ask whether it still holds. If it doesn't, propose a new ADR that supersedes it, or, when no new decision replaces it, propose setting its status to `deprecated`. Taking the proposal a rejected ADR turned down reopens that decision the same way. If it still holds, ask how the request should change to fit it.

**A decision needs an ADR.** You and the user settle something that meets the three conditions in [ADR-FORMAT.md](ADR-FORMAT.md). This includes turning down a proposal, such as a split of a bounded context the user declined. Propose recording it as an ADR, with status `accepted` for a decision taken or `rejected` for a proposal turned down. Name the options it rejects and why, so the user can correct them before you write it. When the user wants a decision written down before it's settled, write it with status `proposed`.

In the middle of work that isn't about a decision, raise the point in one line and keep working. Stop to ask only if the answer changes what you're doing.

## When the bounded contexts change

When a bounded context is added, split, renamed, merged or removed, update the `contexts` list of every ADR it affects in the same change:

- Added: add its name to every ADR that now affects it.
- Split: replace its name with the names of the bounded contexts the decision now affects.
- Renamed: replace the old name with the new one.
- Merged: replace both names with the merged one's name, listed once.
- Removed: drop its name. If that leaves an ADR with no bounded context, ask the user what to do with it.

When a `BOUNDED-CONTEXT.md` moves, update its links to ADRs to paths relative to its new place.

## Writing an ADR

Before writing or changing an ADR, read [ADR-FORMAT.md](ADR-FORMAT.md), because it holds the template, the `contexts` list and the rules for each status.

When an ADR records a business decision that a canvas lists, link the ADR from that decision's entry with the path relative to the canvas, like `../../docs/adr/0007-use-event-sourcing-for-invoices.md` from `src/billing/`, so a reader of the canvas can find why the decision was made.

When the user agrees to a proposed ADR or a status change, write it right away and show the change as a diff. Don't ask again before writing, because the agreement already settled it.

Re-read an ADR before you write to it. If the user edited it since you last read it, treat what changed like anything else they say.
