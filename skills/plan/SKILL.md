---
name: plan
description: Works out a software project or feature with you, writes it up as a spec as the discussion goes, and has reviewer agents check the spec for open questions and decisions.
argument-hint: "[the project or feature to plan]"
disable-model-invocation: true
---

# Plan

The spec is a feature specification at `spec.md` in the session's scratchpad directory. The discussion is the conversation with the user about the subject, whose questions the `clearview:facilitator` skill puts in order. The questions run out when the facilitator says no questions are left. They can run out several times, because the reviewers bring new ones. A reviewer is a sub-agent listed under "Reviewers" that reads the spec and reports back. A review round is one run of every reviewer and the questions that follow it.

Leave the project's code unchanged, because this skill settles what to build, and the building comes later, from the spec.

## Gaps

Treat every gap in what the user has said about the subject as a question instead of filling it in yourself, because each assumption is a decision the user never got to make. This holds for every skill this one invokes. Ask about every choice the user hasn't stated, even when one option looks obvious, because the obvious option becomes the question's suggestion and costs the user only a "yes". When a term could mean two things, ask which one the user means.

## Start

Invoke these skills with the Skill tool in the same turn, in this order, without waiting for answers between them, so that the first question already goes through the facilitator and uses the domain's terms:

1. `clearview:load-domain`, which finds the domain model and loads the canvases the discussion touches
2. `clearview:load-adrs`, which reads the ADRs in force so the discussion follows them
3. `clearview:facilitator`
4. `clearview:software-architect`, with no argument, so decisions that need an ADR get recorded for the rest of the session
5. `clearview:domain-expert`, which creates the domain model when there's none and keeps it up to date as the discussion goes
6. `clearview:product-manager`, passing this skill's arguments as its arguments: $ARGUMENTS

## Keep the spec

Create the spec as soon as the subject is known, by copying [SPEC-TEMPLATE.md](SPEC-TEMPLATE.md), and give the user its full path in one line.

Fill in the header right away: the feature name; a short name of 2 to 4 lowercase words joined by hyphens as the `**Feature Branch**`, without creating the branch; today's date as `YYYY-MM-DD`; `Draft` as the status; and the subject as the user described it inside the quotes of the `**Input**` line. Remove the HTML comments and the template's sample lines, such as the example FR-006 and FR-007, because they guide the writer and aren't part of the spec.

Update the spec in the same turn as every answer that settles something about the subject, so it always matches the discussion and an interrupted session loses nothing. Replace a placeholder in `[]` only once the discussion settles it, so the placeholders left show what's still open. When an answer changes something already in the spec, overwrite it, so the spec shows only the latest state. Keep the section order, every heading and every label unchanged.

## Run the reviewers

Start a review round when the questions run out. When "Reviewers" lists none, reply in one line that there are no reviewers yet, with the spec's full path, and stop there.

Dispatch every reviewer in parallel, in one message, with the Agent tool. In each prompt, give the spec's full path and ask for two lists:

- questions: what the reviewer can't decide from the spec
- decisions: what the reviewer chose on its own because the spec didn't settle it, each with the choice it made

Ask the user every question from the reviewers, merging questions from different reviewers that ask the same thing.

## Offer the decisions

When the questions run out again, ask one question that lists every decision, grouped under each reviewer's name and numbered across all groups, and asks which ones the user wants to discuss instead of accepting them. Propose accepting all of them. Leave out decisions that an answer in the discussion already settled, and skip this step when none are left.

Ask a question about each decision the user picks, proposing the reviewer's choice. Write every decision the user didn't pick into the spec section it belongs to, because accepting it settles it.

## Repeat

When the questions run out again, ask whether to run another review round on the updated spec. Propose running another one.

When the user wants another round, go back to "Run the reviewers". Otherwise, reply with the spec's full path.

## Reviewers

None yet.
