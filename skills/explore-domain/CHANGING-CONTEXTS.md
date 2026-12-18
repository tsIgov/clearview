# Changing the set of bounded contexts

ADRs stay in the root `docs/adr/` through every change below. Only their `Contexts:` lines change, as in [ADR-FORMAT.md](ADR-FORMAT.md).

**From one bounded context to two.** Move the root `BOUNDED-CONTEXT.md` into the root folder of the first bounded context's code, along with any other root documents that belong only to it, into a `docs` folder beside the canvas. Create the new bounded context's `BOUNDED-CONTEXT.md` in its code folder. If the code has no folder for a bounded context, propose one as part of the change. Add the new bounded context to the `Contexts:` line of every ADR that now affects it too. Update the moved canvas's links to ADRs to paths relative to its new place.

**Adding or splitting when there are already several.** Create each new bounded context's `BOUNDED-CONTEXT.md` in its code folder, proposing a folder if it has no code yet. When splitting, go through every ADR whose `Contexts:` line names the bounded context being split, and replace that name with the bounded contexts the decision now affects.

**Renaming a bounded context.** Change the canvas's top heading and every `Contexts:` line that names it in the same change.

**Merging or removing bounded contexts.** Update the canvases to match. When two bounded contexts merge, combine their `docs` folders into the merged one's, and replace both names in every `Contexts:` line with the merged one's name, listed once. When a bounded context is removed, drop its name from every `Contexts:` line. If that leaves an ADR with no bounded context, ask the user what to do with it. When only one bounded context is left, move its `BOUNDED-CONTEXT.md` to the root, merge its `docs` folder into the root `docs` folder, and update its links to ADRs. If combining `docs` folders produces file name clashes, ask the user how to resolve them before writing.
