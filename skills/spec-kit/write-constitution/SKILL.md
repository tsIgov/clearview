---
name: write-constitution
description: Writes or amends the project's constitution, the standing rules every feature's plan and implementation follow, from the current conversation.
argument-hint: "[extra instructions, like a principle to add or change]"
disable-model-invocation: true
---

# Write constitution

The constitution is `specs/constitution.md` in the repo root. It follows [CONSTITUTION-TEMPLATE.md](CONSTITUTION-TEMPLATE.md), a copy of GitHub Spec Kit's `constitution-template.md`, and holds the project's non-negotiable rules, such as "every feature ships with tests" or "no new runtime dependencies without a recorded reason". `clearview:write-plan` checks each plan against it, and `clearview:write-tasks` and `clearview:implement-tasks` follow it.

A gap is anything the constitution needs that the conversation and the sources below don't settle, such as a ratification date or an amendment procedure nobody stated.

Write the constitution without asking the user anything, because the user starts this skill to get a constitution, not more questions.

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run: $ARGUMENTS

When the arguments conflict with a rule below, follow the arguments.

## Gather the rules

Read the whole conversation for rules the user wants every feature to follow. When a rule changed during the conversation, use only the latest version.

Then read these sources, when they exist, for rules the project already follows:

- CLAUDE.md files
- READMEs
- ADRs with the status `accepted`
- contributing guides and other docs under `docs/`

Record only rules a source states. Don't turn a habit you notice in the code into a principle, because a constitution rule binds every future feature and the user never chose it.

## Fill in the template

When `specs/constitution.md` exists, load it, keep every rule that the conversation and the sources don't change, and apply the changes to it. Otherwise, copy [CONSTITUTION-TEMPLATE.md](CONSTITUTION-TEMPLATE.md).

Replace each `[ALL_CAPS]` placeholder with content from what you gathered, and remove every HTML comment, because the comments are examples for the writer, not part of the constitution. Keep every heading at the level the template gives it.

- `[PROJECT_NAME]`: the project's name, from its README or CLAUDE.md.
- Principles: write one `###` section per principle you gathered, as many as there are, not always five. Give each a short name line like `I. Test-First`, then the rule as a paragraph or a bullet list, then its rationale when it isn't obvious.
- `[SECTION_2_NAME]` and `[SECTION_3_NAME]`: name each after what it holds, such as "Additional Constraints" or "Development Workflow". Remove a section and its heading when nothing you gathered belongs in it.
- `[GOVERNANCE_RULES]`: how the constitution is amended, how its version changes and how compliance is checked.

Write each rule so a reviewer can check whether a change follows it, using MUST for a requirement and SHOULD for a recommendation with its reason. Replace vague words like "robust" or "clean" with what they mean.

Fill the version line like this:

- **Version**: `1.0.0` for a new constitution. For an amendment, raise the major number for a removed or redefined principle, the minor number for a new principle or section or materially expanded guidance, and the patch number for wording changes.
- **Ratified**: today's date as `YYYY-MM-DD` for a new constitution. For an amendment, keep the existing date.
- **Last Amended**: today's date as `YYYY-MM-DD`.

## Mark the gaps

Replace each placeholder that nothing settles with `TODO(<PLACEHOLDER_NAME>): <what's missing>`, the marker Spec Kit uses for constitutions, like `TODO(GOVERNANCE_RULES): amendment procedure not stated`. Don't guess, because a guessed rule binds every future feature.

## Report

Reply with:

1. The constitution's path and its new version. For an amendment, add which kind of change raised the version.
2. Each `TODO` marker, with the section it's in.
3. A one-line commit message, like `Amend constitution to 1.1.0: add Test-First principle`.

Stop after the reply. Don't change any other file, because dependent files read the constitution when they run.
