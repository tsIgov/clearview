# Creating the model

Work out from the README, the code and the conversation whether the project has one bounded context or several, and where each one's code lives. If the boundaries aren't clear, ask about them immediately, because everything else depends on them. Check the code against the signs in "The set of bounded contexts needs to change" in [SKILL.md](SKILL.md). When a sign points to more bounded contexts than the code's folders suggest, the boundaries aren't clear.

Gather everything the README, the code and the conversation say about each canvas section. Separate what the sources settle from what they only imply. A rule the code enforces without showing whether the business chose it is implied, and so are two names that may be the same concept. For terms, business decisions and assumptions, count only what passes their tests in [WRITING-CANVASES.md](WRITING-CANVASES.md).

Then create the files right away, in the layout described in "Where the model lives" in the `load-domain` skill's [DOMAIN-MODEL.md](../load-domain/DOMAIN-MODEL.md): a root `CONTEXT.md` for one bounded context, or `CONTEXT-MAP.md` and a `CONTEXT.md` in each bounded context's code folder for several. Read the `load-domain` skill's [CONTEXT-FORMAT.md](../load-domain/CONTEXT-FORMAT.md), and its [CONTEXT-MAP-FORMAT.md](../load-domain/CONTEXT-MAP-FORMAT.md) for several, and give each file every section heading from its format. Write only what the sources settle. Sections with nothing settled stay as headings. When the sources don't settle a bounded context's name, use a provisional one taken from its code folder, like `Billing` for `src/billing/`.

Show the user what you have created and ask them to confirm.

Then ask about everything that's implied but unconfirmed, including any provisional name. Don't ask about anything the sources never mention, except each bounded context's name and purpose if they were not already settled.
