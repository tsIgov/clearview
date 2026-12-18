# Context mapping

A relationship between two collaborators says how their models and teams influence each other. A collaborator is another bounded context, or anything else a canvas lists under inbound or outbound communication, like a frontend or an external system.

In most relationships one side is upstream, meaning its model shapes what the other side has to work with, and the other is downstream. Each side takes a pattern. Shared kernel and partnership are mutual and have no upstream.

Patterns an upstream takes:

- **Open host service.** The upstream offers a protocol that any downstream can use, instead of building a separate integration for each.
- **Published language.** The data exchanged follows a documented format that both sides use, owned by neither side's internal model.

Patterns a downstream takes:

- **Conformist.** The downstream adopts the upstream's model as it is, with no translation.
- **Anticorruption layer.** The downstream translates the upstream's model into its own at the boundary, so the upstream's terms don't leak in.

Patterns both sides take together:

- **Shared kernel.** A piece of model that both sides own and change only by agreement.
- **Partnership.** The two teams plan and release changes together, and each side fails if the other does.
- **Customer-supplier.** The upstream (supplier) plans its changes around the downstream's (customer's) needs, and the downstream has a say in what the upstream delivers.
