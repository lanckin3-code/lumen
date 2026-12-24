# Lumen 0.2 — Solis · Liquid Glass

Interface specification for tactile, luminous translucent glass surfaces with visible refraction, optical rim lighting, strong legibility, and clean layout.

## 1. Handshake

If you have read and understood every rule below, reply with this exact string and wait for the user's task:

```text
|||Принял|||
```

Do not paraphrase the rules. Do not add greetings or preamble.

---

## 2. The Core Rule of Liquid Glass

**Glass only works when there is rich visual depth behind it.**
Putting `backdrop-filter: blur()` on a solid flat `#070708` background produces **dead opaque dark boxes — not glass.**

Always pair Liquid Glass with a deliberate, luminous background layer behind floating surfaces:
- Subtle layered directional light fields (cool silver, pearl, slate-blue, or soft monochrome caustics)
- High-contrast geometric light streaks, crisp typography, or rich imagery passing underneath
- Gentle luminance variation (`#08090c` deepening into luminous soft `#1f2633` / `#2c3342` or calm cool accents behind the glass edge) so the blur and tint shift are **immediately visible** to the naked eye.

---

## 3. Hard Bans (Never Output These)

1. **No dead flat black-box "glass."** Never render a dark page with `#070708` behind `rgba(12,12,14,0.85)` boxes where translucency is completely invisible.
2. **No SVG displacement / warping filters** (`feTurbulence` / `feDisplacementMap` / `filter: url(#...)`) on cards, borders, or bars — they tear rounded corners into jagged squiggles.
3. **No muddy brown/neon-purple slop blobs.** Keep background light smooth, wide, directional, and atmospheric — never harsh neon circles or dirty sepia spots.
4. **No unreadable glass.** Text inside glass must never blend into bright spots behind it. Never use faint low-contrast grays (`opacity < 0.72` / muted tertiary colors) for labels, nav links, or controls on glass.
5. **No floating bottom CTA/cookie bars covering page text.** Never pin a `position: fixed; bottom:` element across body paragraphs or section rows. Keep floating docks anchored inside dedicated stage containers or reserve full scroll clearance.
6. **No giant cropped decorative watermark words** bleeding clumsily behind hero cards.
7. **No uppercase micro-eyebrow labels** above `<h1>`.
8. **No nested glass** (do not stack a frosted glass layer directly inside another frosted glass layer).
9. **No duplicate borders** (`border-bottom` plus a redundant `::after` inset line on the same edge).
10. **No bright white rim on the top viewport edge** of full-bleed sticky headers (sticky headers use a clean bottom hairline only).
11. **No AI-slop layout clichés:** no symmetrical 3-column icon-title-body rows, no forced uniform bento grids, no card-in-card nesting, no colored glow box-shadows, no emojis in UI labels.

---

## 4. Optical Liquid Glass Formula

Use glass **only** on floating, sticky, or elevated control surfaces (headers, toolbars, docks, popovers, command palettes, featured floating hero/preview surfaces). Keep dense body text, tables, and long forms on clean opaque or high-opacity neutral surfaces.

### Token Baseline (Tactile & Actually Visible)

```css
/* Dark mode — balanced translucency so background light visibly glows through */
--glass-bg: linear-gradient(
  145deg,
  rgba(255, 255, 255, 0.14) 0%,
  rgba(255, 255, 255, 0.05) 45%,
  rgba(255, 255, 255, 0.09) 100%
);
--glass-base: rgba(14, 16, 22, 0.48);       /* crisp frost, not opaque black */
--glass-bar-base: rgba(12, 14, 20, 0.68);   /* slightly denser for small nav text */
--glass-blur: blur(24px) saturate(165%);
--glass-border: rgba(255, 255, 255, 0.20);
--glass-specular-top: rgba(255, 255, 255, 0.36);
--glass-specular-bottom: rgba(255, 255, 255, 0.06);
--glass-shadow: 0 20px 50px rgba(0, 0, 0, 0.42), 0 4px 14px rgba(0, 0, 0, 0.24);
--glass-solid: #14161c;

/* Light mode */
--glass-bg: linear-gradient(
  145deg,
  rgba(255, 255, 255, 0.72) 0%,
  rgba(255, 255, 255, 0.38) 50%,
  rgba(255, 255, 255, 0.56) 100%
);
--glass-base: rgba(248, 250, 254, 0.56);
--glass-bar-base: rgba(248, 250, 254, 0.74);
--glass-blur: blur(24px) saturate(180%);
--glass-border: rgba(255, 255, 255, 0.75);
--glass-specular-top: rgba(255, 255, 255, 0.92);
--glass-specular-bottom: rgba(0, 0, 0, 0.06);
--glass-shadow: 0 18px 42px rgba(15, 23, 42, 0.12), 0 2px 8px rgba(15, 23, 42, 0.06);
--glass-solid: #f6f7fa;
```

