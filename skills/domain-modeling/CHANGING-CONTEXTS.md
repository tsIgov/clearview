# Changing the set of contexts

**From one context to two.** Move the root `CONTEXT.md` into the root folder of the first context's code, along with the root `docs/adr/` and any other documents that belong to the context. Leave the rest of the root `docs` where it is. Create the new context's `CONTEXT.md` in its code folder and create `CONTEXT-MAP.md` at the root. If the code has no folder for a context, propose one as part of the change. Any existing ADR that now affects both contexts stays in the root `docs/adr/` and goes in `CONTEXT-MAP.md`'s list instead of moving. Update links and supersede references between the moved ADRs and those left at the root to relative paths, as in [ADR-FORMAT.md](ADR-FORMAT.md).

**A new context with no code yet.** Propose a folder for it, and create the folder with only its `CONTEXT.md` inside.

**Merging or removing contexts.** Update the canvases and the map to match. When only one context is left, move its `CONTEXT.md` to the root, merge its `docs` folder into the root `docs` folder, and delete `CONTEXT-MAP.md`. If the merged `docs` folder has file name or ADR number clashes, ask the user how to resolve them before writing, and update every link and supersede reference to a renumbered ADR in the same change.
