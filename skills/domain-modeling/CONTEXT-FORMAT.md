# CONTEXT.md format

Each bounded context's `CONTEXT.md` is that context's canvas. For now it holds only the ubiquitous language section:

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

- Put the term in bold on its own line.
- Follow it with a definition of one or two sentences at most.
- Define what the thing is, not what it does.
- Bold other glossary terms inside a definition, but only terms defined in the same `CONTEXT.md`. Write terms from other contexts as plain words.
- Add an "Avoid:" line listing synonyms the user rejected. Leave the line out when there are none.

Group terms under subheadings when natural clusters emerge. If all terms belong to one cohesive area, a flat list without subheadings is fine.

When the same word means different things in two contexts, each `CONTEXT.md` defines it in its own way.
