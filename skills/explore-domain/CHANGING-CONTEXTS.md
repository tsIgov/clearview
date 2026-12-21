# Changing the set of bounded contexts

ADRs stay in the root `docs/adr/` through every change below. Only their `contexts` lists change, as in [ADR-FORMAT.md](ADR-FORMAT.md). Set an ADR's date to today when you change its list. Whenever a canvas moves, update its links to ADRs to paths relative to its new place.

**Adding or splitting a bounded context.** If the only canvas is the root `BOUNDED-CONTEXT.md`, first move it as in **Moving the root canvas into a code folder**. Create each new bounded context's `BOUNDED-CONTEXT.md` in its code folder, proposing a folder if it has no code yet. When adding, put the new bounded context in the `contexts` list of every ADR that now affects it. When splitting, go through every ADR whose `contexts` list names the bounded context being split, and replace that name with the bounded contexts the decision now affects.

**Moving the root canvas into a code folder.** Move the root `BOUNDED-CONTEXT.md` into the root folder of its bounded context's code, proposing a folder if it has no code yet.

**Renaming a bounded context.** In the same change, update the canvas's top heading, the communication subsection headings and Relationship lines that name it in other canvases, and every `contexts` list that names it.

**Merging or removing bounded contexts.** Update the canvases to match. When two bounded contexts merge, replace both names in every `contexts` list with the merged one's name, listed once. When a bounded context is removed, drop its name from every `contexts` list. If that leaves an ADR with no bounded context, ask the user what to do with it. When only one bounded context is left, move its `BOUNDED-CONTEXT.md` to the root.
