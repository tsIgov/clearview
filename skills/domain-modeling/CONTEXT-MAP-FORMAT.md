# CONTEXT-MAP.md format

`CONTEXT-MAP.md` exists only when the project has more than one bounded context. It holds one section per context and a list of global ADRs. Relationships between contexts belong in the canvases, not here.

```markdown
# Context map

## Ordering

Takes customer orders, tracks order lines through fulfillment, and handles backorders and cancellations.

[CONTEXT.md](src/ordering/CONTEXT.md)

## Billing

Turns delivered orders into invoices and tracks invoice payments and due dates.

[CONTEXT.md](src/billing/CONTEXT.md)

## ADRs

- [0001 Use events between contexts](docs/adr/0001-use-events-between-contexts.md): contexts integrate through published events, not shared tables.
```

Each context section has:

- The context's name as the heading, the same one its `CONTEXT.md` uses.
- A description of one to three sentences naming the context's main concepts and responsibilities. It's what you match the discussion against to decide which canvases to load, so keep it in step with the canvas's purpose section.
- A link to the context's `CONTEXT.md`.

The ADRs section lists global ADRs from the root `docs/adr/` folder, with the same entry format and Declined and Superseded markers as a canvas's ADR section. See [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md).