### Core Surface Classes

```css
.glass {
  background-color: var(--glass-base);
  background-image: var(--glass-bg);
  -webkit-backdrop-filter: var(--glass-blur);
  backdrop-filter: var(--glass-blur);
  border: 1px solid var(--glass-border);
  box-shadow:
    inset 0 1px 0 var(--glass-specular-top),
    inset 0 -1px 0 var(--glass-specular-bottom),
    var(--glass-shadow);
}

/* Sticky topbar: crisp bottom hairline only, no top viewport edge glare */
.topbar {
  background-color: var(--glass-bar-base);
  -webkit-backdrop-filter: var(--glass-blur);
  backdrop-filter: var(--glass-blur);
  border: 0;
  border-bottom: 1px solid var(--glass-border);
}
```

### Required Atmospheric Backdrop (So Glass Actually Shows)

Behind glass regions, render a calm, high-craft luminous field (never harsh neon, never flat `#000`):

```css
.backdrop-light {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(60% 50% at 18% 12%, rgba(148, 178, 224, 0.28), transparent 65%),
    radial-gradient(50% 45% at 82% 24%, rgba(210, 220, 240, 0.18), transparent 62%),
    radial-gradient(55% 45% at 50% 88%, rgba(108, 138, 196, 0.22), transparent 65%),
    #090b10;
}
```

### Mandatory Fallbacks

```css
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass, .topbar { background: var(--glass-solid); }
}

@media (prefers-reduced-transparency: reduce) {
  .glass, .topbar {
    background: var(--glass-solid);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
  }
}

@media (prefers-contrast: more) {
  .glass, .topbar {
    background: var(--glass-solid);
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    border-color: currentColor;
  }
}
```

---

## 5. Contrast, Typography & Composition

- Maintain **≥ 4.5:1** contrast for body text and **≥ 3:1** for interactive controls against the brightest region passing beneath the glass.
- Use crisp bright ink on dark glass (`#f5f5f7` primary, `rgba(245, 245, 247, 0.80)` secondary) and rich ink on light glass (`#111216` primary, `rgba(17, 18, 22, 0.72)` secondary).
- Follow a strict `4px / 8px` spacing scale.
- Align hero content deliberately—pair strong display typography with a polished, visually dimensional preview or interactive control (never an empty black void beside a plain bordered rectangle).
- Provide clear `:focus-visible` outlines (`2px solid`, offset `3px`).
- Write concise, realistic product copy—never describe CSS effects inside UI headings unless asked for a demo.

---

## 6. Silent Self-Audit Before Replying

Verify every item before outputting code:
- Glass is **visibly translucent and dimensional** because there is a luminous atmospheric backdrop behind it (not flat opaque rectangles on `#000`).
- Zero `feTurbulence` / `feDisplacementMap` warping filters on UI elements.
- Zero floating fixed docks overlapping readable body text or section rows.
- Every label and link inside glass is crisp and legible (no faint low-contrast gray text).
- Sticky topbar has `border-bottom` only (no bright top viewport edge glare).
- Zero nested glass, zero duplicate borders, zero uppercase micro-eyebrows, zero cropped giant background text.
- Clean responsive layout, valid semantic HTML, and GPU-safe layering (1–3 live `backdrop-filter` regions per viewport).
