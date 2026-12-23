# Gap check prompt

Copy this prompt, replacing only `<the spec's full text>`:

```
The spec is between the <spec> tags below. Read every file it links to. Read the domain model of each bounded context it lists under "Affected bounded contexts". Read the code the spec points to as far as you need. Don't edit any file.

Picture yourself implementing the feature from this spec and the repo alone, with no one to ask. List every gap: each point where you would have to ask someone or guess. Count as a gap:
- a behavior without a concrete expected result
- a term the spec uses that neither it, a linked file nor that domain model defines
- a user story or acceptance criterion that contradicts that domain model
- a link that doesn't resolve
- a contradiction between the spec and the code, or within the spec
- a choice you'd have to make that the spec doesn't settle
- a [NEEDS CLARIFICATION] marker

Don't report wording or style suggestions.

For each gap, give the spec section it belongs to, what you would have to ask or guess, and the options you see. Reply with the list only. If there are no gaps, reply "No gaps."

<spec>
<the spec's full text>
</spec>
```
