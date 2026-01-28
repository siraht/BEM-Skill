# BEM Rules (Extracted)

Source: `references/bem101transcript.md` (auto-generated transcript).

## Core Definitions

- Block: A reusable, standalone component that can be used anywhere (example: a team card).
- Element: A part inside a block that is semantically tied to it (including invisible wrappers around content).
- Modifier: A visual or behavioral variation of a block or element; it changes appearance or state, not structure.
- Blocks can contain other blocks (example: a button block inside a card block).

## Naming Grammar

- Block: `block`
- Element: `block__element`
- Modifier on block: `block--modifier`
- Modifier on element: `block__element--modifier`

## Naming Rules from the Transcript

- Use semantic, accurate names (choose shorter names if they are still clear).
- Use single hyphens for word separation (treat spaces as dashes).
- Reserve double dashes for modifiers.
- Give every element inside a block its own class so you do not depend on tag selectors.
- Keep selectors flat; avoid deep selector chains or coupling to HTML structure.

## Scope and Independence

- A block is the sole root of a component; do not make a whole page a single block.
- Do not expand a block’s scope to include unrelated parts of the UI (avoid `.page__footer` if `footer` is a standalone block).
- Use separate blocks for distinct components and bridge them in HTML or with low-specificity selectors (`.room .person`).
- Elements do not reflect full DOM hierarchy; avoid chained elements like `block__head__eye`.
- Not every class must be BEM. Utilities or generic helpers (e.g., `.caps`) can live outside the BEM system.

## Specificity and Nesting

- Prefer class-only selectors with low specificity; avoid nested selectors that raise specificity.
- A block must not override the styles of another block or its modifiers; avoid cross-block overrides.
- Avoid element type selectors (`h1`, `p`) for component styling; use classes to avoid inheritance side effects.

## Modifier Usage

- Apply the modifier to the block (example: `team-card--dark`).
- Use the modifier on the parent to style elements inside it when needed:
  - `.team-card--dark .team-card__name { ... }`
- Keep the base block class present alongside the modifier class.
- For element variants, prefer `block__element--modifier` when the change is intrinsic to the element.
- Use `block--modifier .block__element` when the change is driven by the block’s state.
