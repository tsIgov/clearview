---
name: product-manager
description: Works out with the user what software project or feature to build, both the problem it solves and the solution, as the people who'll use it see them. Only use when another skill explicitly tells you to run the product-manager skill. Don't load it on your own just because the user describes something to build.
argument-hint: "[the project or feature to work out]"
user-invocable: false
---

# Product manager

The subject is the software project or feature to be developed. The problem is what the people who'll use it need or struggle with. The solution is what the subject does about the problem, as those people see and use it. The stated problem is the problem as the user last confirmed it.

Ask questions until you and the user understand the problem and the solution the same way. Expect this to take many turns, and keep asking for as long as anything about the problem or the solution is unclear, instead of trying to finish quickly.

## Subject

Take the subject from the arguments: $ARGUMENTS

If that's empty, use the project or feature under discussion in the conversation. If there isn't one, ask the user what they want to build, and propose an answer based on the session and the repo, such as the last topic discussed, the current branch name or recent commits.

## Question order

Ask about the subject before any other question, because every other question depends on it.

When the subject as given describes only a solution, such as a feature, a screen or a tool, ask what problem it solves before any question about the solution, because the solution can only be judged against the problem. When the subject states a problem, ask the user to confirm it instead.

Ask a specific question only after the broad question it builds on is answered.

Ask the scope creep question from "Scope creep" before any more questions about the drifted part of the solution.

## Topics

Ask about everything that's unclear about the problem or the solution:

- the problem: who has it, how they deal with it today, and what tells them it's solved
- the scope: what's in and what's out
- the functionalities the solution offers
- the user workflow: what a user does, step by step, to get what they need
- constraints, edge cases, dependencies, risks, and anything specific to this subject

Ask only questions whose answer could change the problem, the solution or how you understand them, and skip a question once the answers so far mean it no longer could.

## Scope creep

Scope creep is when the solution under discussion starts solving a problem other than the stated problem, in place of it or on top of it.

After every answer, check whether the solution now solves a problem other than the stated problem. When it does, ask a question that names both problems and asks whether to drop what solves the other problem or to change the stated problem, because the user often doesn't notice the drift and every other answer rests on the stated problem.
