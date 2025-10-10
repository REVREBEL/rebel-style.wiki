# CSS Modular Architecture – Quick Guide

The CSS is separated into focused modules (e.g., **buttons**, **forms**, **cards**, **layout**, **tokens**) and stitchs them together from a single entry file as best practice. Here’s the concise playbook:
---
<br>

## Folder layout

```
/css
  /tokens/           # design tokens (colors, spacing, typography)
    _colors.css
    _spacing.css
    _typography.css
  /base/             # resets & base element styles
    _normalize.css
    _base.css
  /layout/           # grid, containers, spacing helpers
    _grid.css
    _layout.css
  /components/       # UI components
    _button.css
    _card.css
    _tag.css
    _forms.css
  /utilities/        # single‑purpose utilities (margin, text, display)
    _utilities.css

  main.css           # the single entry that imports everything
```

---
<br>

## Modules sticked together from one entry

It uses **cascade layers** + **import** to control order and specificity:

```css
/* main.css */
@layer tokens, base, layout, components, utilities;

@import url("./tokens/_colors.css") layer(tokens);
@import url("./tokens/_spacing.css") layer(tokens);
@import url("./tokens/_typography.css") layer(tokens);

@import url("./base/_normalize.css") layer(base);
@import url("./base/_base.css") layer(base);

@import url("./layout/_grid.css") layer(layout);
@import url("./layout/_layout.css") layer(layout);

@import url("./components/_button.css") layer(components);
@import url("./components/_card.css") layer(components);
@import url("./components/_tag.css") layer(components);
@import url("./components/_forms.css") layer(components);

@import url("./utilities/_utilities.css") layer(utilities);
```

> Why layers? They give a **guaranteed cascade order**: tokens < base < layout < components < utilities, so utilities can always override component defaults without !important.

**HTML only links `main.css`:**

```html
<link rel="stylesheet" href="/css/main.css">
```

---
<br>

## Module guidelines

* **Keep modules self‑contained**: a button file should only style `.button*` classes and rely on tokens for color/spacing.
* **No cross‑module reach‑ins**: avoid `.card .button { … }` inside `button.css`; put that sort of composition in the **consumer** or a small **composition** file.
* **Name clearly**: BEM‑ish or your variant system (e.g., `.button`, `.button--lg`, `.is-inverse`).
* **Lean on tokens**: reference `var(--space-sm)`, `var(--brand-5)` so themes/brand swaps don’t touch component code.
* **Prefer utilities for one‑offs**: margins, text‑align, display tweaks live in `/utilities`.

---
<br>

## Stylelint tips for modules

```jsonc
// .stylelintrc.json (excerpt)
{
  "extends": ["stylelint-config-standard"],
  "rules": {
    "no-descending-specificity": null,
    "selector-class-pattern": null,
    "comment-empty-line-before": null
  }
}
```

Add `stylelint-config-standard` to tune rules.

---
