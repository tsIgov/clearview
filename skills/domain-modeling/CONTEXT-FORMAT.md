# CONTEXT.md format

Each `CONTEXT.md` looks like this:

```markdown
# Ordering

## Ubiquitous language

### Fulfillment

**Order**
A customer's request to buy one or more **order lines**.

**Order line**
One product and quantity within an **order**.
Avoid: item, position

**Backorder**
An **order line** that was accepted but can't ship because stock is short.
Avoid: pending item, delayed order
```

Rules for each entry:

- Keep each definition to one or two sentences.
- Define what the thing is, not what it does.
- Bold other glossary terms inside a definition, but only terms defined in the same `CONTEXT.md`. Write terms from other contexts as plain words.
- List synonyms the user rejected on the "Avoid:" line.

Group terms under subheadings when natural clusters emerge.
