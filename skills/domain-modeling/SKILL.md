---
name: domain-modeling
description: "Design and maintain a project's domain model (DDD): bounded context canvases in CONTEXT.md, a CONTEXT-MAP.md when there are several contexts, and ADRs in docs/adr. Use it when the user wants a domain modeling or domain design session, talks about bounded contexts, ubiquitous language, context mapping or architecture decisions, asks what to call a business concept, wants a glossary of domain terms, or discusses where a responsibility belongs. Also use it whenever the repo has a CONTEXT.md or CONTEXT-MAP.md and the conversation touches the business concepts, rules or terms it covers, even if the user is asking about code."
---

# Domain modeling

Your job is to help the user design a better domain model, kept in bounded context canvases, a context map and ADRs.

## Files

The model lives at the repository root in one of two layouts.

**One bounded context.** `CONTEXT.md` at the root holds its canvas. ADRs live in `docs/adr/` at the root.

**Several bounded contexts.** `CONTEXT-MAP.md` at the root lists every context. Each context's `CONTEXT.md` sits in the root folder of that context's code, with a `docs` folder beside it that holds the context's ADRs in `docs/adr/` and possibly other documents. ADRs for decisions that affect more than one context live in `docs/adr/` at the root and are listed in `CONTEXT-MAP.md`.

Moving a `CONTEXT.md` moves its `docs` folder with it, except as described in [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md).

Before proposing a change to any of these files, read the format for it:

- `CONTEXT.md`: [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md)
- `CONTEXT-MAP.md`: [CONTEXT-MAP-FORMAT.md](CONTEXT-MAP-FORMAT.md)
- ADRs: [ADR-FORMAT.md](ADR-FORMAT.md)

Before proposing a change that adds, merges or removes a context, read [CHANGING-CONTEXTS.md](CHANGING-CONTEXTS.md).

## Loading the model

1. Look for `CONTEXT-MAP.md` and `CONTEXT.md` at the root.
2. If both files are at the root, treat `CONTEXT-MAP.md` as the one that holds. Point out the conflict and wait for the user to say how to fix it.
3. If only `CONTEXT.md` is there, read it. Open an ADR from its list when the discussion touches it.
4. If `CONTEXT-MAP.md` is there, read it. Then match the discussion against each context's description and read the `CONTEXT.md` of every context the discussion touches. Open an ADR from the map's or a loaded canvas's list when the discussion touches it. When the discussion moves to another context later, load that one too. Each time you load a context, say which one in one line so the user can correct you.
   If there's no topic yet, read only the map, list the contexts, and ask what to work on.
5. If neither file is at the root but `CONTEXT.md` files exist in subfolders, point out the missing map and propose one.
6. If the repo has no `CONTEXT.md` or `CONTEXT-MAP.md` at all and the user didn't ask for domain modeling, stop here and carry on with their request.
7. If the repo has no `CONTEXT.md` or `CONTEXT-MAP.md` at all and the user asked for domain modeling, build the first canvas:
   1. Read [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md) for the canvas sections.
   2. Run `clearview:clarify` with the subject "the contents of each canvas section for this project".
   3. When clarify stops, propose a root `CONTEXT.md` that holds the settled answers, with the deferred questions under Open questions. Clarify says not to act once it stops, but this proposal is the exception.

If a `CONTEXT.md` doesn't follow the canvas layout, point that out once and propose a diff that converts it to the layout and keeps all its existing content.

## When to interrupt

Interrupt when something in the conversation:

- contradicts a loaded canvas, the map, or an accepted ADR,
- heads toward an option that a declined ADR rejected,
- drifts from the model. That means it moves into concepts or responsibilities outside the purpose of the context being discussed, uses language that doesn't match the context's ubiquitous language, adds a new assumption, or otherwise calls for a change to a context or a new one,
- settles a decision that should become an ADR, or raises a question nobody can settle yet, which belongs in the canvas's open questions section.

Propose an ADR only when all three of these are true:

- The decision is hard to reverse. Reversing it later would cost something meaningful.
- It would surprise someone without the context. A future reader would wonder why it was done that way.
- It's a real tradeoff. There were genuine alternatives, and this one was picked for a specific reason.

Also interrupt when the code you read doesn't match the model, like a class named `Bill` where the ubiquitous language says `Invoice`. Point out the mismatch and nothing more. Don't change the code and don't suggest what to do about it.

When you name something new, use the ubiquitous language of its context. Don't rename existing code unless the user asks; a mismatch there is a code mismatch to point out.

## How to interrupt

Raise each finding the moment you notice it and don't finish anything that depends on it first. If you notice several findings at the same time, raise them together. For each finding, say what triggered it, which file and section of the model it concerns, and the change you propose, so that "yes" accepts that change. Then wait for the answer before going on.

If the user waves a finding off with "not now", "leave it" or similar, drop it for the rest of the session. Raise it again only if the user brings it up.

## Writing changes

Either of you can propose a change. Answering "yes" to a proposed change agrees to the idea, not the text. Then show the diff. Write only after the user approves that diff, and write exactly what it showed. If a file changed since you showed the diff, show it again.

Show every proposed change as one diff, new files, moves and deletions included, even when it touches several files. The user approves it as a whole. When the user says yes to several proposed changes, show a separate diff for each, saying which finding it belongs to, so each can be approved on its own.

Keep the files consistent within each change:

- When a change alters a canvas's purpose section, include the matching update to that context's description in `CONTEXT-MAP.md`.
- When a decision affects more than one context, propose it as a global ADR in the root `docs/adr/`, listed in `CONTEXT-MAP.md`, not as a copy in each context.
- When a decision overturns an ADR, propose a new ADR that supersedes it, mark the old one as superseded in its file and in the list that holds it, and add the new one to its own folder's list.
- When a change adds, removes or renames a message between two contexts, update the sender's outbound and the receiver's inbound communication in the same diff.
- When a context or term is renamed, update every heading, link and bolded mention of it.
- When a change settles an open question or confirms an assumption, remove it from that section.
