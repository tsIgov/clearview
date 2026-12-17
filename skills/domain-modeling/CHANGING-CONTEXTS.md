# Changing the set of bounded contexts

**From one bounded context to two.** Move the root `CONTEXT.md` into the root folder of the first bounded context's code, along with the root `docs/adr/` and any other documents that belong to it. Leave the rest of the root `docs` where it is. Create the new bounded context's `CONTEXT.md` in its code folder and create `CONTEXT-MAP.md` at the root. If the code has no folder for a bounded context, propose one as part of the change. Any existing ADR that now affects both bounded contexts stays in the root `docs/adr/` instead of moving. Update links and supersede references between the moved ADRs and those left at the root to relative paths, as in [ADR-FORMAT.md](ADR-FORMAT.md).

**A new bounded context with no code yet.** Propose a folder for it, and create the folder with only its `CONTEXT.md` inside.

**Merging or removing bounded contexts.** Update the canvases and the map to match. When only one bounded context is left, move its `CONTEXT.md` to the root, merge its `docs` folder into the root `docs` folder, and delete `CONTEXT-MAP.md`. If the merged `docs` folder has file name or ADR number clashes, ask the user how to resolve them before writing, and update every link and supersede reference to a renumbered ADR in the same change.
