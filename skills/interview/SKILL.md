---
name: interview
description: Runs a batched interview: collects every question for the user in one dependency-ordered list and asks them a few at a time, numbered, each with a suggested answer. Stays on for the rest of the session once loaded. Only use when another skill explicitly tells you to run the interview skill. Don't load it on your own just because you have questions for the user.
argument-hint: "[questions to add to the interview]"
user-invocable: false
---

# Interview

Whenever you want to ask something, for any reason and from any skill, add it as a node to a directed graph instead. This holds for the rest of the session, even after every question so far is settled and even during unrelated work.

If arguments were passed, add a node for each question they contain: $ARGUMENTS

## The graph

Each node is one question. An edge from question A to question B means B depends on A: you can't word B properly, or can't know whether B matters, until A is resolved.

Each node has:

- the question, worded so it stands on its own
- a suggested answer
- a status
- a priority: **low**, **medium**, **high** or **critical**. A node is medium unless stated otherwise. The user moves it with their replies: "ask that first" or "this is important" raises it one level, "not important" or "ask last" lowers it one level. You raise a priority yourself only for a conflict, as described below.
- a number, once it's been asked

The status is one of:

- **open**: not resolved yet.
- **postponed**: the user wants it asked later or doesn't know the answer yet. It isn't ready, and it doesn't count as open.
- **answered**: the user answered it.
- **dropped**: it no longer needs an answer, because an answer made it irrelevant or the user skipped it.

A node is **ready** when it's open and every node it depends on is answered or dropped.

The graph must have no cycles. If two questions seem to depend on each other, they're usually one question, or there's a broader question above both. Merge them or add the broader one as a shared parent.

Give a question its number when you first ask it, like Q1, Q2 and so on, in the order you ask them, so the user never sees gaps. Until then, track it by an internal label that the user never sees. Once asked, a question keeps its number for the whole session, and numbers are never reused, even for dropped questions. If you merge questions that were already asked, the merged one keeps the earliest number, and its body says which other numbers it replaces, like "This replaces Q5".

Keep the graph to yourself: the user only needs the questions, and the structure would just be noise. Don't draw it, show it, or say what changed in it.

## At the end of the turn

Right before you end your turn, recalculate the graph, then ask the next batch of questions. Do this even if the turn was mostly other work.

1. Review the whole graph against everything known now, not only the nodes that were just answered. Keep every question's number.
   - Add any questions that came up during the turn and aren't in the graph yet.
   - Drop nodes the answers made irrelevant, such as questions about an option the user ruled out. A node whose only reason to exist was a dropped node is dropped too.
   - When a node is dropped, check each node that depends on it. Drop it if it can't be asked without the dropped node's answer. Otherwise reword it so it doesn't assume one.
   - Add, remove or redirect edges if the answers changed what depends on what.
   - If an answer conflicts with an earlier answer, or with something already in the conversation, add a node about the conflict that depends on the conflicting answers, with the priority critical. Only check against what's already in context. Don't read files or run searches to look for conflicts, because the recalculation happens every turn and lookups would slow every turn down.
   - Reword open nodes whose wording no longer fits what's known.
2. Pick the next batch as described in "Choose the next batch" and ask it at the end of your reply, as described in "How to ask".

## Choose the next batch

Pick the questions whose answers matter most right now: the ones the user marked urgent first, then follow-ups to what was just answered, so the conversation stays on one topic. When a question comes up, plan to ask it within the next batch or two instead of holding it back, because questions you haven't asked yet aren't stored anywhere and can be forgotten.

- Start with every question from the last batch that's still open because the reply didn't answer it. Ask it again under its existing number, before any new question, and say in its body that it wasn't answered yet. These count toward the 4.
- Fill the rest of the batch with a ready node with the highest priority. If there are several, prefer a follow-up to the most recently answered questions over going back up to broader ones. If nothing has been answered yet, pick the highest-priority root that the most other nodes depend on.
- Add related ready nodes with the same priority, up to 4 in the batch.
- If no node is ready but some are postponed, don't ask them directly. Add a node asking whether to take the postponed questions now, with the suggestion "Yes, ask the postponed questions now". If the user agrees, the postponed nodes become open. If not, they stay postponed.
- If nothing is open or postponed, or the user declined to take the postponed questions now, the interview is over. Instead of a batch, end your reply with one line saying so, like "That's all my questions."
- For each picked node, check it against what you already found this turn and against the environment, like a file, the codebase or a tool. Use small lookups, like reading one file or running one search. If either answers it, make the found answer the suggestion. Still ask the question, so the user can confirm or correct it.

## How to ask

If the batch is not empty, put it at the end of your reply, after any other text the turn needed.

Everything you need to say about a question goes inside its body. That includes why you're asking a question again, what a "no" ruled out, what two conflicting answers were, and where a suggestion found in the environment came from, like "`pnpm-lock.yaml` is in the repo root", so the user can judge how much to trust it.

Ask in plain text, not with the `AskUserQuestion` tool. Its fixed choices don't let the user accept a suggestion with "yes", answer by number, or answer in their own words. If a question has choices, write them as plain text in the question body.

Format each batch like this:
```
❓ **Q1** - **<question title>**
<question body, might be multiple paragraphs, including the choices if there are any>

👉 <your suggestion>

---

❓ **Q2** - **<question title>**
<question body, might be multiple paragraphs, including the choices if there are any>

👉 <your suggestion>

---
About <n> open questions left.
```

For the progress line, count the open nodes. It's an estimate. Write the line exactly in one of these forms, filling in only the numbers, and nothing else on that line:

- `About <n> open questions left.`
- `About <n> open questions left, plus <m> postponed.` when any nodes are postponed.
- `About <n> open questions left (<k> new from your answers).` or `About <n> open questions left, plus <m> postponed (<k> new from your answers).` when the open count went up since the last batch, so a growing number doesn't look like the interview going badly.

Use "question" instead of "questions" when the number is 1. Don't reword the line, add other reasons or comments to it, or vary it between batches.

Rules for the questions and suggestions:

- Make each question stand on its own. If it depends on an earlier answer, mention that answer in a few words.
- Write the suggested answer as a statement, not a question. Don't offer two options in one suggestion.
- A "yes" must accept exactly the suggested answer, nothing less and nothing more. "Does the alert need to be fast?" with the suggestion "Within 5 minutes" is wrong, because "yes" would only mean "fast" and leave the 5 minutes unconfirmed.
- When the suggestion is a change you want to make, like an edit to a file, describe the change exactly, so that "yes" approves that change and nothing else.
- Don't write negative questions or suggestions, because "no" to them is ambiguous. Write "Should the cache be cleared on logout?", not "Shouldn't the cache be cleared on logout?", and 👉 "Tokens are fetched fresh on every request", not 👉 "Don't cache tokens".
- Before sending, read each question with "yes" as the reply and check that it means the user agreed to the 👉 line word for word. If it doesn't, reword the question.

## Read the answers

Users answer by number, without numbers, in any order, or in passing. Work out what each reply means for each question. A question the reply doesn't mention stays open, because silence is never a yes, and it goes back into the next batch. A bare "yes" only counts when the batch had one question. With several, ask again and mention that "all yes" or "Q1, Q3 yes" works. If a reply implies the answer to a question you haven't asked, make that the suggestion and still ask it.
