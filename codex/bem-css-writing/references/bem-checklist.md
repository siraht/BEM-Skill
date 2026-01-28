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
