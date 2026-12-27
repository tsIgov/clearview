---
name: ai-engineer
description: "Sets the rules for text that an agent reads as instructions. Use when writing, editing or reviewing a skill, a sub-agent, the description of either, a CLAUDE.md file, an output style, a prompt for a sub-agent or a memory file, including when another skill, such as one for creating skills, drives the work. Not for READMEs, docs or code comments written for people."
---

# AI engineer

An instruction file is any text an agent reads as instructions: a skill, a sub-agent definition, the description of either, a CLAUDE.md file, an output style, a prompt passed to a sub-agent or a memory file. A body is an instruction file's text apart from its frontmatter. Apply these rules to every instruction file you write or edit, whatever the prompt asked for, because the agent that reads the file later can act only on what its text says.

When you write or edit the description of a skill or a sub-agent, read [DESCRIPTIONS.md](DESCRIPTIONS.md) first, because a description is judged by different rules from a body.

## What a sentence can be

Every sentence in a body is one of four kinds:

- **Fact**: a statement of what's true. A definition is a fact about what a term means.
- **Example**: a concrete case that shows what an instruction or fact means in practice.
- **Instruction**: a sentence in the imperative mood that tells the agent what to do. Conditionals, prohibitions, templates and references to other files are instructions too.
- **Heading**: a title that names what a section covers.

Cut every sentence that is none of the four, because it adds length without changing what the agent does. Leave out role statements like "You are an expert technical writer" for the same reason. Leave out emphasis such as "IMPORTANT", "MUST" or all capitals, because it stands in for a reason without giving one. When breaking a rule is costly, say in its justification what goes wrong.

## Facts

A fact can serve instructions in other files or in the user's prompts, not only the ones in its own body.

Include a fact only when it isn't obvious from the code or the environment and an agent working in the file's scope would likely act differently without it, because any other fact only adds length.

A sub-agent sees only its definition's body and the prompt it was given, not the conversation that started it. When you write either one, include every fact from that conversation the sub-agent needs, because to the sub-agent none of it is obvious.

Define a term when it's specific to the project or the skill, or when an ordinary word is used in a narrower sense than usual, so the agent doesn't read it with its everyday meaning. Define it once, before its first use, so every later use carries that meaning.

## Instructions

Write each instruction in the imperative mood, because a requirement stated as a fact doesn't say who has to act on it.

- Wrong: "A batch holds at most 3 questions."
- Right: "Ask at most 3 questions per batch."

Put one instruction in each sentence, together with its condition and its justification, so each rule can be found and followed on its own.

Give an instruction a justification unless any competent reader would infer the same reason, because the reason is what lets the agent apply the rule in cases the text doesn't spell out. "Run the tests" needs none.

Put the justification in the same sentence as the instruction or the one right after it, so the reason stays next to its rule.

Word each condition as something the agent can observe or check, such as a file that exists, a word in the prompt or a count, because the agent can't tell whether "when the task is complex" applies.

State what to do, and add a "don't" only as a short contrast next to it, because a bare prohibition leaves the agent without an action. Write a prohibition on its own only when there's no positive alternative.

When the agent has to reproduce a format exactly, give it a template with its placeholders marked and tell it to copy the rest unchanged, because the agent treats an example as something to generalize from, not to copy.

## Examples

Include an example only when it illustrates a specific instruction or fact in the same body that an agent would likely misread without it, because examples take a lot of space and agents copy them closely.

Place each example right after the instruction or fact it illustrates.

Pair a wrong example with a right one only when the mistake is one an agent would likely make anyway. Label each one as wrong or right, because an agent can copy an unlabeled wrong example.

## Wording

Give each term one meaning and use that same term every time, because a synonym makes the agent wonder whether it means something different.

Make each sentence as short as it can be without losing meaning.

Replace vague words like "appropriate", "properly" or "relevant" with what they mean, because the agent fills them in with its own guess.

## Structure

Within a section, put facts and definitions first and the instructions that rely on them after, so each instruction makes sense on first read.

Give each section a heading that names the task or topic it covers, so the agent can find the rules for what it's doing.

Keep all instructions about one task or topic in one section and state each only once, because an agent can miss half of a rule that's split across sections, and repeated copies drift apart when one is edited.

Keep a body under 500 lines, because everything in it takes up context each time it loads.

Move a part to a separate file when it applies only under a condition that most uses of the file don't meet, such as one input type, one error case or one optional mode.

Link each separate file directly from the body, not from another separate file, because an agent may read a file linked from a linked file only partly.

## References to other files

A reference points either to one of the instruction file's own supporting files or to an outside source, such as a project file, a doc or code.

Word every reference as an instruction that says when to use the file and what to do with it: read it, run it or copy from it. The rules for instructions apply to it, justification included.

For example, a skill for filling in PDF forms might say:

- "When the form has signature fields, read `SIGNATURES.md`."
- "Run `validate.py` after every edit."

When a fact is likely to change and looking it up is cheap, point to its source instead of stating it, because a stale fact misleads an agent that trusts it.

## Check the draft

After drafting or editing an instruction file, run this check on the text you changed and fix every failure before you present the result, because agents find broken rules in finished text far more reliably than they avoid them while writing.

1. Tag each sentence as a fact, an example, an instruction or a heading, and cut or rewrite any that fits none.
2. Check each sentence against the section above for its kind, and against "Wording".
3. Check the sections, their order, the body's length and its separate files against "Structure".
4. If you changed a description, check it against [DESCRIPTIONS.md](DESCRIPTIONS.md).
