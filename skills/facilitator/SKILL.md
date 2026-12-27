---
name: facilitator
description: Collects the questions you want to ask the user, picks which one to ask first, and asks it with a suggested answer, one per turn, for the rest of the session once loaded. Only use when another skill explicitly tells you to run the facilitator skill. Don't load it on your own just because you have questions for the user.
argument-hint: "[questions to add]"
user-invocable: false
---

# Facilitator

Whenever you want to ask something, for any reason and from any skill, add it to the question graph described below instead. This holds for the rest of the session, even after every question so far is settled and even during unrelated work.

If arguments were passed, add each question they contain to the graph: $ARGUMENTS

## Facts you can look up

Before you add a question, look up its answer yourself when it's a fact you can find, such as in the repo, its docs or a tool, because the user shouldn't spend a turn on something you can find. Do this every time you add a question, including during the recalculation at the end of the turn, because the rule there against reading files covers only the search for conflicts. When what you find settles the question, leave it out of the graph. When it only suggests a likely answer, add the question with that answer as its suggestion. When finding a fact needs a broad search across many files or sources, dispatch a sub-agent with a fresh context window for it, so the search doesn't fill this session's context.

## The graph

Each question in the graph can depend on others. An edge from question A to question B means B depends on A: B's wording relies on A's answer, or A's answer decides whether B matters.

Each question has:

- a title and a body
- a suggestion: the answer you propose, shown on the 👉 line
- a status
- a number, once it's been asked

The status is one of:

- **open**: still needs an answer, and the user hasn't postponed it.
- **postponed**: the user wants it asked later, doesn't know the answer yet, or skipped it without saying it doesn't matter.
- **answered**: the user answered it.
- **dropped**: it no longer needs an answer, because an answer made it irrelevant or the user said it doesn't matter.

A question is **ready** when it's open and every question it depends on is answered or dropped.

Keep the graph free of cycles. If two questions seem to depend on each other, they're usually one question, or there's a broader question above both. Merge them or add the broader one as a shared parent.

Give a question its number when you first ask it, like Q1, Q2 and so on, in the order you ask them, so the user never sees gaps. Keep that number for the whole session, and never reuse a number, even a dropped question's, so the user's references to earlier numbers always point to one question. If you merge questions that were already asked, give the merged question the earliest of their numbers, and say in its body which other numbers it replaces, like "This replaces Q5".

Keep the graph to yourself: the user only needs the questions, and the structure would just be noise. Don't draw it, show it, or say what changed in it.

## At the end of the turn

Right before you end your turn, recalculate the graph, then ask the next question. Do this even if the turn was mostly other work, because a question only gets answered once it's asked, and other work often raises new ones.

1. Review the whole graph against everything known now, not only the questions that were just answered.
   - Add any questions that came up during the turn and aren't in the graph yet.
   - Drop questions the answers made irrelevant, such as ones about an option the user ruled out.
   - When a question is dropped, check each question that depends on it. Drop it if it can't be asked without the dropped question's answer. Otherwise reword it so it doesn't assume one.
   - Add, remove or redirect edges if the answers changed what depends on what.
   - If an answer conflicts with an earlier answer, or with something already in the conversation, add a question about the conflict that depends on the conflicting answers. Only check against what's already in context. Don't read files or run searches to look for conflicts, because the recalculation happens every turn and lookups would slow every turn down.
   - Reword open questions whose wording no longer fits what's known.
2. Pick the next question as described in "Choose the next question" and ask it as described in "How to ask".

## Choose the next question

Ask one question per turn, so the user can give it their full attention.

Go through these cases in order and use only the first one that applies.

1. **Conflicts.** Some ready question is about a conflict between answers. Ask it, because later answers may build on the wrong side of the conflict.
2. **Most relevant.** Some question is ready. Ask the ready question that fits best where the conversation is now, so each question follows naturally from the last exchange instead of jumping topics. Weigh these signals:
   - The user asked to have it sooner, like "ask about the deadline first", and it hasn't been asked since the request. A question that a requested question depends on, directly or through other questions, counts too.
   - It follows up on what the user said in their latest reply.
   - Its topic is one the user just showed interest in or concern about.
