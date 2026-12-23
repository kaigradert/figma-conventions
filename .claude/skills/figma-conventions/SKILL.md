---
name: figma-conventions
description: Use before building, editing, renaming, or reviewing anything in Figma so files follow the design system naming, variable, icon, and component conventions.
---

# Figma conventions

These rules apply to every Figma file in the design system, for people and AI tools alike.

## Get the latest rules

The source of truth is `figma-conventions.md` in the public repo [kaigradert/figma-conventions](https://github.com/kaigradert/figma-conventions).

1. Before any Figma work, fetch the latest version:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md
   ```
2. If the fetch fails, fall back to `figma-conventions.md` in a local checkout of the repo, if you have one. If neither is available, say so before continuing.
3. Follow the fetched rules over anything remembered from an earlier session.

## How to work

- Read the whole document before building, editing, renaming, or reviewing a file.
- Keep changes consistent with existing components, variables, and styles.
- Respect manual edits: if a designer moved or restyled things since the last pass, leave them and mention it.

## Before handing off

Run the pre-handoff checklist at the end of `figma-conventions.md` on every page you touched, fix anything it flags, and screenshot each screen to look at it before saying it's done.
