---
name: write-spec
description: Writes a feature specification from the current conversation, for another agent to implement.
argument-hint: "[extra instructions, like a scope or a short name]"
disable-model-invocation: true
---

# Write spec

A spec is a feature specification that follows [SPEC-TEMPLATE.md](SPEC-TEMPLATE.md). A fresh agent that has never seen this conversation will implement the feature from the spec alone, so everything it needs to know about what to build has to be in the spec.

A gap is anything the spec needs that the conversation and the sources below don't settle, such as a missing acceptance criterion, an edge case nobody discussed, or a question that was left open or postponed in an interview.

Write the spec without asking the user anything, because the user starts this skill to get a spec, not more questions.

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run: $ARGUMENTS

For example, an argument might narrow the spec to part of the feature or give the short name for the spec's folder. When the arguments conflict with a rule below, follow the arguments.

## Gather what was decided

Read the whole conversation for decisions about the feature. It's usually a `clearview:contemplate` interview, but treat any discussion of the feature the same way.

When a decision changed during the conversation, use only the latest answer, so the spec shows the final state.

Then read these sources, when they exist, to complete the requirements and use the project's own terms:

- CLAUDE.md files
- READMEs
- ADRs
- the domain model of the project
- any issue or ticket the conversation links to

Don't read source code, because the implementer reads the codebase and decides how to build the feature.

## Choose the file

When the conversation mentions or opened an existing spec for this feature, update that file in place and keep its folder name.

Otherwise, create `specs/<NNN>-<short-name>/spec.md` in the repo root:

- `<NNN>` is the next free 3-digit number after the highest one among the folders in `specs/`, or `001` when `specs/` doesn't exist.
- `<short-name>` is 2–4 lowercase words joined by hyphens, naming the feature with a verb and a noun when one fits, like `add-user-auth` or `fix-payment-timeout`.

## Fill in the template

Copy [SPEC-TEMPLATE.md](SPEC-TEMPLATE.md) and replace each placeholder in `[]` with content from what you gathered. Keep every heading, label and `*(mandatory)*` marker unchanged.

Remove the HTML comments, the line `*Example of marking unclear requirements:*` and every example placeholder you didn't fill, because they're guidance for the writer, not part of the spec.

Fill in the header like this:

- **Feature Branch**: the spec's folder name, like `003-add-user-auth`. Don't create the branch, because the implementer creates it later.
- **Created**: today's date as `YYYY-MM-DD`. When updating an existing spec, keep its date.
- **Status**: `Draft`.
- **Input**: replace the placeholder inside the quotes with one sentence summarizing what the conversation settled, and keep `User description:` and the quotes around it.

Write as many user stories as the conversation supports, each with a priority, a reason for the priority, an independent test and Given/When/Then acceptance scenarios. Keep the `---` line between stories.

When the conversation didn't set the stories' priorities, rank them by how essential each is to the feature's main goal as the conversation stated it, with P1 for the one the feature can't do without, and add an item to "Assumptions" saying the ranking wasn't discussed. Rank them instead of marking each priority as a gap, because a spec whose priorities are all markers gives the implementer no order to build in.

Include "Key Entities" only when the feature involves data, and remove the section otherwise.

Fill "Assumptions" with two kinds of item:

- Facts the requirements rely on that come from one of the sources in "Gather what was decided". Name the source in each, like "(from `CLAUDE.md`)".
- Things the conversation treated as given without deciding them.

Remove "Assumptions" when there's nothing to put in it.

Leave out every technical decision, such as the tech stack, APIs, file names or code structure, even when the conversation settled one, because Spec Kit keeps the how out of the spec. Write success criteria that don't mention any framework, language, database or tool, for the same reason.

## Mark the gaps

Mark every gap with an inline `[NEEDS CLARIFICATION: <what's missing>]` marker, placed where the missing content belongs, as the template's FR-006 shows. Don't guess, because an unmarked guess becomes a decision the user never made, and the implementer can't tell it apart from one they did.

Mark as many gaps as there are, with no limit.

When a mandatory section has no content from the conversation, keep the section and put a marker in it, like a Success Criteria section with only `- **SC-001**: [NEEDS CLARIFICATION: no measurable outcome discussed]`.

## Report

Reply with the spec's path, then list each `[NEEDS CLARIFICATION]` marker with the section it's in, so the user doesn't have to search the file. Name `/clearview:clarify-spec` as the next step when the spec has a marker, and `/clearview:write-plan` otherwise.

Stop after the reply, and don't start an implementer, because the user decides when and how to implement the spec.
