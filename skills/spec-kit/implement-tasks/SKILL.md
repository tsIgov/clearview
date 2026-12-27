---
name: implement-tasks
description: Implements a feature by working through its task list phase by phase, checking off each task as it's done.
argument-hint: "[path to the feature folder, or extra instructions like a phase to stop after]"
disable-model-invocation: true
---

# Implement tasks

A feature folder is `specs/<NNN>-<short-name>/`. It holds the spec (`spec.md`), the plan (`plan.md`, `research.md` and, when the feature needs them, `data-model.md`, `contracts/` and `quickstart.md`) and the task list (`tasks.md`), all in GitHub Spec Kit's format.

A task is one `- [ ] T<NNN> …` line in `tasks.md`. A checkpoint is the `**Checkpoint**` line at the end of a phase, saying what has to work once the phase is done.

## Arguments

When the user typed arguments after the command, treat them as extra instructions for this run, such as a phase to stop after: $ARGUMENTS

## Choose the feature

Use the feature folder the arguments name. Otherwise, use the one the conversation mentions or opened. Otherwise, use the folder with the highest number under `specs/`, and name it in one line so the user can correct you.

When the feature folder has no `tasks.md`, tell the user to run `/clearview:write-tasks` first and stop.

## Prepare

Read every file in the feature folder, and `specs/constitution.md` when it exists. Follow the constitution's rules in every change, because the plan was checked against them.

Check out the branch named in the spec's `**Feature Branch**` line. When the branch doesn't exist, create it from the current commit. Stop and tell the user when the working tree has uncommitted changes that the branch switch would carry along, because they may not belong to this feature.

Skip tasks already marked `[X]`, so a run can pick up where an earlier one stopped.

## Work through the tasks

Do the phases in the order `tasks.md` lists them, and finish each phase before starting the next. Within a phase, do each task after the tasks it depends on. You can do `[P]` tasks in parallel.

Follow the decisions in `plan.md` and `research.md`, and the field constraints in `data-model.md`, because the plan already settled them. When a test task comes before an implementation task, write the test first and confirm it fails before writing the code it covers.

After finishing each task, change its `- [ ]` to `- [X]` in `tasks.md` right away, so the file shows the real progress if the run stops.

When the feature folder and the codebase don't settle something a task needs, run the `clearview:facilitator` skill unless it's already running in this session, and add the question to it. Wait for the answer before continuing that task, because a guess becomes a decision the user never made. When the answer changes what the spec or plan says, update that file too.

When a task fails and you can't fix it, stop and report the task, the error and what you tried. When a `[P]` task fails, finish the other `[P]` tasks in its group first.

At each checkpoint, run the checks the phase's **Independent Test** describes, and the project's tests. Fix what fails before starting the next phase.

## Finish

When every task is marked `[X]`, run each scenario in `quickstart.md` and the project's full test suite. Check the result against each of the spec's acceptance scenarios and success criteria.

Don't commit or push, because the user reviews the change before it's committed.

## Report

Reply with:

1. The branch, and how many tasks are done out of the total.
2. The result of the quickstart scenarios and the tests.
3. Each acceptance scenario or success criterion the implementation doesn't meet, with the reason.
4. When the run stopped early, the task it stopped at and why.