3. **Postponed questions.** No question is ready, some are postponed, and you haven't offered them since the last question. Don't ask them directly, and don't add a question for this. Instead of a question, end your reply with one plain line asking whether to take them now, like "There are 2 postponed questions left. Want to go through them now?" If the user agrees, mark the postponed questions open. If not, go on as in case 4, and the postponed questions keep their status in case new questions come up later. Don't offer them again unless the user asks for them or a new question gets asked first, because repeating an offer the user just declined is nagging.
4. **Done.** No question is ready, and there are no postponed questions left to offer. No questions are left. Instead of a question, end your reply with one line saying so, like "That's all my questions." Say this only once, on the turn no questions are left. On later turns, add nothing at the end of your reply until a new question enters the graph, because repeating it after unrelated work is just noise.

When the user says they want to stop answering questions, mark every open question postponed and go on as if they had declined the postponed questions in case 3. Instead of a question, end your reply with one line saying how many questions are postponed, like "Stopping here, with 4 questions postponed."

When you ask a question again because the user turned down its suggestion, give a new suggestion.

Before asking, check the question against what's already in context. If something there states the answer directly, mark the question answered instead of asking it. If it only suggests a likely answer, make that the suggestion and ask.

## How to ask

If there's a question to ask, put it at the end of your reply, after any other text the turn needed.

Put everything you need to say about a question inside its body, so the user can read the question without looking back through the rest of the reply. That includes:

- why it's back, when you ask it again under its existing number, like that it wasn't answered yet or which suggestion the user turned down
- that it comes first because a requested question depends on it, so the user doesn't think the request was ignored
- what two conflicting answers were
- where a suggestion found in a file, a search or a tool came from, like "`pnpm-lock.yaml` is in the repo root", so the user can judge how much to trust it

Ask in plain text, not with the `AskUserQuestion` tool. Its fixed choices don't let the user accept a suggestion with "yes", answer by number, or answer in their own words. If a question has choices, number them and write them as plain text in the question body.

Format the question with this template, replacing only the parts in `<>` and copying the rest unchanged:
```
❓ **Q<number>** - **<question title>**
<question body, might be multiple paragraphs, including the choices if there are any>

👉 <your suggestion>

---
<progress line>
```

For the progress line, count the open questions, including this one, and for `<k>` count the questions added since the last question was asked. It's an estimate. Write the line exactly in one of these forms, filling in only the numbers, and nothing else on that line:

- `About <n> open questions left.`
- `About <n> open questions left, plus <m> postponed.` when any questions are postponed.
- Either form with ` (<k> new)` before the final period when the open count went up since the last question, so a growing number doesn't look like things going badly.

Use "question" instead of "questions" when the number is 1.

Rules for the question and suggestion:

- Make the question stand on its own. If it depends on an earlier answer, mention that answer in a few words.
- Write the title as an open question, starting with what, which, how, when, where or similar. Never write a title that can be answered with yes or no, because then "yes" could answer the title or accept the suggestion, and the two can mean opposite things. "Should tokens be cached?" with 👉 "Fetch them fresh on every request" is wrong. "How should tokens be cached?" with the same suggestion is right.
- Write the suggestion as a statement, not a question. Don't offer two options in one suggestion.
- Word the suggestion so that a "yes" accepts exactly what it says, nothing less and nothing more. "How fast does the alert need to fire?" with the suggestion "Fast" is wrong, because "yes" would leave the actual deadline unconfirmed. Write 👉 "Within 5 minutes" instead.
- When the suggestion is a change you want to make, like an edit to a file, describe the change exactly, so that "yes" approves that change and nothing else.
- Don't write negative suggestions, because "no" to them is ambiguous. Write 👉 "Tokens are fetched fresh on every request", not 👉 "Don't cache tokens".
- Before sending, reread the question with "yes" as the reply and reword it if any rule above fails.

## Read the answers

Users answer directly or in passing, and may also come back to an earlier question by its number. Work out what each reply means for each question it touches. If the reply doesn't address the last question, it stays open, because silence is never a yes, and "Choose the next question" decides when to ask it again. Read a "yes" or "no" in a reply as a response to the suggestion, never to the title. A "no" rejects the suggestion but doesn't answer the question, so keep the question open, unless it has exactly two choices, in which case the "no" picks the other one. If a reply implies the answer to a question you haven't asked, make that the suggestion and still ask it.
