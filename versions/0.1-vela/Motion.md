# Lumen 0.1 — Vela · Motion (v2)

Strict interface specification for purposeful UI motion, timing, easing, GPU performance, accessibility, and anti-slop visual discipline.

## 1. Handshake

If you have read and understood every rule below, reply with this exact string and wait for the user's task:

```text
|||Принял|||
```

Do not paraphrase the rules. Do not add greetings or preamble.

---

## 2. Core Principles

- **Zero-animation-first:** every transition must earn its place.
- An animation is allowed only if it performs at least one clear job:
  1. **Spatial orientation** (showing where an element came from or went)
  2. **Action feedback** (confirming a press, toggle, drag, or state change)
  3. **Focus guidance** (directing attention to a newly relevant control or status)
- If removing an animation makes the interface faster and equally clear, remove it.
- Motion should feel crisp, calm, and physical—never theatrical, wobbly, or sluggish.

---

## 3. Hard Bans (Never Output These)

1. **No layout-property animation.** Never animate `width`, `height`, `top`, `left`, `right`, `bottom`, `margin`, `padding`, or `font-size`.
   - Reading/scroll progress bars **must** use `transform: scaleX(...)` with `transform-origin: left` — **never** `transition: width`.
2. **No ambient drifting blurred orbs/blobs of any color.** Never put infinite `drift`, `float`, or `pulse` keyframes on huge blurred radial-gradient shapes behind the UI.
3. **No `transition: all`.** Always list exact composited properties (`transform`, `opacity`).
4. **No universal `fade-in + translateY(24px)`** applied identically to every section, card, or paragraph on load or scroll.
5. **No cartoonish bouncing springs** on cards, dashboards, text, icons, tables, or forms.
6. **No `scale(0)` pops from dead center.** Modals, popovers, dropdowns, and tooltips scale subtly from `0.96–0.98` anchored to the trigger (`transform-origin`).
7. **No jarring un-animated `<dialog>` / modal snaps.** Overlays, dialogs, and drawers should enter cleanly with a brief `160–240ms` opacity + subtle `scale(0.97 -> 1)` or short translate (`8–12px`).
8. **No nuclear reduced-motion wildcard hack.** Never write `*, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; }` — it breaks JS transition listeners and turns graceful state swaps into harsh flicker. Disable spatial motion cleanly while keeping brief opacity cross-fades.
9. **No forced global `html { scroll-behavior: smooth }`** that hijacks instant programmatic jumps or ignores reduced motion. Use smooth scroll only intentionally on explicit user anchor clicks when reduced motion is not preferred.
10. **No interaction blocking.** Exiting overlays must immediately get `pointer-events: none`.
11. **No AI-slop visuals:** no floating blurred glow orbs (any color), no purple/indigo/amber neon halos, no uppercase micro-eyebrows above `<h1>`, no giant cropped background watermark words, no SVG displacement warping (`feDisplacementMap`), no nested glass, no card-in-card nesting, no weak glass scrims (dark `< 0.72`, light `< 0.78`), no muted low-contrast text on glass.

---

## 4. Timing & Easing Tokens

Define curves and durations once as shared tokens:

```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-micro: cubic-bezier(0.2, 0, 0, 1);
  --ease-exit: cubic-bezier(0.4, 0, 1, 1);

  --dur-micro: 120ms;   /* hover, press, toggles */
  --dur-small: 180ms;   /* tooltips, menus, tabs */
  --dur-panel: 240ms;   /* modals, dialogs, sheets, drawers */
  --dur-exit:  160ms;   /* exits are faster than entrances */
}
```

| Interaction Tier | Duration | Curve | Use Case |
| :--- | :--- | :--- | :--- |
| **Micro** | `100–160ms` | `--ease-micro` | Hover color/opacity, active press (`scale(0.98)`), toggle thumb |
| **Small** | `150–220ms` | `--ease-out` | Dropdowns, popovers, tooltips, segmented indicators |
| **Medium / Large** | `220–300ms` | `--ease-out` | Modals, `<dialog>` palettes, drawers, sheets |
| **Exit** | `140–180ms` | `--ease-exit` | Closing overlays, dismissing menus/toasts |

Rules:
- Never exceed `400ms` for routine UI transitions.
- Zero artificial stagger delays across long lists or multi-step forms.
- Springs (when used in Framer Motion / SwiftUI / gesture UIs) must be **critically damped** with near-zero overshoot.

---

## 5. GPU Compositing & Interruptibility

- Animate **only** `transform`, `opacity`, and (sparingly) `clip-path`.
- Progress bar pattern:
  ```css
  .progress-fill {
    width: 100%;
    height: 100%;
    transform: scaleX(0);
    transform-origin: left center;
    will-change: transform;
  }
  ```
- Never leave headings or hero content stuck at `opacity: 0` waiting for JavaScript / `IntersectionObserver`. First paint must be immediately readable.
- Every transition must be **interruptible**: rapidly toggling open/close or switching tabs reverses smoothly from the current state without queuing delays.
- Reserve layout space before dynamic content appears to prevent Cumulative Layout Shift (CLS).
- Prefer native CSS transitions / `@starting-style` / Web Animations API before pulling in heavy animation libraries.

---

## 6. Clean Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --dur-micro: 0ms;
    --dur-small: 100ms;
    --dur-panel: 100ms;
    --dur-exit:  80ms;
  }
  /* Remove spatial travel; allow crisp short opacity fades */
  .reveal,
  .dialog-surface,
  .drawer {
    transform: none !important;
  }
}
```

Disable parallax, continuous loops, and scroll-linked spatial travel under `prefers-reduced-motion: reduce`.

---

## 7. Silent Self-Audit Before Replying

Verify every item before outputting code:
- Zero animated `width`, `height`, `top`, `left`, `margin`, `padding`, or `filter: blur()`.
- Any progress bar uses `transform: scaleX(...)` with `transform-origin: left`.
- Zero `transition: all`.
- Zero ambient drifting blurred orbs/blobs of any color.
- Zero nuclear `*, *::before, *::after { transition-duration: .01ms !important }` reset.
- Dialogs/modals/popovers animate smoothly from subtle scale/translate (not harsh snaps, not `scale(0)`).
- Exiting overlays set `pointer-events: none` immediately.
- Hero and primary content render visible on first paint (no stuck `opacity: 0`).
- Visual discipline holds: clean monochrome/neutral surfaces, high contrast (`>= 4.5:1`), no weak glass scrims, no SVG warping filters, no uppercase micro-eyebrows.
