# Figma conventions

Naming, layout, component, token, icon, and file-setup rules for Figma work, shared by designers and AI tools.

The rules are in [figma-conventions.md](figma-conventions.md) (currently v1.14). Raw version: https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md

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

### 2. Figma AI Agent / Figma Make

Give the agent the raw rules URL: https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md

- In Figma Make, paste the contents of `figma-conventions.md` into `guidelines/Guidelines.md`.
- In a Figma design file, paste the contents into a reference frame (for example on a `guidelines` page) and point the agent to it, or paste the rules into your prompt.

### 3. The rules

Read [figma-conventions.md](figma-conventions.md) (v1.14), and run its pre-handoff checklist before handing off any file.
