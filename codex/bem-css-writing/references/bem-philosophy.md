# BEM Philosophy (Why It Matters)

This summary distills guidance from the new BEM reference docs in the repository root.

## Why BEM

- CSS is global: inheritance and specificity make styles leak across modules.
- BEM creates a kind of scope by using unique, component-specific classes per element.
- Low specificity is the goal; flat selectors reduce accidental overrides.
- The payoff is confidence: developers can change or extend components without hidden side effects.

## Practical Implications

- Prefer class selectors over element selectors for component styling.
- Avoid nested selectors that add specificity.
- Expect more classes in HTML; treat it as intentional, not bloat.
- Use multiple classes to compose variations instead of creating new ad-hoc components.
