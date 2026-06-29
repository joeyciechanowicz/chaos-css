# 🎲 chaos.css

A tiny, **JavaScript-free** CSS library where **every page load is a completely
different page** — built entirely on the new native CSS
[`random()`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random)
and `random-item()` functions.

Each reload re-evaluates every `random()` in the stylesheet, so colors, type, layout, borders, shadows and animations are all reborn from scratch. Hit refresh and meet a stranger.

## Try it

Open `example.html` in a browser that supports `random()`:

- **Safari** — the most complete support (it has `random()`, `random-item()`
  **and** the `element-shared` key), or
- **Recent Chromium** with `chrome://flags` → **Experimental Web Platform
  Features** enabled (or launched with
  `--enable-blink-features=CSSRandomFunction`). Chromium currently ships
  `random()` but **not** `random-item()` or `element-shared` yet — see
  [Browser support, honestly](#browser-support-honestly).

Browsers without support harmlessly ignore the library and show a banner instead
of a static, broken-looking page.

## Use it on your own page

```html
<link rel="stylesheet" href="chaos.css">

<!-- optional: a banner for unsupported browsers (auto-hidden where supported) -->
<div id="chaos-unsupported">Your browser doesn't support CSS random() yet.</div>

<!-- optional: a no-JS "reload for a new universe" button -->
<a class="chaos-reshuffle" href="">🎲 reshuffle reality</a>
```

That's it. The `*` selector randomizes as many properties as possible on every
element; element-specific rules add chaos that only makes sense on certain tags.

## What it randomizes

**Everything (`*`):** color, background, border width/style/color/radius, margin,
padding, rotation, scale, box-shadow, text-shadow, filter hue, opacity,
font-size/weight/style/family, text-transform, letter-spacing, line-height, and a
per-element animated hue drift.

**Element-specific showcases:**

| Element            | Property only it really shows off            |
| ------------------ | -------------------------------------------- |
| buttons            | `cursor` (via `random-item()`), wild `:hover`|
| links              | `text-decoration-color` / `-style` / `-thickness`, `text-underline-offset` |
| checkboxes / radios / range / progress | `accent-color`          |
| text inputs        | `caret-color`, `::placeholder` color         |
| lists              | `list-style-type` (even emoji markers!), `::marker` |
| blockquotes        | random `quotes` characters                   |
| any selected text  | `::selection` colors                         |
| `.chaos-row`       | randomized flex direction / wrap / justify / align / gap |

## The clever bit: a coordinated random theme

A *registered* custom property computes its `random()` **once per load** and
then behaves like a constant:

```css
@property --chaos-hue {
  syntax: "<number>";
  inherits: true;
  initial-value: random(0, 360);   /* one shared base hue, picked per reload */
}
```

Every color orbits this single inherited hue (plus its complement/analogue),
while each element still jitters independently on top. So each reload looks like
a different *coordinated theme* rather than pure confetti — a live demo of
`random()`'s value-sharing behavior.

## Browser support, honestly

This was built and verified against Chromium with the flag on, and the feature
set isn't uniform yet:

| Feature | Safari | Chromium (flagged) |
| ------- | :----: | :----------------: |
| `random()` (numbers, lengths, angles, %, …) | ✅ | ✅ |
| `random()` nested in `hsl()` / `calc()` / `var()` | ✅ | ✅ |
| `random-item(--key, a, b, c)` (keyword picks) | ✅ | ❌ not yet |
| `element-shared` caching key | ✅ | ❌ not yet |

The library is written as **progressive enhancement** so it looks fully chaotic
everywhere it runs:

- The shared per-load theme hue uses a **registered, inheriting custom property
  set on `:root`** (computed once, inherited everywhere) rather than the
  `element-shared` key — so it works without it.
- Every `random-item()` is preceded by a plain fallback (e.g. `border-style:
  solid`) that survives if `random-item()` is dropped. Chromium gets the full
  numeric chaos; Safari additionally gets random border styles, cursors, fonts,
  list markers, quote glyphs, and randomized flex layout.

> ⚠️ Two things that *look* like they should work but don't: `random()` is **not**
> allowed inside an `@property` `initial-value` (initial values must be identical
> for every element), and `element-shared` isn't in Chromium yet. Both are why
> the theme hue is done the way it is.

## Caveat

`random()` is experimental and **not Baseline**. Don't ship it to production
where readable, predictable layout matters — by design this library will
sometimes render text you can't read. That's the joke.

## Files

- `chaos.css` — the library (heavily commented).
- `example.html` — a fake landing page **and** a kitchen-sink element gallery.
