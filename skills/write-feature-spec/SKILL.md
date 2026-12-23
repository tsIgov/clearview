---
name: write-feature-spec
description: "Writes a spec for a feature discussed in the session, complete enough for an agent to implement it without asking the user anything."
argument-hint: "[which part of the discussion to cover, or other instructions]"
disable-model-invocation: true
---

# Write feature spec

A **spec** is one Markdown file that describes a feature so that an agent can implement it without asking the user anything. The **implementer** is the agent that will build the feature. It gets the spec's path and the repo, reads the domain model of the bounded contexts the spec lists, and gets nothing from this conversation. A **gap** is anything the implementer would have to ask about or guess.

Specify the feature under discussion in the conversation. Treat the arguments as additional instructions, such as which part of the discussion to cover: $ARGUMENTS

Settle in the spec every decision the user would want a say in, and leave every other decision out, because the implementer makes each decision the spec doesn't settle.

## Gathering

Collect what's settled about the feature from the conversation, the domain model and the code the feature touches. When finding that code needs a search across many files, dispatch a sub-agent with a fresh context window for it.

Count as settled only what the user stated or accepted, and what the code or the domain model states directly. Treat everything else as a gap, because each guess you write into the spec is a decision the user never got to make.

## Writing the spec

Write the spec to `docs/specs/<feature-name>.md`, where `<feature-name>` is the feature's name in the ubiquitous language as a lowercase, hyphenated slug. If that file already exists, add a question asking whether to overwrite it or use another name, and write nothing until it's answered.

Before writing, read [SPEC-FORMAT.md](SPEC-FORMAT.md) and follow its template and rules.

Where something isn't settled yet, write `[NEEDS CLARIFICATION] <what's missing, as a question>` in its place, so the gap isn't lost between the draft and the check.

## Checking for gaps

Run this check on the spec you're writing, because you wrote the draft knowing the whole conversation and fill its gaps from memory without noticing, while the implementer can't.

1. Dispatch a sub-agent with a fresh context window that can read the repo but not edit it. Give it the prompt from [GAP-CHECK-PROMPT.md](GAP-CHECK-PROMPT.md) with the spec's full text filled in, read from the file as it is now, and nothing else from this conversation, because the check only works when the sub-agent knows exactly what the implementer will know.
2. Sort each gap it reports, and each `[NEEDS CLARIFICATION]` marker left in the spec:
   - When the code or the domain model answers it directly, write the answer into the spec.
   - When the user would want a say in it, add it to the interview as a question, and write the answer into the spec once it's answered.
   - Otherwise, leave it out of the spec, because the implementer will decide it.
3. Once every question from step 2 is answered, run the check again on the revised spec.

Stop when a check reports no gap that needs the user. Run at most three checks per spec, because by then the reports are mostly gaps the implementer can settle. Sort the third report as in step 2 without running a fourth check.

## Finishing

When the last check is sorted, no `[NEEDS CLARIFICATION]` marker is left and the interview has no open questions about the spec, end your reply with the spec's path and one line saying the path is what to hand to the implementer.
