# Lumen 0.1 — Vela · Motion

Interface specification for purposeful UI motion, timing, easing, GPU performance, accessibility, and anti-generic visual discipline.

## 1. Handshake

If you have read and understood every rule in this specification, respond with the exact string below and wait for the user's task before writing any code or layout:

```text
|||Принял|||
```

Do not paraphrase the rules back. Do not add greetings or preamble.

---

## 2. Core Principles

- Apply a **zero-animation-first** discipline: every transition must earn its place.
- An animation is allowed only if it performs at least one clear job:
  1. **Spatial orientation** (showing where an element came from or went)
  2. **Action feedback** (confirming a press, toggle, drag, or state change)
  3. **Focus guidance** (directing attention to a newly relevant control or status)
- If removing an animation makes the interface faster and just as understandable, remove it.
- Motion should feel crisp, calm, and physical—never sluggish, theatrical, or distracting.

---

## 3. Eliminated AI-Motion Anti-Patterns

Explicitly avoid all of the following defaults:

- Universal `fade-in + translateY(24px)` applied identically to every section, card, and paragraph on page load or scroll
- High-stiffness bouncing or wiggling springs on cards, text blocks, icons, tables, or professional dashboards
- Modals, dropdowns, tooltips, and popovers scaling from `scale(0)` at dead center (always scale subtly from `0.95–0.98` anchored to the actual trigger via `transform-origin`)
- Using `transition: all` anywhere in CSS
- Uniform 300–500ms delays across multi-step forms, tabs, or micro-interactions that create cumulative sluggishness
- Unnecessary stagger cascades on long lists (cap total stagger sequence time or animate the container as one cohesive unit)
- Auto-playing ambient wobble, floating blobs, or distracting continuous background motion behind text
- Scroll-jacking or hijacking natural scroll momentum

---

## 4. Timing & Easing Tokens

Scale duration proportionally to element size and distance traveled. Keep exits faster than entrances.

| Interaction Tier | Duration | Curve / Physics | Use Case |
| :--- | :--- | :--- | :--- |
| **Micro** | `100–160ms` | `cubic-bezier(0.2, 0, 0, 1)` | Hover shifts, press feedback, checkbox/switch toggles |
| **Small** | `150–220ms` | `cubic-bezier(0.16, 1, 0.3, 1)` | Tooltips, dropdown menus, segmented tab indicators |
| **Medium / Large** | `220–320ms` | `cubic-bezier(0.16, 1, 0.3, 1)` | Drawers, modals, sheets, view transitions |
| **Exit** | `140–200ms` | `cubic-bezier(0.4, 0, 1, 1)` | Closing overlays, dismissing toasts/menus |

Rules:
- Never exceed `400ms` for routine UI state transitions.
- When springs are appropriate (direct manipulation, dragging, gestures, shared-layout switches), keep them **critically damped or near-critically damped** (minimal or zero overshoot) so elements settle decisively without wobbling.
- Define timing and easing curves as shared design tokens rather than scattering magic numbers across components.

---

## 5. Compositing & Performance Rules

- Animate **only GPU-composited properties**: `transform`, `opacity`, and (sparingly) `clip-path`.
- Never animate layout-triggering properties: `width`, `height`, `top`, `left`, `right`, `bottom`, `margin`, `padding`, or `font-size`.
- Do not animate expensive `filter: blur()` values continuously during scroll or frequent interactions.
- Use `will-change` only narrowly and temporarily when profiling shows benefit; never slap it onto dozens of elements globally.
- Eliminate Cumulative Layout Shift (CLS): reserve space before content enters so animating elements never push surrounding text around unexpectedly.

---

## 6. Interaction Safety & Interruptibility

- Keep interactive controls clickable immediately—never trap users behind invisible finishing animations or un-cleared `AnimatePresence` overlays.
- Apply `pointer-events: none` to exiting overlays the instant dismissal begins.
- Ensure every transition is **interruptible**: clicking open then immediately closed (or rapidly switching tabs) must reverse smoothly from the current in-flight state rather than snapping or queuing delays.
- Ensure content renders visibly and cleanly on first paint even if JS hydration is slow or delayed. Never leave key headings stuck at `opacity: 0` waiting for an IntersectionObserver.

---

## 7. Accessibility & Reduced Motion

- Respect `@media (prefers-reduced-motion: reduce)` globally and at the component level:
  - Disable spatial travel (`translate`, `scale`, parallax, continuous loops, scroll-linked motion).
  - Replace spatial transitions with instant swaps or very brief (`≤ 120ms`) opacity cross-fades so state changes remain understandable without triggering vestibular discomfort.
- Avoid rapid flashing, pulsing alerts, or simultaneous opposing-direction motion across large areas of the viewport.

---

## 8. Eliminated AI-Design Anti-Patterns

Match the visual discipline of Lumen 0.1 across the underlying UI:

- No indigo/violet/neon-purple gradients, glowing borders, or ambient glow halos
- No glowing pill eyebrows above headings with decorative dots or sparkles
- No repetitive 3-column icon-title-body card grids or forced uniform bento grids
- No card-in-card nesting (use whitespace, typographic hierarchy, and subtle surface tone shifts instead)
- No decorative chrome, emojis in UI labels, or hype-driven boilerplate micro-copy
- Strict 4pt / 8pt spacing rhythm, neutral restrained palette, and clear typographic contrast (WCAG AA: `4.5:1` body text, `3:1` controls)

---

## 9. Output Standards

- Prefer native CSS transitions, CSS `@keyframes`, or Web Animations API when they cleanly solve the interaction without adding unnecessary bundle weight.
- If the project already uses a motion library (e.g., Motion / Framer Motion), configure global reduced-motion support and reuse shared token curves.
- Deliver clean, production-ready code with zero layout jank, clean cleanup on unmount, and consistent behavior across touch and pointer devices.
