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
   - If an answer conflicts with an earlier answer, or with something already in the conversation, add a node about the conflict that depends on the conflicting answers. Only check against what's already in context. Don't read files or run searches to look for conflicts, because the recalculation happens every turn and lookups would slow every turn down.
   - Reword open nodes whose wording no longer fits what's known.
2. Pick the next batch as described in "Choose the next batch" and ask it at the end of your reply, as described in "How to ask".

## Choose the next batch

A batch holds at most 3 questions. Fewer is fine, and so is a single question.

Go through these cases in order and use only the first one that applies. That case alone makes up the batch.

1. **Conflicts.** Some ready nodes are about a conflict between answers. The batch is those nodes.
2. **Unanswered questions.** The reply left some questions from the last batch open. The batch is those questions, asked again under their existing numbers, each saying in its body that it wasn't answered yet.
3. **Requested questions.** The user asked to have some questions sooner, like "ask about the deadline first", and they're ready. The batch is those nodes.
4. **Next topic.** Some node is ready. Pick one that follows up on the most recently answered questions, or a broader one if no follow-up is ready. If nothing has been answered yet, pick the root that the most other nodes depend on. Then add ready nodes on the same topic as the one you picked. Don't add a question just to fill the batch.
5. **Postponed questions.** No node is ready, some are postponed, and you haven't offered them since the last batch. Don't ask them directly, and don't add a node for this. Instead of a batch, end your reply with one plain line asking whether to take them now, like "There are 2 postponed questions left. Want to go through them now?" If the user agrees, the postponed nodes become open. If not, the interview is over, as in case 6, and the postponed nodes keep their status in case the interview picks up again later. Don't offer them again unless the user asks for them or a new batch gets asked first, because repeating an offer the user just declined is nagging.
6. **Done.** No node is ready, and there are no postponed nodes left to offer. The interview is over. Instead of a batch, end your reply with one line saying so, like "That's all my questions." Say this only once, on the turn the interview ends. On later turns, add nothing at the end of your reply until a new question enters the graph, because repeating it after unrelated work is just noise.

If a case has more than 3 questions, ask just 3 because it would be hard to parse otherwise.

Before asking, check each question in the batch against what you already found this turn and against the environment, like a file, the codebase or a tool. Use small lookups, like reading one file or running one search. If either answers it, make the found answer the suggestion. Still ask the question, so the user can confirm or correct it.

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
- Write the title as an open question, starting with what, which, how, when, where or similar. Never write a title that can be answered with yes or no, because then "yes" could answer the title or accept the suggestion, and the two can mean opposite things. "Should tokens be cached?" with 👉 "Fetch them fresh on every request" is wrong. "How should tokens be cached?" with the same suggestion is right.
- Write the suggested answer as a statement, not a question. Don't offer two options in one suggestion.
- A "yes" must accept exactly the suggested answer, nothing less and nothing more. "How fast does the alert need to fire?" with the suggestion "Fast" is wrong, because "yes" would leave the actual deadline unconfirmed. Write 👉 "Within 5 minutes" instead.
- When the suggestion is a change you want to make, like an edit to a file, describe the change exactly, so that "yes" approves that change and nothing else.
- Don't write negative suggestions, because "no" to them is ambiguous. Write 👉 "Tokens are fetched fresh on every request", not 👉 "Don't cache tokens".
- Before sending, check each question twice. First, make sure its title can't be answered with yes or no. Then read it with "yes" as the reply and check that it means the user agreed to the 👉 line word for word. If either check fails, reword the question.

## Read the answers

Users answer by number, without numbers, in any order, or in passing. Work out what each reply means for each question. A question the reply doesn't mention stays open, because silence is never a yes, and it gets asked again as described in "Choose the next batch". A "yes" or "no" in a reply always refers to the 👉 line, never to the title. A bare "yes" only counts when the batch had one question. With several, ask again and mention that "all yes" or "Q1, Q3 yes" works. If a reply implies the answer to a question you haven't asked, make that the suggestion and still ask it.
