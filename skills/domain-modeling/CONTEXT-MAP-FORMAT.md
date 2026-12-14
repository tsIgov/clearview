# CONTEXT-MAP.md format

`CONTEXT-MAP.md` lives at the repository root and exists only when the project has more than one bounded context. It lists each bounded context with a one-line purpose and the path to its `CONTEXT.md`. Don't record relationships between contexts yet.

```markdown
# Context map

- **Ordering**: taking and changing customer orders. [CONTEXT.md](src/ordering/CONTEXT.md)
- **Billing**: invoicing and collecting payment. [CONTEXT.md](src/billing/CONTEXT.md)
```
