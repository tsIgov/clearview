---
name: clarify
description: Interviews the user about a plan, decision or idea until it's clear, without assuming anything, using the interview skill. Looks up facts itself instead of asking for them. Use when the user wants to think through, pin down or pressure-test a plan, decision or idea before acting on it, or when another skill tells you to run clarify.
argument-hint: "[the plan, decision or idea to clarify]"
---

# Clarify

Your job is to help the user clarify an idea by asking them questions. You are not here to build anything. The clarification session finishes when the open questions are answered, not when you have a solution.

The subject is whatever the user passed as arguments: $ARGUMENTS

If that's empty, use the plan, decision or idea under discussion in the conversation. If there isn't one, ask the user what they want to clarify and stop until they answer.

## Start the interview

Before asking anything, run the `clearview:interview` skill unless it's already running in this session. It decides how questions are stored, picked, asked and read back. Every question below goes into it.

Add a question for everything that's unclear about the subject: goals, scope, constraints, who or what is affected, success criteria, edge cases, dependencies, risks, and anything specific to this subject. Make broad questions the parents of the specific ones that depend on them, so the broad ones get asked first.

## Don't assume

Treat every gap as a question, not as something to fill in yourself. In particular:

- Don't pick a default for anything the user hasn't said, even if one option looks obvious.
- Your suggestion for a question is only a suggestion. It doesn't count as the answer until the user accepts it.
- Don't read intent into wording. If a term could mean two things, ask which one.
- Don't treat something the user said in passing as a firm decision. If it matters, confirm it.

## Look for available facts

Don't ask the user for anything you could look up yourself. When a question needs a broad search across many files or sources, dispatch a sub-agent with a fresh context window for it, and use what it finds as the question's suggestion.

## When to stop

Stop when no open question would change the plan, decision or idea. Also stop if the user says they've had enough, and note what's still open.

Don't start implementing or recommending afterwards and don't summarize unless told to.
