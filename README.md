# Figma conventions

Naming, layout, component, token, icon, and file-setup rules for Figma work, shared by designers and AI tools.

The rules are in [figma-conventions.md](figma-conventions.md) (currently v1.15). Raw version: https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md

To propose a change, open a pull request and add a line to the changelog at the bottom of `figma-conventions.md`.

## Setup

### 1. Claude Code (skill, recommended)

Install the skill for your user account:

```bash
mkdir -p ~/.claude/skills/figma-conventions && curl -fsSL https://raw.githubusercontent.com/kaigradert/figma-conventions/main/.claude/skills/figma-conventions/SKILL.md -o ~/.claude/skills/figma-conventions/SKILL.md
```

To install it for one project only, use `.claude/skills/figma-conventions/SKILL.md` inside that project instead.

Alternatively, add these two lines to your `CLAUDE.md` (global `~/.claude/CLAUDE.md` or the project's `CLAUDE.md`):

```markdown
Before any Figma work, fetch and follow the latest Figma conventions:
https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md
```

### Lint skill for Claude Code (`figma-lint`)

`figma-lint` audits a Figma component, node, or page against the conventions. It is read-only by default and reports findings as **Already clean**, **Clear fixes**, and **Calls for you**, and it only changes the file after you confirm.

Install it for your user account:

```bash
mkdir -p ~/.claude/skills/figma-lint && curl -fsSL https://raw.githubusercontent.com/kaigradert/figma-conventions/main/.claude/skills/figma-lint/SKILL.md -o ~/.claude/skills/figma-lint/SKILL.md
```

To install it for one project only, use `.claude/skills/figma-lint/SKILL.md` inside that project instead.

Then ask Claude Code, for example: "lint this component", "audit this Figma node", or "check against design system conventions".

It tests for:

- **Naming and descriptions:** lowercase component names; `.` structural helper containers (0 gap and padding unless intentional, never wrapping published main components); `$` content layers; `_` private slot component sets (`_{parent} : slot`); Title Case exposed nested instances; concise descriptions; `_examples` showcase frames.
- **Component-set chrome and Auto Layout:** `#9747FF` dashed inside stroke, 5px radius, clip content off, vertical Auto Layout with at least 24px padding and gap bound to `Structure` spacing, and fixed or hug width matching the variants.
- **Properties, variants, and copy:** semantic Title Case property names with no `Show ` prefix on booleans, visual property order, lowercase variant values, ordered progressions simplest first and A to Z lookup lists, optional booleans ON by default, role + noun default copy, and right-aligned stacked money.
- **Structure and Auto Layout hygiene:** Auto Layout instead of manual positioning, no redundant wrappers or background vectors, no unexplained hidden layers or effects, no detached instances, and `_examples` frames built from instances of the main component.
- **Semantic variable bindings:** the five semantic collections (`Color`, `Typography`, `Structure`, `Effects`, `Scaffolding`), paragraph spacing on long-form text, and zero legacy collections, direct `Primitives` bindings, hardcoded values, or remote styles, variables, or components.
- **Icons:** local individual icons from `icon / solid`, `icon / stroke`, and `icon / color`, and Title Case icon swap properties with empty `preferredValues`.
- **Duplicates and instance safety:** duplicate component sets, and instance overrides that a destructive change could break.

### 2. Figma AI Agent / Figma Make

Give the agent the raw rules URL: https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md

- In Figma Make, paste the contents of `figma-conventions.md` into `guidelines/Guidelines.md`.
- In a Figma design file, paste the contents into a reference frame (for example on a `guidelines` page) and point the agent to it, or paste the rules into your prompt.

### 3. The rules

Read [figma-conventions.md](figma-conventions.md) (v1.15), and run its pre-handoff checklist before handing off any file.
