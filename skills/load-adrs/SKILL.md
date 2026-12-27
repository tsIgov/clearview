---
name: load-adrs
description: "Reads the project's ADRs in docs/adr/ and follows the decisions in force. Only use when another skill explicitly tells you to run the load-adrs skill. Don't load it on your own just because the repo has a docs/adr/ folder or the conversation touches the project's bounded contexts or code, nor to record or change an ADR, which software-architect covers."
user-invocable: false
---

# Load ADRs

An **architecture decision record** (ADR) records one hard-to-reverse decision: what was chosen or rejected, why, and what the alternatives were.

## Starting

If the repo has a `BOUNDED-CONTEXT.md` and the `clearview:load-domain` skill isn't loaded in this session, invoke it with the Skill tool, because the bounded contexts it loads decide which ADRs to read.

"Reading ADRs" applies for the rest of the session.

## Reading ADRs

ADRs sit in the root `docs/adr/` in the MADR format, and their file names carry their titles. Each one's YAML frontmatter has a `status`, a `date` and a one-line `contexts` list naming the bounded contexts it affects by their canvas names, like `contexts: [Billing, Ordering]`. The status is one of:

- `proposed` for a decision not yet settled.
- `accepted` for a decision in force.
- `rejected` for a proposal, named in the title, that was turned down. Its "Decision Outcome" names what the project kept instead.
- `deprecated` for a decision that no longer applies and that nothing replaced.
- `superseded by` and a link to the ADR that replaced it.

Each time a bounded context is loaded, including later in the session, read in full every ADR whose `contexts:` line names it, because an ADR can constrain work that its title doesn't mention.

When the repo has no `BOUNDED-CONTEXT.md`, read in full every ADR in the folder, because there are no bounded contexts to narrow them by.

Skip ADRs whose status is `deprecated` or `superseded by`, because neither records a decision the project follows.

Treat an ADR as in force only when its status is `accepted`, because every other status records a choice the project doesn't follow.

When you open a superseded ADR anyway, such as one a canvas links to, open the ADR its status links to, and keep following links until you reach one that isn't superseded.
