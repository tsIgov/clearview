# Descriptions

A description is what an agent reads to decide whether to use a skill or a sub-agent: to load the skill or to delegate a task to the sub-agent. The agent reads it next to every other description of its kind, before it has seen the body. A skill is model-invocable unless its frontmatter sets `disable-model-invocation: true`, and then only the user can start it. A sub-agent is always model-invocable.

Open with one concise sentence saying what the skill or sub-agent does, leaving out how it does it, because the agent needs only enough to match it to a task.

For a model-invocable skill or sub-agent, list the situations and phrasings that should trigger it, because the agent uses it only when the task matches them.

For a model-invocable skill or sub-agent, name nearby situations that shouldn't trigger it, so the agent can tell it apart from others with similar descriptions.

Word the triggers so the agent can tell this skill or sub-agent apart from every other one without reading the body.

For a skill only the user can invoke, write just the one-sentence summary, because the agent never decides whether to load it, and the summary is what the user sees in the slash-command menu.

The body rules under "Wording" and the rule on conditions in "Instructions" apply to descriptions too.
