# CSS Color Variable Wiring – Explained

This explains how the **color utilities** (e.g. `.is-color-1`) feed **component bases** (e.g. `.btn`, `.card`, `.tag`) via CSS custom properties, and how fallbacks + overrides work.

---

## 1) Source of truth: the color pair

```css
/* Attach a color pair to any element via a single class */
.is-color-1 { --c-raw: var(--rev-color-1); --c-ink: var(--rev-color-1-inverse); }
.is-color-2 { --c-raw: var(--rev-color-2); --c-ink: var(--rev-color-2-inverse); }
.is-color-3 { --c-raw: var(--rev-color-3); --c-ink: var(--rev-color-3-inverse); }
.is-color-6 { --c-raw: var(--rev-color-6); --c-ink: var(--rev-color-6-inverse); }

/* Safe defaults if no .is-color-* present */
:root { --c-raw: transparent; --c-ink: inherit; }
```

* `--c-raw` = the **background/border** color for a theme (e.g., brand color).

* `--c-ink` = the **foreground/text** color that contrasts with `--c-raw`.

* You apply **one** `.is-color-*` class on any element; that **defines the pair** for that element and its descendants (normal cascade/inheritance of custom properties).

> If no `.is-color-*` is present, components fall back to `transparent`/`inherit` from `:root` so they don’t break.

---
<br>

## 2) Component bases: derive working vars (with self‑fallbacks)

```css
/* inside .btn, .tag, .card base rules */
/* derive visuals from color pair */
--c-bg:     var(--c-bg,     var(--c-raw));
--c-fg:     var(--c-fg,     var(--c-ink));
--c-border: var(--c-border, var(--c-raw));
--c-shadow: var(--c-shadow, var(--c-ink));

background-color: var(--c-bg);
color:            var(--c-fg);
border-color:     var(--c-border);
box-shadow: 0 0 0 2px var(--c-shadow), 6px 6px 0 0 var(--c-shadow);
```

**What’s happening:**

* Each component computes **working variables** (`--c-bg`, `--c-fg`, `--c-border`, `--c-shadow`).
* The left side of each line **defines the variable on the element itself**.
* The right side uses `var(--c-bg, var(--c-raw))` which means:

  1. If **some ancestor** (or a variant like `.is-inverse`) already set `--c-bg`, use that; otherwise
  2. Fall back to the **base pair** (`--c-raw`/`--c-ink`) coming from `.is-color-*`.

So, order of resolution for `background-color` is:

1. `--c-bg` (if explicitly provided by a variant/override on this element)
2. else `--c-raw` (from `.is-color-*` or `:root` default)

Same idea for `color`, `border-color`, and `box-shadow`.

---
<br>

## 3) Variants are just remaps

```css
/* Inverse works anywhere you add it */
.is-inverse {
  --c-bg:     var(--c-ink);
  --c-fg:     var(--c-raw);
  --c-border: var(--c-ink);
  --c-shadow: var(--c-raw);
}
```

* `.is-inverse` **overrides** the working variables *before* the component reads them, flipping roles of raw/ink.
* No per‑color duplication; the remap is generic and works with any `.is-color-*`.

> You can create other variants the same way (e.g., `.is-quiet { --c-bg: transparent; --c-border: color-mix(in srgb, var(--c-raw) 40%, transparent); }`).

---
<br>

## 4) How the pieces link (mental model)

```
.rev tokens  →  .is-color-* (sets --c-raw / --c-ink)
                 ↓ (cascade)
component base (.btn/.tag/.card) defines working vars:
  --c-bg := existing --c-bg OR fallback to --c-raw
  --c-fg := existing --c-fg OR fallback to --c-ink
  ...
                 ↑ (optional overrides)
          variants like .is-inverse remap --c-bg/--c-fg...
```

---
<br>

## 5) Concrete examples

### A) Simple button with color 1

```html
<a class="btn is-color-1">Click</a>
```

* `.is-color-1` sets `--c-raw/# --c-ink`.
* `.btn` maps `--c-bg → --c-raw`, `--c-fg → --c-ink`, etc.
* Result: background = color 1, text = its inverse.

### B) Inverse button

```html
<a class="btn is-color-1 is-inverse">Click</a>
```

* `.is-inverse` sets `--c-bg` to `--c-ink` and `--c-fg` to `--c-raw`.
* `.btn` sees `--c-bg` already defined → uses it (no fallback to `--c-raw`).

### C) Parent‑scoped color

```html
<div class="is-color-3">
  <a class="btn">Child button</a>
</div>
```

* Parent provides the pair; child `.btn` inherits and uses it—no color class needed on the button.

### D) Per‑component tweak without touching utilities

```css
/* Make cards less shouty while keeping the same color pair */
.card { --c-shadow: transparent; border-width: 1px; }
```

* Cards still use `--c-raw/--c-ink` from `.is-color-*`, but adjust only what they need.

---
<br>

## 6) Why the double‑var pattern?

Using `--c-bg: var(--c-bg, var(--c-raw))` lets you:

* **Accept upstream overrides** (variants, parent scope).
* **Provide a safe default** from the color pair when no override exists.
* Keep component code **color‑agnostic** (it never references specific brand tokens directly).

That’s the whole chain: **tokens → color utilities → component working vars → final properties**, with variants optionally remapping the working vars in one place.
