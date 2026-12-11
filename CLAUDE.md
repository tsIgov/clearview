# Clearview

This repo is the `Clearview` Claude Code plugin. It's developed by running `claude --plugin-dir .` from the repo root, so the plugin is always loaded in sessions here.

When this file mentions an output style or skill by name (for example the `Natural` output style), it means the one defined in this plugin (`output-styles/`, `skills/`). Treat it as installed and available, under the plugin namespace where one applies (e.g. `clearview:Natural`). Don't copy it into `.claude/` or change settings to make it resolve.

## Output style

Always write in the `clearview:Natural` output style (`output-styles/natural.md`) unless I say otherwise.
