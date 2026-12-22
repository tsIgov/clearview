---
name: write-plan
description: Writes the technical plan for a feature spec, with its research, data model, contracts and quickstart, from the spec and the codebase.
argument-hint: "[path to spec.md, or extra instructions]"
disable-model-invocation: true
---

# Write plan

A spec is a feature specification at `specs/<NNN>-<short-name>/spec.md`, written by `clearview:write-spec` in GitHub Spec Kit's format. It holds only what to build and why. The plan holds how, and the feature folder is the spec's folder.

A plan is these files in the feature folder, each in Spec Kit's format:

- `plan.md`, following [PLAN-TEMPLATE.md](PLAN-TEMPLATE.md), a copy of Spec Kit's `plan-template.md`
- `research.md`, with the technical decisions and why they were made
- `data-model.md`, when the spec has Key Entities
- `contracts/`, when the feature exposes an interface to users or other systems
- `quickstart.md`, with runnable scenarios that prove the feature works end to end

Make every technical decision yourself, without asking the user, because the user left how to build the feature to the implementer when they kept it out of the spec.

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run: $ARGUMENTS

## Choose the spec

Use the spec the arguments name. Otherwise, use the spec the conversation mentions or opened. Otherwise, use the spec in the folder with the highest number under `specs/`, and name it in one line so the user can correct you.

When `specs/` holds no spec, tell the user to run `/clearview:write-spec` first and stop.

When the spec still has a `[NEEDS CLARIFICATION` marker, list the markers, tell the user to run `/clearview:clarify-spec`, and stop, because a plan built on an undecided requirement has to be redone once it's decided.

## Gather the context

Read:

- the spec
- `specs/constitution.md`, when it exists
- CLAUDE.md files, READMEs and ADRs with the status `accepted`
- the parts of the codebase the feature touches, to find the language, dependencies, test setup, layout and conventions already in use

When the conversation settled a technical decision about this feature, follow it, because the user made it.

## Write research.md

Write each technical question the feature raises as a decision, such as which library to use, where new code goes or how an integration fails safely. Settle each one from the codebase, its dependencies' docs and the web, and prefer what the project already uses, because a new tool or pattern adds upkeep the constitution may not allow.

Record each decision in this format:

```markdown
## <question>

- **Decision**: <what was chosen>
- **Rationale**: <why it was chosen>
- **Alternatives considered**: <what else was weighed, and why it lost>
```

## Write the design files

- `data-model.md`: one section per entity in the spec's Key Entities, with its fields, relationships, validation rules taken from the requirements, and state transitions when the entity has states. Leave the file out when the spec has no Key Entities.
- `contracts/`: one file per interface the feature exposes, such as a public API, a CLI command's arguments and output, or a skill's inputs and outputs, in the format the project already uses for that kind of interface. Leave the folder out when the feature exposes nothing.
- `quickstart.md`: prerequisites, setup commands, and the commands that run each validation scenario, with the expected outcome of each. Link to the contracts and data model rather than repeating them, and leave out implementation code, because the quickstart proves the feature works rather than building it.

## Fill in plan.md

Copy [PLAN-TEMPLATE.md](PLAN-TEMPLATE.md) and replace each placeholder in `[]` with what you gathered and decided. Keep every heading, label and the `**Note**` line unchanged, because the plan has to follow Spec Kit's format exactly.

Remove the HTML comments, because they're guidance for the writer, not part of the plan.

- **Header**: the branch from the spec's `**Feature Branch**` line and today's date as `YYYY-MM-DD`.
- **Summary**: the spec's main requirement and the technical approach from `research.md`, in two or three sentences.
- **Technical Context**: one value per label, taken from the codebase or `research.md`. Write `N/A` for a label that doesn't apply to the project, such as Storage for a feature that stores nothing.
- **Constitution Check**: one line per constitution rule the plan has to meet, each saying whether the plan passes it and how. When `specs/constitution.md` doesn't exist, write that the project has no constitution, so there are no gates.
- **Documentation tree**: replace `[###-feature]` with the feature folder's name, and remove the lines for files you left out.
- **Source Code tree**: replace the options with the real paths the feature creates or changes, and remove every `Option` label.
- **Structure Decision**: which layout the feature uses and why, naming the real directories.
- **Complexity Tracking**: a row for each constitution rule the plan breaks, with why it's needed and why the simpler alternative falls short. Remove the section when the plan breaks no rule.

Check the design against the constitution again after writing the design files. When the plan breaks a rule and you can't justify it in Complexity Tracking, change the design so it follows the rule.

## Report

Reply with the feature folder's path and each file the plan created. Name `/clearview:write-tasks` as the next step.
