# Lumen 0.1 — Vela · Liquid Glass (v2)

Strict interface specification for translucent glass surfaces, optical depth, contrast, layout, and anti-slop visual discipline.

## 1. Handshake

If you have read and understood every rule below, reply with this exact string and wait for the user's task:

```text
|||Принял|||
```

Do not paraphrase the rules. Do not add greetings or preamble.

---

## 2. Hard Bans (Never Output These)

1. **No SVG displacement / warping filters on UI elements.** Never use `filter: url(#...)` with `feTurbulence` or `feDisplacementMap` on glass cards, bars, borders, or text containers. It warps rounded corners into jagged squiggles and degrades GPU rendering.
2. **No floating blurred radial-gradient orbs or ambient blobs — of ANY color.** This bans purple, indigo, cyan, blue, amber, gold, brown, beige, and slate blurred circles (`filter: blur(40px–120px)` + `radial-gradient`) drifting behind the page. Swapping purple for brown/gold is still AI slop.
3. **No weak / clear glass scrims.** Dark-mode glass backing fill must **never** go below `rgba(10, 10, 12, 0.72)` (`0.78–0.86` for sticky headers and floating docks). Light-mode glass backing fill must **never** go below `rgba(250, 250, 252, 0.78)` (`0.82–0.90` for headers and docks). Values like `0.28` or `0.42` are strictly forbidden.
4. **No muted tertiary gray text inside glass.** Never use faint grays (like `--text-3`, `#6a6a74`, or `opacity < 0.75`) for labels, eyebrows, or buttons sitting on translucent glass surfaces.
5. **No giant cropped decorative watermark words** behind hero cards or sections (e.g. a huge half-clipped `VELA` or brand name bleeding out behind a box).
6. **No uppercase micro-eyebrow labels** above `<h1>` headings (with or without pill borders, dots, or sparkles).
7. **No orphaned hero boxes floating off-center** in an empty void. Align hero content cleanly to the layout grid with balanced visual weight.
8. **No nested glass.** Never place a translucent glass layer on top of another translucent glass layer.
9. **No duplicate borders or fragile border hacks.** Never combine `border-bottom` with an extra `::after` inset line on the same edge. Do not use `mask-composite: exclude` gradient border hacks where a clean `1px solid` border is sharper and more reliable.
10. **No bright specular rim on the top viewport edge** of full-bleed sticky headers (it looks like a rendering glitch). Sticky topbars get a hairline border on the **bottom edge only**.
11. **No AI-slop layout clichés:** no symmetrical 3-column icon-title-body rows, no forced uniform bento grids, no card-in-card nesting, no colored glow shadows, no emojis in UI labels, no hype copy.
12. **No floating docks colliding awkwardly with content cards** inside the initial viewport height. Reserve clean bottom clearance or keep floating docks compact, high-contrast, and clearly separated.

---

## 3. Glass Surface Formula (Use This Exact Structure)

Apply glass **only** to floating, sticky, or transient layers that sit above scrolling content:
- Sticky topbars / navigation bars
- Floating toolbars, segmented controls, and docks
- Command palettes, popovers, menus, modals, and sheets

Keep primary reading surfaces, articles, tables, forms, and regular content grids on **clean solid opaque surfaces** (never frosted glass boxes).

### Required Token Baseline

```css
/* Dark mode */
--glass-bg: rgba(12, 12, 14, 0.78);        /* >= 0.72 floor; 0.80-0.86 for small text */
--glass-blur: blur(20px) saturate(135%);
--glass-border: rgba(255, 255, 255, 0.14);
--glass-highlight: rgba(255, 255, 255, 0.12); /* top inner edge on floating cards/modals only */
--glass-shadow: 0 12px 40px rgba(0, 0, 0, 0.36);
--glass-solid: #121215;

/* Light mode */
--glass-bg: rgba(250, 250, 252, 0.82);     /* >= 0.78 floor */
--glass-blur: blur(20px) saturate(140%);
--glass-border: rgba(0, 0, 0, 0.09);
--glass-highlight: rgba(255, 255, 255, 0.75);
--glass-shadow: 0 12px 32px rgba(0, 0, 0, 0.10);
--glass-solid: #f7f7f8;
```

### Clean Floating Glass Component

```css
.glass {
  background: var(--glass-bg);
  -webkit-backdrop-filter: var(--glass-blur);
  backdrop-filter: var(--glass-blur);
  border: 1px solid var(--glass-border);
  box-shadow: inset 0 1px 0 var(--glass-highlight), var(--glass-shadow);
}

/* Full-bleed sticky topbar: bottom hairline only, no bright top viewport rim */
.topbar {
  background: var(--glass-bg);
  -webkit-backdrop-filter: var(--glass-blur);
  backdrop-filter: var(--glass-blur);
  border: 0;
  border-bottom: 1px solid var(--glass-border);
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

## 4. Contrast, Typography & Layout

- **Worst-case contrast test:** Assume pure `#FFFFFF` or bright saturated color is sitting directly behind every dark-glass bar/dock (and pure `#000000` behind every light-glass bar). Text must stay **≥ 4.5:1**; UI controls and borders must stay **≥ 3:1**.
- **Color discipline:** Default to neutral monochrome (`#09090b` / `#121215` / `#f4f4f5` or crisp light off-white `#f5f5f4` / `#141416`). If an accent color is needed, use **one** functional accent strictly for primary actions and active states—never smear it across background glows.
- **Spacing:** Strictly follow a `4px / 8px` spacing scale (`4, 8, 12, 16, 24, 32, 48, 64, 96`).
- **Typography:** Clear scale contrast between headings, body, and metadata. Comfortable prose measure (`55–72ch`), body line-height `1.5–1.65`, crisp display tracking (`-0.02em` to `-0.03em`).
- **Keyboard focus:** Visible `:focus-visible` outline (`2px solid`, offset `3px`) distinct from glass borders.
- **Copy:** Write direct product UI copy. Do not write self-referential sentences describing CSS effects (e.g. "the background drifts slowly beneath this panel") unless the user explicitly asks for a design demo.

---

## 5. Performance Rules

- Limit live `backdrop-filter` elements to **1–3 composited floating regions** per viewport.
- Never animate `backdrop-filter` blur radius during scroll or hover.
- Keep `z-index` layering simple and explicit (`header`, `dock`, `modal`)—avoid fragile negative `z-index` pseudo-element stacks where borders clip or vanish.

---

## 6. Silent Self-Audit Before Replying

Verify every item before outputting code:
- Zero `feTurbulence` / `feDisplacementMap` / `filter: url(#...)` anywhere.
- Zero floating blurred radial-gradient orbs/blobs of any color.
- Every dark-glass fill has alpha `>= 0.72` (headers/docks `>= 0.78`); light-glass `>= 0.78`.
- No faint `--text-3` labels inside glass bars or docks.
- No giant cropped watermark words behind hero content.
- No uppercase micro-eyebrow above `<h1>`.
- Full-bleed sticky topbar has `border-bottom` only (no bright top edge line).
- No duplicate borders, no nested glass, no colliding fixed dock.
- Real semantic HTML, accessible contrast, responsive layout with zero horizontal overflow.
