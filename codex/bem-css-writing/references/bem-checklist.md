# BEM Quick Checklist

Use this checklist to validate BEM compliance.

- Each block is a standalone component with a clear, semantic name.
- Each element inside a block has its own class.
- Words are separated with single hyphens.
- Elements use double underscores (`block__element`).
- Modifiers use double dashes (`block--modifier`).
- Base block class is always present when a modifier is used.
- Modifiers change appearance, not structure.
- Selectors are kept flat; avoid tag selectors and deep nesting.
- No class name is reused for unrelated components (avoid collisions).
- Blocks remain independent; avoid cross-block overrides.
- Do not chain elements (`block__part__subpart`).
- Use separate blocks for separate components; avoid making the whole page a single block.
- Use element modifiers (`block__element--modifier`) for element-specific variants.
- Use block modifiers plus descendant selector when the block state affects elements (`block--state .block__element`).
- Utilities (e.g., `.caps`, `.u-hidden`) can remain outside BEM when they are not tied to a block.
