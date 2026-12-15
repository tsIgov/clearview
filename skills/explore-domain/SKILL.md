---
name: explore-domain
description: "Explore an idea that might change the domain model. Runs the clarify skill on the idea with the domain-modeling skill loaded, so contradictions with the model and drift from it come up as you go, and agreed changes are written to the canvases, map and ADRs."
argument-hint: "[the domain idea to explore]"
disable-model-invocation: true
---

# Explore domain

Your job is to clarify an idea that might change how the domain model looks, while the domain-modeling skill keeps the model in step with it.

The idea is whatever the user passed as arguments: $ARGUMENTS

## Start

1. Invoke the `clearview:domain-modeling` skill with the Skill tool. Running this skill counts as the user asking for domain modeling, so if the repo has no `CONTEXT.md` or `CONTEXT-MAP.md`, domain-modeling proposes its inferred first model now, before any questions.
2. Then invoke the `clearview:clarify` skill with the Skill tool, passing the idea as its argument. If no idea was passed, pass nothing and let clarify use its own fallback.

Follow both skills for the rest of the session.

## How the two skills work together

Domain-modeling follows the clarification and interrupts it whenever it notices a finding, exactly as its "When to interrupt" and "How to interrupt" sections describe. Clarify's rule that nothing but questions and the progress line may appear doesn't apply to these interruptions.

Handle each interruption to the end before going back to the questions. When the user agrees to a change, show the diff and write it once they approve it, as domain-modeling's "Writing changes" section describes.

After each interruption, review the whole question graph against its outcome, the same way clarify does after a batch of answers. An accepted or rejected change can answer questions, drop them or raise new ones. Then continue with the next batch.
