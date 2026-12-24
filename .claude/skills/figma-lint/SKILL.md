---
name: figma-lint
description: Lint, audit, or check a Figma component, node, or page against the design system conventions. Use when asked to "lint this component", "audit this Figma node", "check against design system conventions", or "run a design system sanity check".
---

# Figma lint

Checks Figma components and screens against the design system conventions and reports what is clean, what can be fixed safely, and what needs the designer's decision.

## Before you start

1. Fetch the latest conventions, which are the source of truth:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/kaigradert/figma-conventions/main/figma-conventions.md
   ```
   If the fetch fails, use `figma-conventions.md` from a local checkout of the repo. If the conventions and this checklist ever disagree, the conventions win; mention the mismatch in the report.
2. Identify the target node(s): the current selection, or the node the designer names or links.

## Workflow

1. **Read only by default.** Inspect the target with the Figma MCP (`use_figma` or the equivalent read tools). Do not change anything during the audit.
2. Walk the whole subtree of each target: the component set, its variants, nested instances, layers, properties, and every bound variable and style.
3. Compare what you find against every category in "What it tests for" below.
4. Return a report grouped into three sections:
   - **Already clean:** categories that pass, in one line each.
   - **Clear fixes:** issues with one obvious fix that follows the conventions. Give the node name and id, what is wrong, and the proposed fix.
   - **Calls for you:** anything ambiguous, anything that would change the look, and any destructive or structural change (deleting, detaching, swapping components, restructuring variants). Explain the options.
5. **Only change the file after the designer confirms** a fix or says "fix as needed". Apply only the confirmed fixes.
6. **Verify after fixing:**
   - Re-run the checks on the changed nodes.
   - Confirm there are zero legacy or remote bindings left on the changed nodes.
   - Confirm existing instances are still linked and kept their overrides.
   - Screenshot the target before and after and compare, to confirm visual fidelity. Report any visual change.

## What it tests for

### 1. Naming and descriptions

- Components and component sets use lowercase, readable words with spaces, with ` / ` for hierarchy (`tab bar / item`).
- Structural helper Auto Layout containers use the `.` prefix and are named after what they hold (`.header`, `.footer`, `.cardIcon`). They default to `0` gap and `0` padding unless spacing is intentional and bound. Published main components are never wrapped in a `.`-prefixed frame, section, or page, because Figma treats those as unpublished.
- Content layers that code references use `$` + camelCase, subject first (`$label`, `$blurb`, `$vector`, `$productImage`).
- Private, unpublished slot component sets use a leading `_` and a ` : slot` suffix: `_{parent} : slot` (for example `_form / input : slot`, `_button : slot`).
- Exposed nested instances use short, semantic Title Case names (`Label`, `Input Content`, `Footer`, `Icon`). Unexposed instances keep their lowercase component name.
- Component descriptions are present where useful and concise.
- Example showcase sections and frames are named `_examples` (lowercase, plural, leading underscore), never `_Examples` or `_Example`.
- No default layer names (`Frame 12`, `Rectangle 3`, `Vector`).

### 2. Component-set chrome and Auto Layout

- Component sets have Figma's default chrome: a `#9747FF` 1px dashed inside stroke, `5px` corner radius, and `Clip content` off.
- Component sets use vertical Auto Layout with at least `24px` padding and `24px` gap (larger for larger elements), bound to `Structure` `spacing/*`.
- If instances need `fill`, the set uses `fixed` width and its variants may be `fill` or fixed. This includes single-variant sets used so the child can be `fill`. If instances should `hug`, the set and its variants use `hug`.
- Auto Layout canvas stacking is First on top.

### 3. Properties, variants, and copy

- Component property names are semantic Title Case (`Field Type`, `Input Type`, `State`, `Size`), with no generic `Variant` or `Slot`.
- Boolean visibility properties have no `Show ` prefix (`Label`, `Blurb`, `Footer`, `Chevron`, `Clear`).
- Non-variant properties are ordered in the panel to match the canvas, top to bottom and left to right (variant properties stay pinned at the top by Figma).
- Variant values are lowercase words with spaces (`Input Type=plain`).
- Ordered progressions are sorted simplest or default first, on the canvas, in the layers panel, and in the variant dropdown: sizes (`small, medium, large`), states (`idle, focus, success, error` or `default, hover, pressed, disabled`), and simple-to-complex types (`input → textarea`).
- Open-ended lookup lists (icons, brands, logos) are sorted A to Z.
- Every optional boolean element on a main component is ON (`true`) by default.
- Default copy on main components uses role + noun two-word defaults matching the slot's casing (`Section title`, `Field label`, `Button label`, `Hint text`), or `Sample text` when the slot has no obvious role.
- Stacked money and currency values are right-aligned.

### 4. Structure and Auto Layout hygiene

- Containers use Auto Layout rather than manual x/y positioning. Absolute positioning is only for real overlays, named for what they are (for example `.badge`).
- No redundant wrapper frames, and no background track or shape vectors where the Auto Layout frame itself can hold the fill, stroke, and radius (with `strokesIncludedInLayout` off when needed).
- No hidden layers without a stated purpose, and no unexplained hidden effects.
- No detached instances. Repeated UI is made of instances.
- `_examples` frames always show instances of the main linted component, never a duplicate component.

### 5. Semantic variable bindings (five collections, zero legacy or remote)

UI components bind to the semantic collections:

- **Color:** `text`, `textAccent`, `surface`, `surfaceAccent`, `border`, `borderAccent`, `overlay`, `absolute`.
- **Typography:** `font-family`, `font-size`, `line-height`, `tracking`, and the `sans serif` / `serif` weights. UI components bind typography variables and do not use text styles.
- **Structure:** `spacing/*` (including `paragraphSpacing` greater than `0` on long-form text such as descriptions, blurbs, and textarea copy), `radius/*`, `stroke-weight/*`.
- **Effects:** `blur/*`, `shadow/*`, `opacity/*`.
- **Scaffolding:** `figma/*`, `laundry/*`. Laundry variables are for exploration only and should be resolved before handoff.

Flag:

- Any binding to a legacy collection (`--Semantics`, `TailwindCSS`, `editorialist.com`).
- Any direct binding to `Primitives` on a UI component.
- Any hardcoded raw colour or number where a token exists. `0` gap and padding are exempt.
- Any remote or external style, variable, or component.

### 6. Icons

- Icons are instances of local individual `56×56` icon components from `icon / solid`, `icon / stroke`, or `icon / color`.
- Monochrome icons use a single `$vector` art layer.
- No icons from retired master `icon` variant sets or from remote icon libraries.
- Icon Instance Swap properties use Title Case names (`Icon`, `Icon Clear`) with `preferredValues: []`.

### 7. Duplicates and instance safety

- Flag duplicate component sets or components that look like copies of the target.
- Before suggesting any destructive or structural change, check existing instances of the component for overrides that the change could break, and list what you find under "Calls for you".

## Report format

```markdown
## Lint: <target name> (<node id>)

### Already clean
- ...

### Clear fixes
- <node name> (<node id>): <issue> → <proposed fix>

### Calls for you
- <node name> (<node id>): <issue> — <options>
```
