---
name: write-tasks
description: Breaks a feature's spec and plan into a numbered task list, grouped by user story, for an agent to implement.
argument-hint: "[path to the feature folder, or extra instructions]"
disable-model-invocation: true
---

# Write tasks

A feature folder is `specs/<NNN>-<short-name>/`. It holds the spec (`spec.md`) from `clearview:write-spec` and the plan from `clearview:write-plan`: `plan.md`, `research.md` and, when the feature needs them, `data-model.md`, `contracts/` and `quickstart.md`.

The task list is `tasks.md` in the feature folder, following [TASKS-TEMPLATE.md](TASKS-TEMPLATE.md), a copy of GitHub Spec Kit's `tasks-template.md`. `clearview:implement-tasks` works through it in a fresh session, so each task has to be specific enough to do from the feature folder alone, without this conversation.

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run: $ARGUMENTS

## Choose the feature

Use the feature folder the arguments name. Otherwise, use the one the conversation mentions or opened. Otherwise, use the folder with the highest number under `specs/`, and name it in one line so the user can correct you.

When the feature folder has no `plan.md`, tell the user to run `/clearview:write-plan` first and stop.

## Gather the context

Read every file in the feature folder, and `specs/constitution.md` when it exists. Read the parts of the codebase `plan.md` names, so each task can point to an exact file path.

## Write the tasks

Write each task on one line in this format, and copy the parts outside `<>` unchanged:

```text
- [ ] T<NNN> [P] [US<n>] <action> in <exact file path>
```

- `T<NNN>`: a 3-digit ID, numbered in the order the tasks run.
- `[P]`: only when the task touches different files from every unfinished task it could run alongside and depends on none of them. Leave it out otherwise.
- `[US<n>]`: the number of the user story the task serves, in user story phases only. Leave it out in the Setup, Foundational and Polish phases.
- The file path is required, except for a task that changes no file, like running the quickstart.

- Right: `- [ ] T012 [P] [US1] Create User model in src/models/user.py`
- Wrong: `- [ ] T012 [US1] Create model`, because it has no file path.

Group the tasks into phases:

1. **Setup**: what the project needs before any work, such as a new dependency or folder.
2. **Foundational**: what every user story needs and that blocks them all.
3. **One phase per user story**, in the spec's priority order. Put in each story's phase everything that story needs, so the story works on its own when its phase ends. When several stories need the same thing, put it in the earliest of them.
4. **Polish**: work that spans stories, such as docs and running `quickstart.md`.

Within a story's phase, order tasks so each one comes after the tasks it depends on, such as models before the services that use them.

Add test tasks only when the spec or the constitution asks for tests, because Spec Kit treats tests as optional. When there are test tasks, put them before the implementation tasks they cover.

When a task implements a field that `data-model.md` constrains, cite the field as `data-model.md` `<Entity>.<field>` instead of repeating the constraint, so the constraint has one source.

## Fill in the template

Copy [TASKS-TEMPLATE.md](TASKS-TEMPLATE.md), keep its frontmatter, and replace `[FEATURE NAME]` with the feature's name from `plan.md`.

Replace every sample task, phase and parallel example with this feature's own, and remove the HTML comments, because the template's samples are for illustration. Keep every heading and label, and keep the `🎯 MVP` mark on the P1 story's phase.

Remove a section that doesn't apply to this feature, like a story's "Tests" subsection when there are no test tasks, or "Parallel Team Strategy" when no tasks can run in parallel.

Rewrite "Dependencies & Execution Order" and "Implementation Strategy" for this feature's phases and stories, using its own task IDs.

Remove the line `- Commit after each task or logical group` from "Notes", because `clearview:implement-tasks` leaves committing to the user.

## Report

Reply with:

1. The path to `tasks.md`.
2. The number of tasks in total and per user story.
3. The suggested MVP scope, which is usually the P1 story.

Name `/clearview:implement-tasks` as the next step.
