---
name: specify
description: Writes a feature specification in GitHub Spec Kit's format from a feature description, with a quality checklist.
argument-hint: "[feature description]"
disable-model-invocation: true
---

# Specify

A spec is a feature specification at `specs/<NNN>-<short-name>/spec.md`, following [SPEC-TEMPLATE.md](SPEC-TEMPLATE.md), a copy of Spec Kit's `spec-template.md`. It holds what users need and why, never how to build it, because `clearview:write-plan` makes the technical decisions from it. The feature folder is the spec's folder.

## Feature description

The arguments are the feature description: $ARGUMENTS

When the arguments are empty, use the feature under discussion in the conversation. When there is none, tell the user that no feature description was given and stop.

## Name the feature folder

Make a short name of 2 to 4 words from the description's most meaningful keywords, in lowercase and joined by hyphens. Use the action-noun form when it fits, and keep technical terms and acronyms such as OAuth2 or API.

- "I want to add user authentication" → `user-auth`
- "Implement OAuth2 integration for the API" → `oauth2-api-integration`
- "Fix payment processing timeout bug" → `fix-payment-timeout`

Prefix it with the next free 3-digit number after the folders already in `specs/`, starting at `001`, like `specs/003-user-auth`. Create one feature folder per run, even when an earlier spec covers a similar feature.

## Gather the context

Read `specs/constitution.md` when it exists, because its rules constrain what the spec can require. Use the conversation as context too, because it often holds details the description leaves out.

From the description, pick out the actors, actions, data and constraints.

## Fill the gaps

For each point the description and context leave unclear, make an informed guess from the context and the common practice for this kind of feature, and record it under "Assumptions".

Mark a point with `[NEEDS CLARIFICATION: <specific question>]` only when all three hold:

- the choice changes the feature's scope or the user experience significantly
- it has more than one reasonable reading, and they lead to different features
- no reasonable default exists

Use at most 3 markers in the whole spec, because a spec full of questions stalls planning. When more than 3 points qualify, keep the 3 with the most impact, in this order: scope, then security and privacy, then user experience, then technical details, and guess the rest.

Guess these without a marker:

- data retention: the usual practice in the feature's domain
- performance targets: what users of this kind of product expect
- error handling: messages users can act on, with a fallback
- integration patterns: what the project already uses, such as CLI arguments for a tool or function calls for a library

## Write the spec

Create the feature folder, copy [SPEC-TEMPLATE.md](SPEC-TEMPLATE.md) to `spec.md` in it, and replace each placeholder in `[]` with concrete details. Keep the section order, every heading and every label unchanged, because the spec has to follow Spec Kit's format exactly.

Remove the HTML comments and the template's sample lines, such as the example FR-006 and FR-007, because they guide the writer and aren't part of the spec.

- **Header**: the feature name; the feature folder's name as the `**Feature Branch**`, without creating the branch, because `clearview:implement-tasks` creates it; today's date as `YYYY-MM-DD`; `Draft` as the status. In the `**Input**` line, replace the placeholder inside the quotes with the feature description as the user wrote it.
- **User Scenarios & Testing**: one story per user journey, each one testable and shippable on its own, ordered by priority from P1. When no user flow can be found in the description and the context, tell the user the scenarios can't be determined and stop.
- **Edge Cases**: the boundary conditions and error scenarios the feature has to handle.
- **Functional Requirements**: one testable requirement per line, numbered from `FR-001`.
- **Key Entities**: the data the feature involves, without implementation details. Remove the section when the feature involves no data.
- **Success Criteria**: measurable outcomes from the user's or the business's point of view, numbered from `SC-001`, with both numbers such as time, count or rate and qualitative measures such as task completion. Name no framework, language, database or tool, so a criterion can be checked without knowing the implementation.
  - Wrong: "API response time is under 200ms"
  - Right: "Users see search results in under 1 second"
- **Assumptions**: every guess from "Fill the gaps", plus the dependencies on existing systems.

Remove an optional section that doesn't apply, rather than writing N/A in it. Keep checklists out of the spec, because the quality checklist goes in its own file.

## Check the quality

Create `checklists/requirements.md` in the feature folder from this template, replacing only the parts in `[]` and copying the rest unchanged:

```markdown
# Specification Quality Checklist: [feature name]

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: [YYYY-MM-DD]
**Feature**: [link to spec.md]

## Content Quality

- [ ] No implementation details (languages, frameworks, APIs)
- [ ] Focused on user value and business needs
- [ ] Written for non-technical stakeholders
- [ ] All mandatory sections completed

## Requirement Completeness

- [ ] No [NEEDS CLARIFICATION] markers remain
- [ ] Requirements are testable and unambiguous
- [ ] Success criteria are measurable
- [ ] Success criteria are technology-agnostic (no implementation details)
- [ ] All acceptance scenarios are defined
- [ ] Edge cases are identified
- [ ] Scope is clearly bounded
- [ ] Dependencies and assumptions identified

## Feature Readiness

- [ ] All functional requirements have clear acceptance criteria
- [ ] User scenarios cover primary flows
- [ ] Feature meets measurable outcomes defined in Success Criteria
- [ ] No implementation details leak into specification

## Notes

- Items marked incomplete require spec updates before `/clearview:clarify-spec` or `/clearview:write-plan`
```

Check the spec against each item, quoting the part of the spec behind each failure. Fix the spec for every failing item apart from the markers, and check again, up to 3 rounds. Mark each passing item `[x]`. When items still fail after 3 rounds, list them with their issues under "Notes" and warn the user in the report.

## Report

Reply with the feature folder's path, the spec's path, and the checklist's result. Name `/clearview:write-plan` as the next step when no marker is left, and the questions below otherwise.

## Ask about the markers

When the spec has markers, run the `clearview:facilitator` skill unless it's already running in this session, and add one question per marker. In each question's body, quote the part of the spec around the marker and give 3 suggested answers, each with what it means for the feature, because the user picks faster between concrete options.

After each answer, replace its marker in the spec with the answer and update the checklist, so an interrupted session loses no answers. For a postponed or dropped question, leave its marker in the spec.

When the facilitator says no questions are left, check the spec against the checklist again, and reply with the checklist's result and each marker still in the spec. Name `/clearview:clarify-spec` as the next step when a marker is left, and `/clearview:write-plan` otherwise.
