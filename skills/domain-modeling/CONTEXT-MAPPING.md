# Context mapping

A relationship between two collaborators says how their models and teams influence each other. A collaborator is another bounded context, or anything else a canvas lists under inbound or outbound communication, like a frontend or an external system.

One side is upstream, meaning its model shapes what the other side has to work with. The other side is downstream. Each side takes a pattern.

Patterns an upstream takes:

- **Open host service.** The upstream offers a protocol that any downstream can use, instead of building a separate integration for each.
- **Published language.** The data exchanged follows a documented format that both sides use, owned by neither side's internal model.

Patterns a downstream takes:

- **Conformist.** The downstream adopts the upstream's model as it is, with no translation.
- **Anticorruption layer.** The downstream translates the upstream's model into its own at the boundary, so the upstream's terms don't leak in.

Patterns both sides take together:

- **Shared kernel.** A piece of model that both sides own and change only by agreement.
- **Partnership.** The two teams plan and release changes together, and each side fails if the other does.
- **Customer-supplier.** The upstream plans its changes around the downstream's needs, and the downstream has a say in what the upstream delivers.

A relationship can also be:

- **Separate ways.** No integration. Each side solves the problem on its own.

## Checking a relationship

- The patterns on the two sides must agree with each other. A downstream can't be both conformist and behind an anticorruption layer. A shared kernel or partnership names both sides, not only one.
- The patterns must agree with who shapes the messages. The side whose model defines a message is usually upstream of the side that has to accept it. When it isn't, ask why.
- Separate ways means no messages. If messages flow between the two sides, the relationship needs another pattern.
- A conformist downstream uses the upstream's terms. If its canvas defines those concepts differently, something has to translate, which makes it an anticorruption layer. Ask which one it is.
