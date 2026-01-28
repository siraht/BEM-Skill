# BEM Rules (Extracted)

Source: `references/bem101transcript.md` (auto-generated transcript).

## Core Definitions

- Block: A reusable, standalone component that can be used anywhere (example: a team card).
- Element: A part inside a block (including invisible wrappers around content).
- Modifier: A visual variation of a block or element; it changes appearance, not structure.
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

## Modifier Usage

- Apply the modifier to the block (example: `team-card--dark`).
- Use the modifier on the parent to style elements inside it when needed:
  - `.team-card--dark .team-card__name { ... }`
- Keep the base block class present alongside the modifier class.

