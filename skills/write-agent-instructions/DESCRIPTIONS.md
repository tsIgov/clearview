# Descriptions

A skill's description is what an agent reads to decide whether to load the skill. The agent reads it next to every other skill's description, before it has seen the body. A skill is model-invocable unless its frontmatter sets `disable-model-invocation: true`, and then only the user can start it.

Open with one concise sentence saying what the skill does, leaving out how it does it, because the agent needs only enough to match the skill to a task.

For a model-invocable skill, list the situations and phrasings that should trigger it, because the agent loads the skill only when the task matches them.

For a model-invocable skill, name nearby situations that shouldn't trigger it, so the agent can tell the skill apart from others with similar descriptions.

Word the triggers so the agent can tell this skill apart from every other skill without reading the body.

For a skill only the user can invoke, write just the one-sentence summary, because the agent never decides whether to load it, and the summary is what the user sees in the slash-command menu.

The body rules under "Wording" and the rule on conditions in "Instructions" apply to descriptions too.
