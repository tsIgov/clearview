# Clearview

## Architecture decision records

Clearview uses the [MADR](https://adr.github.io/madr/) format for architecture decision records (ADRs). Michael Nygard [introduced ADRs](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) in 2011, Thoughtworks' [Technology Radar](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records) rated them "Adopt", and MADR is the template published by the [ADR organization](https://adr.github.io) on GitHub.

## Bounded context canvases

Clearview describes each bounded context with the [Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas). Nick Tune created it for the bounded contexts Eric Evans defined in Domain-Driven Design, and the DDD Crew community maintains it.

## Feature specifications

Clearview takes a feature from idea to code with the templates of [Spec Kit](https://github.com/github/spec-kit), GitHub's toolkit for spec-driven development with coding agents. Each step is a skill you run yourself, and each writes one Spec Kit document:

| Skill | Writes | Spec Kit template |
|-------|--------|-------------------|
| `/clearview:write-constitution` | `specs/constitution.md`, the rules every feature follows | [`constitution-template.md`](https://github.com/github/spec-kit/blob/main/templates/constitution-template.md) |
| `/clearview:write-spec` | `specs/NNN-name/spec.md`, what to build and why, from the current conversation | [`spec-template.md`](https://github.com/github/spec-kit/blob/main/templates/spec-template.md) |
| `/clearview:clarify-spec` | the spec's answers to an interview about its open points | [`spec-template.md`](https://github.com/github/spec-kit/blob/main/templates/spec-template.md) |
| `/clearview:write-plan` | `plan.md` and its research, data model, contracts and quickstart: how to build it | [`plan-template.md`](https://github.com/github/spec-kit/blob/main/templates/plan-template.md) |
| `/clearview:write-tasks` | `tasks.md`, the plan as numbered tasks grouped by user story | [`tasks-template.md`](https://github.com/github/spec-kit/blob/main/templates/tasks-template.md) |
| `/clearview:implement-tasks` | the code, checking off each task in `tasks.md` | |

The usual order is `contemplate`, then `write-spec`, `clarify-spec`, `write-plan`, `write-tasks` and `implement-tasks`. `write-constitution` runs once per project and again whenever its rules change.

## Local development

```sh
claude --plugin-dir .
```
