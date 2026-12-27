---
name: clarify-spec
description: Interviews the user about a feature spec's open points and writes each answer into the spec.
argument-hint: "[path to spec.md, or extra instructions]"
disable-model-invocation: true
---

# Clarify spec

A spec is a feature specification at `specs/<NNN>-<short-name>/spec.md`, written by `clearview:write-spec` in GitHub Spec Kit's format. An open point is something in the spec that `clearview:write-plan` can't plan from without a decision:

- a `[NEEDS CLARIFICATION: …]` marker
- a story priority ranking that "Assumptions" says wasn't discussed
- an ambiguity you find in the scan below

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run: $ARGUMENTS

## Choose the spec

Use the spec the arguments name. Otherwise, use the spec the conversation mentions or opened. Otherwise, use the spec in the folder with the highest number under `specs/`, and name it in one line so the user can correct you.

When `specs/` holds no spec, tell the user to run `/clearview:write-spec` first and stop.

## Find the open points

Read the spec, and read `specs/constitution.md` when it exists, because the constitution can already settle a point.

Collect every marker and the priority ranking, when "Assumptions" says it wasn't discussed.

Then scan the spec for ambiguities in each of these areas:

- scope and behavior, including what's explicitly out of scope and how user roles differ
- data: entities, their identity, and how their state changes
- interaction: error, empty and loading states
- quality: performance, reliability, security and privacy targets
- integrations: outside services and what happens when they fail
- edge cases and failure handling
- terms used in more than one sense
- acceptance criteria that can't be tested, and vague words like "fast" or "intuitive" without a number

Count an ambiguity as an open point only when its answer would change what gets built or how it gets tested. Skip points about how to implement the feature, such as the tech stack or code structure, because those belong to `clearview:write-plan`.

When there are no open points, say so in one line and stop.

## Ask

Run the `clearview:facilitator` skill unless it's already running in this session, and add one question per open point. Take each question's suggestion from the spec, the constitution and the project's docs when they point to an answer.

## Write each answer

After each answered question, update the spec right away, so an interrupted session loses no answers:

1. When the spec has no `## Clarifications` section, add it right after the header, before `## User Scenarios & Testing`.
2. Under it, add a `### Session YYYY-MM-DD` heading for today, unless the last one already has today's date.
3. Under that heading, add `- Q: <question> → A: <answer>`.
4. Apply the answer where it belongs: a requirement in Functional Requirements, a story or acceptance scenario in User Scenarios & Testing, an entity in Key Entities, a measurable target in Success Criteria, or an edge case in Edge Cases.
5. Remove the marker the answer settles. When the answer makes an earlier statement wrong, replace that statement rather than adding a second one, so the spec never contradicts itself.
6. When the answer sets the story priorities, reorder and renumber the stories and remove the "Assumptions" item saying the ranking wasn't discussed.

Keep every other heading, section and label as it is, because the spec has to stay in Spec Kit's format. The `## Clarifications` and `### Session` headings are the only ones to add.

For a postponed or dropped question, leave its marker in the spec.

## Report

When the facilitator says no questions are left, reply with the spec's path, how many open points the session settled, and each marker still in the spec with the section it's in.
