# BEM Scope and Boundaries

## Start and Stop Scope

- A block is the most logical, self-contained unit. Do not expand a block to cover the entire page.
- If two components can stand alone, they should be separate blocks.
- Elements do not mirror DOM hierarchy; avoid chained element names like `block__head__eye`.

## Elements vs Standalone Classes

- A class is a BEM element only if it is styled because it exists inside its block.
- If a class would behave the same outside the block, it may be a standalone class or utility.

## Cross-block Relationships

- Do not make one block override another block or modifier.
- If two blocks need to be aware of each other, bridge them with low-specificity selectors (e.g., `.room .person`).

## Modifiers and States

- Use `block__element--modifier` when the element itself varies.
- Use `block--modifier .block__element` when the block state affects elements.
