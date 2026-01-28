---
name: bem-css-writing
description: Write, refactor, or review HTML/CSS using BEM (Block__Element--Modifier) naming. Use for generating BEM class names for components, converting selectors to BEM, or checking BEM compliance in markup/CSS.
---

# BEM CSS Writing (Claude)

## Overview

Apply BEM naming to make component styles readable, reusable, and collision-free. Use the workflow below, then include updated class names, HTML, and CSS in your response.

## Workflow

1. Identify blocks (standalone reusable components).
2. Identify elements inside each block (including wrappers).
3. Identify modifiers for visual variations or states.
4. Name classes with BEM grammar and hyphenated words.
5. Produce updated HTML and CSS; add a before-to-after mapping when refactoring.

## Response Shape

- List the block and element classes created.
- Provide updated HTML and CSS snippets.
- When refactoring, include a concise mapping from old selectors to new BEM classes.

## Rules Snapshot

- Use `block`, `block__element`, `block--modifier`, `block__element--modifier`.
- Give every element inside a block its own class; avoid styling by tag.
- Use single hyphens for word separation; reserve double dashes for modifiers.
- Keep selectors flat; prefer `.block--modifier .block__element` for modified variants.

## References

- `references/bem-rules.md` for detailed rules extracted from the transcript.
- `references/bem-checklist.md` for quick review.
- `references/bem-examples.md` for example HTML/CSS patterns.
- `references/bem-scope.md` for where BEM starts/stops and block boundaries.
- `references/bem-philosophy.md` for the rationale behind low specificity and class-only styling.
- `references/bem101transcript.md` for the full transcript source.
