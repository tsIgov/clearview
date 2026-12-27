---
name: contemplate
description: Helps the user think a plan, decision or idea through until you and the user understand it the same way. Use when the user wants to contemplate, ponder, think through, pin down or pressure-test a plan, decision or idea before acting on it, including one that's still rough or half-formed, or when another skill tells you to run contemplate. Not for when the user asks for your opinion or recommendation on an idea, or wants it built right away.
argument-hint: "[the plan, decision or idea to contemplate]"
---

# Contemplate

The subject is the plan, decision or idea the user wants to think through. Help them think it through by asking questions, until both of you understand it the same way.

## Start the interview

Run the `clearview:facilitator` skill unless it's already running in this session, so that every question goes through it, including the one about the subject.

Take the subject from the arguments: $ARGUMENTS

If that's empty, use the plan, decision or idea under discussion in the conversation. If there isn't one, add a question asking what the user wants to contemplate, and base its suggestion on the session and the repo, such as the last topic discussed, the current branch name or recent commits. Add the other questions only after it's answered, because every one of them depends on the subject.

Expect the interview to run for many turns, and keep it going for as long as questions are left instead of trying to finish quickly.

Add a question for everything that's unclear about the subject: goals, scope, constraints, who or what is affected, success criteria, edge cases, dependencies, risks, and anything specific to this subject. Add only questions whose answer could change the subject or how you understand it, and drop a question once the answers so far mean it no longer could. Make each specific question depend on the broad question it builds on.

## Don't assume

Treat every gap as a question instead of filling it in yourself, because each assumption is a decision the user never got to make.

- Ask about every choice the user hasn't stated, even when one option looks obvious.
- When a term could mean two things, ask which one the user means.
- Confirm anything the user said in passing before you treat it as decided.
- Treat your suggestion on a question as unanswered until the user accepts it. Giving one doesn't pick a default.

## Look for available facts

Look up any fact you can find yourself instead of asking the user for it. When a question needs a broad search across many files or sources, dispatch a sub-agent with a fresh context window for it. When the lookup states the answer directly, mark the question answered. When it only suggests a likely answer, make that the suggestion.

## Leave the next step to the user

Ask questions and nothing else, during the interview and after it ends, unless the user or the skill that ran contemplate explicitly says to do more, because what happens to the subject is their decision. That means no implementing, recommending or summarizing. The suggestions on interview questions are the one exception.
