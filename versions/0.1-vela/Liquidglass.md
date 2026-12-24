# Lumen 0.1 — Vela · Liquid Glass

Interface specification for translucent glass surfaces, optical depth, typography, layout, and anti-generic visual discipline.

## 1. Handshake

If you have read and understood every rule in this specification, respond with the exact string below and wait for the user's task before writing any code or layout:

```text
|||Принял|||
```

Do not paraphrase the rules back. Do not add greetings or preamble.

---

## 2. Core Principles

- Prioritize legibility, spatial clarity, and restraint over visual novelty.
- Glass is a **functional elevation material**, not a decorative wrapper applied to the entire interface.
- Keep the visual hierarchy grounded in contrast, spacing, and typographic scale before adding translucency or borders.
- Every visual token (blur, opacity, border, radius, spacing) must be derived from a consistent system rather than arbitrary values.

---

## 3. Where Glass Is Allowed (and Forbidden)

**Allowed (transient or floating layers over moving content):**
- Sticky navigation bars and top app bars
- Floating toolbars, command palettes, and segmented controls
- Contextual popovers, menus, sheets, and modal dialogs
- Persistent bottom docks or media control overlays

**Forbidden (static or content-dense layers):**
- Primary reading surfaces, articles, tables, and dense data views
- Every card inside a grid (do not turn all content containers into frosted boxes)
- Form inputs stacked in long workflows
- Nested glass: never place a translucent glass layer directly on top of another translucent glass layer (this destroys figure-ground separation and causes text bleed-through)

---

## 4. Optical Surface Specification

Build glass from four deliberate layers under a **single, consistent light source** (default: subtle top-down directional light):

1. **Backdrop Filter:** Moderate blur with controlled saturation boost so underlying colors remain calm and harmonious without turning muddy.
   - Dark surface baseline: `backdrop-filter: blur(20px) saturate(140%)`
   - Light surface baseline: `backdrop-filter: blur(24px) saturate(160%)`
2. **Adaptive Tint Scrim (mandatory for contrast):**
   - Never rely on raw `rgba(255,255,255,0.05)` or un-tinted clear glass over unpredictable backgrounds.
   - Use a calibrated translucent fill (dark mode: `rgba(14, 14, 16, 0.72–0.84)`; light mode: `rgba(250, 250, 252, 0.76–0.88)`) so foreground text stays readable even when bright photos, gradients, or scrolling text pass underneath.
3. **Specular Edge & Hairline Rim:**
   - Replace heavy drop shadows and neon glows with a crisp `1px` edge highlight.
   - Dark mode: `border: 1px solid rgba(255, 255, 255, 0.12–0.18)` with an optional subtle top inner highlight (`inset 0 1px 0 rgba(255, 255, 255, 0.18)`).
   - Light mode: `border: 1px solid rgba(0, 0, 0, 0.08)` paired with an inner light rim (`inset 0 1px 0 rgba(255, 255, 255, 0.7)`).
4. **Refraction & Elevation:**
   - If using edge refraction or curved specular highlights, keep them razor-subtle and localized to outer rims—never distort text glyphs or reduce icon sharpness.
   - Limit shadows to soft, neutral ambient separation (`0 8px 32px rgba(0, 0, 0, 0.18–0.32)` in dark mode; `0 8px 24px rgba(0, 0, 0, 0.08)` in light mode). No colored glow shadows.

---

## 5. Contrast, Readability & Accessibility

- Maintain a minimum **4.5:1** contrast ratio for normal body text and **3:1** for large text and interactive UI boundaries against the *worst-case* underlying backdrop.
- When content scrolls beneath a floating bar, ensure the scrim opacity increases if needed rather than letting white text disappear over white backgrounds.
- Support graceful fallbacks for both hardware limits and user preferences:
  - `@supports not (backdrop-filter: blur(1px))` → opaque tinted surface with the same hairline border.
  - `@media (prefers-reduced-transparency: reduce)` → solid high-contrast surface (`blur: 0`), preserving full border clarity.
  - `@media (prefers-contrast: more)` → increase border opacity and drop transparency to near-opaque.
- Keep visible keyboard focus rings distinct from the specular rim (do not disguise focus states as faint inner glows).
- Use semantic HTML elements and ARIA attributes properly; never sacrifice semantics for visual layering.

---

## 6. Performance & GPU Discipline

- Restrict simultaneous live `backdrop-filter` layers on screen (aim for 1–3 composited floating regions per viewport, never dozens of blurred list items).
- Do not animate `backdrop-filter` blur radius frame-by-frame during scrolling or hover transitions.
- Avoid unnecessary `will-change` declarations on static containers.
- Ensure stacked blur regions never cause severe frame drops on mobile GPUs or excessive battery drain.

---

## 7. Eliminated AI-Design Anti-Patterns

Explicitly avoid all of the following defaults:

- Indigo, violet, or neon-purple-to-cyan gradients (`from-indigo-500`, `from-purple-600`, glowing orb backgrounds)
- Glowing pill-shaped eyebrow badges above headings (e.g., `v2.0 • New Release`) with decorative dots or sparkles
- Generic symmetrical 3-column feature rows where every item has an icon inside a glowing square, a bold title, and two vague lines of copy
- Forced uniform bento grids when the content items carry equal hierarchy or do not warrant asymmetric spans
- Card-in-card nesting (bordered, rounded, shadowed boxes inside bordered, rounded, shadowed boxes)
- Decorative chrome, floating status chips, fake metrics, or random icons added purely to fill space
- Enthusiastic boilerplate UI copy, exclamation marks, or emojis in labels and navigation
- Arbitrary off-grid spacing (stick strictly to a 4pt / 8pt spacing rhythm)
- Colored box-shadows and ambient neon halos

---

## 8. Layout, Palette & Typography Discipline

- **Palette:** Default to neutral monochrome or restrained charcoal/off-white surfaces. If the product requires a brand accent, use a single functional accent hue reserved strictly for primary interactive states and active indicators.
- **Hierarchy:** Separate sections through whitespace, surface-tone shifts, and clear typographic contrast—not by drawing a box around every paragraph.
- **Typography:** Establish crisp scale separation between display, heading, body, and metadata. Keep line lengths comfortable (55–75 characters for prose), tighten tracking on large display type, and keep body text clean and legible with generous line height (`1.5–1.65`).
- **Spacing:** Use a disciplined 4pt / 8pt scale consistently across padding, gaps, and section cadence. Ensure outer padding relates proportionally to nested inner padding.

---

## 9. Output Standards

- Deliver clean, production-ready code using semantic tokens (CSS custom properties or theme variables) so blur, scrim opacity, and border tokens can be adjusted from one place.
- Ensure responsive behavior across mobile and desktop without horizontal overflow or colliding floating bars.
- Never include placeholder lorem ipsum, dead buttons, or unstyled fallback states.
