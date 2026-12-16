---
name: explore-domain
description: "Explore an idea that might change the domain model. Runs the contemplate skill on the idea with the domain-modeling skill loaded, so contradictions with the model and drift from it come up as questions, and accepted changes are written to the canvases, map and ADRs."
argument-hint: "[the domain idea to explore]"
disable-model-invocation: true
---

# Explore domain

Invoke the `clearview:domain-modeling` skill with the Skill tool. Running this skill counts as the user asking for domain modeling.

Then invoke the `clearview:contemplate` skill with the Skill tool, passing the idea as its argument: $ARGUMENTS
