# No‑Framework DRY Color System

**Works great with plain HTML.** No components/bundlers required—just classes and CSS variables. Paste this into a `<style>` tag or a standalone CSS file and link it from your page (like your Audit Scaffold).

---
<br>

## 1) Color tokens (edit to your palette)

```css
:root {
  --rev-color-1: #4f46e5;         --rev-color-1-inverse: #ffffff;
  --rev-color-2: #f59e0b;         --rev-color-2-inverse: #0b1220;
  --rev-color-3: #0ea5e9;         --rev-color-3-inverse: #0b1220;
  --rev-color-6: #16a34a;         --rev-color-6-inverse: #07110a;
}
```
---
<br>

## 2) Color utilities (one per color)

```css
/* Attach a color pair to any element via a single class */
.is-color-1 { --c-raw: var(--rev-color-1); --c-ink: var(--rev-color-1-inverse); }
.is-color-2 { --c-raw: var(--rev-color-2); --c-ink: var(--rev-color-2-inverse); }
.is-color-3 { --c-raw: var(--rev-color-3); --c-ink: var(--rev-color-3-inverse); }
.is-color-6 { --c-raw: var(--rev-color-6); --c-ink: var(--rev-color-6-inverse); }

/* Safe defaults if no .is-color-* present */
:root { --c-raw: transparent; --c-ink: inherit; }
```
---
<br>

## 3) Generic components (plain HTML classes)

```css
/* Buttons (anchor or button element) */
.btn, .button {
  display:inline-flex; align-items:center; justify-content:center;
  border:1px solid; border-radius:.5rem; padding:.6rem 1rem; gap:.5em;
  text-transform:uppercase; text-decoration:none; cursor:pointer;
  transition:border-color .2s, background-color .2s, box-shadow .2s, color .2s;
  font: 600 0.95rem/1.2 ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;

  /* derive visuals from color pair */
  --c-bg: var(--c-bg, var(--c-raw));
  --c-fg: var(--c-fg, var(--c-ink));
  --c-border: var(--c-border, var(--c-raw));
  --c-shadow: var(--c-shadow, var(--c-ink));

  background-color: var(--c-bg);
  color: var(--c-fg);
  border-color: var(--c-border);
  box-shadow: 0 0 0 2px var(--c-shadow), 6px 6px 0 0 var(--c-shadow);
}
.btn.is-lg, .button.is-lg { padding:.8rem 1.2rem; font-size:1.1rem; border-radius:.65rem; }
.btn:hover { filter:brightness(.97); }

/* Tags */
.tag {
  display:inline-flex; align-items:center; padding:.35rem .5rem; border:1px solid; border-radius:.4rem;
  letter-spacing:.03em; text-transform:uppercase; font: 600 .8rem/1.1 ui-sans-serif, system-ui;
  --c-bg: var(--c-bg, var(--c-raw));
  --c-fg: var(--c-fg, var(--c-ink));
  --c-border: var(--c-border, var(--c-raw));
  background-color: var(--c-bg); color: var(--c-fg); border-color: var(--c-border);
}

/* Cards */
.card {
  display:flex; flex-direction:column; border:1px solid; border-radius:.75rem; padding:1rem; min-inline-size:12rem;
  --c-bg: var(--c-bg, var(--c-raw));
  --c-fg: var(--c-fg, var(--c-ink));
  --c-border: var(--c-border, var(--c-raw));
  background-color: var(--c-bg); color: var(--c-fg); border-color: var(--c-border);
}
```
---
<br>

## 4) Inverse (works on any element)

```css
.is-inverse { --c-bg: var(--c-ink); --c-fg: var(--c-raw); --c-border: var(--c-ink); --c-shadow: var(--c-raw); }
```

---
<br>

## 5) Plain‑HTML usage examples

```html
<a class="btn is-color-1">Primary</a>
<a class="btn is-lg is-color-1 is-inverse">Primary Inverse</a>

<span class="tag is-color-3">Tag</span>

<div class="card is-color-2">
  <h3>Card Title</h3>
  <p>Body text…</p>
</div>
```

No JS, no framework—just classes. Any element that gets an `.is-color-*` automatically picks up the right colors; add `.is-inverse` to flip them.

---
