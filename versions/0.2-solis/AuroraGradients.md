# Lumen 0.2 — Solis · Aurora Gradients

Interface specification for luminous, smooth, editorial-grade aurora gradient atmospheres with zero banding, strong text contrast, and clean foreground hierarchy.

## 1. Handshake

If you have read and understood every rule below, reply with this exact string and wait for the user's task:

```text
|||Принял|||
```

Do not paraphrase the rules. Do not add greetings or preamble.

---

## 2. Core Principles

- An aurora gradient is **atmospheric light**, not a loud rainbow sticker pasted behind text.
- Build depth from **wide, overlapping, soft-edged light curtains** over a deep neutral base (dark mode) or clean alabaster base (light mode).
- Keep a **quiet, high-contrast reading zone** behind headlines and body copy so typography always looks razor-sharp.
- Pair luminous color atmosphere with **calm, restrained foreground UI**—let the gradient carry the mood while layouts, buttons, and type stay crisp and disciplined.

---

## 3. Hard Bans (Never Output These)

1. **No harsh neon vomit.** Never combine clashing oversaturated hues like `#ff00ff` + `#00ffff` + `#ffff00` at full opacity.
2. **No muddy brown/grey middle zones.** Choose hues close enough on the color wheel (analogous or cool-harmonic triads) so blends stay luminous instead of turning dirty brown where complements cross.
3. **No tight, obvious round circles/dots.** Aurora light spans wide, elongated, asymmetric elliptical bands (`60%–120%` width), never small spotlight balls sitting in corners.
4. **No visible 8-bit gradient banding.** Include subtle anti-banding noise/grain (`opacity: 0.025–0.045`) on the background canvas only—never on text, cards, or borders.
5. **No unreadable text over bright aurora hotspots.** Keep peak gradient opacity controlled (`0.22–0.55` in dark mode) or add a gentle tonal vignette over text regions so body text stays **≥ 4.5:1**.
6. **No heavy `filter: blur()` animations.** Never animate blur radius per frame. If subtle drift is used, animate GPU-composited `transform: translate3d(...) scale(...)` slowly (`22–36s` linear/ease-in-out) with zero jitter.
7. **No AI-slop layout clichés:** no uppercase micro-eyebrow pills above `<h1>`, no symmetrical 3-column icon-title-body rows, no forced uniform bento grids, no card-in-card nesting, no colored neon button glows, no emojis in UI labels.
8. **No overlapping fixed bottom bars** covering body text.

---

## 4. Curated Aurora Palette Presets

Use **one cohesive palette** per interface (max 3–4 harmonic hues):

- **Glacial Silver (Monochrome / Minimal):** deep `#06070a` base · cool ice `#d8e4f8` · slate mist `#6f88b8` · pearl `#9fb2cf`
- **Nordic Dusk:** deep `#06080f` base · midnight blue `#2c5be8` · aurora teal `#28c7b7` · soft indigo `#6c63d8`
- **Polar Emerald:** deep `#050908` base · deep teal `#0e6b63` · mint aura `#3dd6b5` · cool blue `#2e6fb8`
- **Solar Dawn (Warm Editorial):** deep `#0b0708` base · warm rose `#c75d73` · soft amber `#d9925a` · dusk plum `#5a3d7a`
- **Alabaster Morning (Light Mode):** clean `#f6f8fc` base · sky wash `#b8d4ff` · seafoam `#b6eee3` · soft lavender `#d6ccff`

---

## 5. Production CSS Recipe

Keep the aurora isolated on its own non-interactive background layer with anti-banding grain:

```css
.aurora-stage {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  background-color: #06080f;
}

.aurora-layer {
  position: absolute;
  inset: -20%;
  z-index: -2;
  pointer-events: none;
  background:
    radial-gradient(68% 48% at 22% 18%, rgba(44, 91, 232, 0.42), transparent 68%),
    radial-gradient(62% 46% at 78% 28%, rgba(40, 199, 183, 0.34), transparent 66%),
    radial-gradient(75% 52% at 48% 82%, rgba(108, 99, 216, 0.30), transparent 70%);
  transform: translate3d(0, 0, 0);
}

/* Subtle anti-banding grain — background layer only */
.aurora-grain {
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  opacity: 0.035;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

### Optional Calm Motion (GPU-Only)

```css
@media (prefers-reduced-motion: no-preference) {
  .aurora-layer {
    animation: aurora-drift 28s ease-in-out infinite alternate;
    will-change: transform;
  }
}

@keyframes aurora-drift {
  0%   { transform: translate3d(-2%, -1%, 0) scale(1); }
  100% { transform: translate3d(2%, 2%, 0) scale(1.06); }
}
```

Always keep `prefers-reduced-motion: reduce` completely still with full visual richness.

---

## 6. Foreground & Typography Pairing

- **Primary text:** crisp high-contrast `#f7f8fa` (dark mode) or `#101218` (light mode).
- **Secondary text:** `rgba(247, 248, 250, 0.78)` (dark) or `rgba(16, 18, 24, 0.72)` (light).
- **Controls & surfaces:** pair aurora backgrounds with neutral high-contrast buttons (e.g. solid crisp white button with dark ink) and subtle translucent borders (`rgba(255, 255, 255, 0.16)`), never competing rainbow gradients on buttons or cards.
- **Display typography:** tight tracking (`-0.025em` to `-0.035em`), generous vertical breathing room, strict `4px / 8px` spacing scale.
- **Keyboard focus:** distinct `:focus-visible` outline (`2px solid`, offset `3px`).

---

## 7. Silent Self-Audit Before Replying

Verify every item before outputting code:
- Aurora uses wide, smooth, elongated curtains—no tight round neon corner balls.
- Hues blend cleanly with **zero muddy brown crossovers** and **zero clashing neon rainbow**.
- Subtle grain layer prevents 8-bit gradient banding without touching text or borders.
- Every headline, paragraph, and button maintains **≥ 4.5:1** contrast over the aurora.
- Motion (if enabled) animates **only `transform`** and respects `prefers-reduced-motion: reduce`.
- Foreground UI stays clean, neutral, and uncluttered (no uppercase micro-eyebrows, no nested cards, no overlapping docks).
