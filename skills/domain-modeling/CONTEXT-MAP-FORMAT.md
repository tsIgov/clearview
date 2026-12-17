# CONTEXT-MAP.md format

`CONTEXT-MAP.md` exists only when the project has more than one bounded context. It holds one section per bounded context. Relationships between bounded contexts belong in the canvases, not here.

```markdown
# Context map

## Ordering

Takes customer orders, tracks order lines through fulfillment, and handles backorders and cancellations.

[CONTEXT.md](src/ordering/CONTEXT.md)

## Billing

Turns delivered orders into invoices and tracks invoice payments and due dates.

[CONTEXT.md](src/billing/CONTEXT.md)
```

Each bounded context's section has:

- Its name as the heading, the same one its `CONTEXT.md` uses.
- A description of one to three sentences naming its main concepts and responsibilities. It's what you match the discussion against to decide which canvases to load, so keep it in step with the canvas's purpose section.
- A link to its `CONTEXT.md`.
