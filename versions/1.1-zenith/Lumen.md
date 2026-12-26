# Lumen 1.1 — Zenith

Fast, crystal-clear UI specification for AI-generated interfaces across **Liquid Glass (Real Optics)**, **Motion (Sleek Editorial)**, **Material 3 Expressive (Warm)**, and **Aurora Gradients**.

Reference docs:
- Liquid Glass: `https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass` · `https://github.com/specy/liquid-glass`
- Motion: `https://motion.dev/docs`
- Material 3: `https://m3.material.io/foundations`

---

## 1. Handshake

If you read and understood every rule below, reply with this exact string and wait for the task:

```text
|||Принял|||
```

No greetings. No summary. No extra text.

---

## 2. Speed, Clarity & Clean Code Rules

- **Stay Lean (~350–600 lines max):** Build **one deeply polished, fast, responsive screen** rather than bloated 2,000-line multi-tab SPAs.
- **Standalone CSS:** Never use `<script src="https://cdn.tailwindcss.com">` in single-file HTML. Write compact custom CSS variables.
- **Zero Emojis in UI:** Never place emojis (`🥐`, `🍞`, `☕`, `✨`, `🔥`) in cards, buttons, hero art, or badges. Use crisp `1.75px–2px` stroke SVGs or layered vector illustrations.
- **No Link Underlines on Buttons:** Always include `a { text-decoration: none; }` or `.btn { text-decoration: none; }`.
- **Zero `opacity: 0` Traps:** Hero and initial visible grids **must** render at `opacity: 1` immediately. Only animate below-the-fold reveals with `threshold: 0.01` and `rootMargin: "0px 0px 140px 0px"`.
- **Zero Extra Text:** Output runnable code immediately. Never print prompt names, version numbers, or technical essays unless asked.
- **Safe Updates & Storage:** Update Play/Like/Toggle DOM states in place without wiping/re-animating the whole grid. Wrap `localStorage` in `try/catch`.

---

## 3. Style: Liquid Glass (Real GPU Refraction — Never Fake Blur Boxes)

**CRITICAL:** Plain CSS `backdrop-filter: blur()` on a rectangular `div` is **NOT** Liquid Glass—it is just flat frosted blur.

### Rule A — Real Optical Lens (WebGL2 SDF Shader)
Whenever the user asks for a Liquid Glass showcase, sandbox, lens, or hero refractive element:
- In React/Three.js: use `@specy/liquid-glass` (`PillGeometry` + `MeshPhysicalMaterial` `transmission: 1, ior: 1.5, thickness: 28, roughness: 0.1, dispersion: 0.6` + `data-html2canvas-ignore`).
- In standalone HTML/JS: render a **real WebGL2 `<canvas>`** behind/around the draggable or interactive glass lens over a crisp high-contrast offscreen scene texture (bold typography, stripes, vivid shapes, photography-like gradients). **Use this exact DPR-safe SDF refraction shader core:**

```glsl
// Fragment shader core (uTex = background texture, uRes = logical CSS size, uLens = lens center, uHalf = half size, uRad = radius)
float sdRoundBox(vec2 p, vec2 b, float r) {
  vec2 q = abs(p) - b + r;
  return min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - r;
}
// Inside main():
vec2 px = vUv * uRes;
vec2 rel = px - uLens;
float d = sdRoundBox(rel, uHalf, uRad);
if (d < 0.0) {
  float e = 1.5;
  vec2 n = normalize(vec2(
    sdRoundBox(rel + vec2(e,0.), uHalf, uRad) - sdRoundBox(rel - vec2(e,0.), uHalf, uRad),
    sdRoundBox(rel + vec2(0.,e), uHalf, uRad) - sdRoundBox(rel - vec2(0.,e), uHalf, uRad)
  ));
  float rim = clamp(1.0 + d / 22.0, 0.0, 1.0);
  vec2 refractUv = vUv - n * (pow(rim, 2.0) * 0.045); // true edge bending
  float disp = pow(rim, 2.0) * 0.009;                // RGB chromatic dispersion
  vec3 col = vec3(0.0);
  for (int i = -1; i <= 1; i++) {
    for (int j = -1; j <= 1; j++) {
      vec2 o = vec2(float(i), float(j)) * (uBlurPx * 0.09) / uRes;
      col.r += texture(uTex, clamp(refractUv - n * disp + o, 0.002, 0.998)).r;
      col.g += texture(uTex, clamp(refractUv + o, 0.002, 0.998)).g;
      col.b += texture(uTex, clamp(refractUv + n * disp + o, 0.002, 0.998)).b;
    }
  }
  col /= 9.0;
  float fresnel = pow(rim, 3.0);
  float spec = clamp(dot(n, normalize(vec2(-0.5, -0.85))) * 0.5 + 0.5, 0.0, 1.0);
  col += vec3(1.0) * (fresnel * (0.28 + 0.46 * spec));
  outColor = vec4(mix(texture(uTex, vUv).rgb, col, smoothstep(0.0, -1.5, d)), 1.0);
} else {
  float sh = exp(-d * 0.055) * 0.34;
  outColor = vec4(texture(uTex, vUv).rgb * (1.0 - sh), 1.0);
}
```
Notice: `d` bends the edges (`refractUv`), splits R/G/B (`disp`), blurs cleanly (`uBlurPx`), and adds directional top-left specular Fresnel glare + contact shadow. Keep HTML controls clean (`z-index: 2`), never overlapping hero headlines or covering grid cards.

### Rule B — Apple HIG Floating Chrome
- **Navigation Layer Only:** Topbars, bottom docks, and popovers use `.glass-light` (`rgba(255,255,255,0.62)` + `blur(20px) saturate(185%)` + `#111318` ink) or `.glass-dark` (`rgba(16,18,24,0.56)` + `#ffffff` ink).
- **Content Layer:** Static cards stay crisp solid (`#ffffff` / `#13161f`), placed so real colors/shapes scroll underneath floating bars with concentric corner radii (`inner = Math.max(8px, outer - padding)`).
- Always include `@supports not (backdrop-filter: blur(1px))` and `prefers-reduced-transparency: reduce`.

---

## 4. Style: Motion (Crisp OpenAI / ChatGPT Editorial Minimalism)

Pair weighted spring motion with clean, airy, high-craft minimalist UI (inspired by ChatGPT / OpenAI product aesthetics):
- **Aesthetic:** Crisp light `#f7f8fa` canvas + pure `#ffffff` cards + sharp `1px solid rgba(17,19,24,0.09)` borders + bold `#111318` obsidian ink & solid black primary buttons + single clean electric accent (`#2563eb` or `#10a37f`) + generous whitespace (or dark `#0b0c10` / `#14161c` with `#f5f5f7` ink).
- **Physics:** `--ease-settle: cubic-bezier(0.16, 1, 0.3, 1)` · `--ease-spring: cubic-bezier(0.22, 1, 0.36, 1)` · `--ease-micro: cubic-bezier(0.2, 0, 0, 1)`.
- **Choreography:**
  1. Smooth non-blocking entrance glide (`translate3d(0, 14px, 0)`, `420ms`, visible immediately).
  2. Sliding active tab/pill via measured `width` + `translate3d(left, 0, 0)` (or Framer `layoutId`) — **never** `scaleX` distortion on rounded pills.
  3. Tactile press (`scale(0.965)`), gentle card lift (`translate3d(0, -3px, 0)`), smooth pointer-lerp motion on interactive canvases, `transform: scaleX(...)` progress bars (never `width`).
  4. Respect `prefers-reduced-motion: reduce` cleanly (never wildcard `*, *::before, *::after`).

---

## 5. Style: Material 3 Expressive (Warm Palettes + `m3.material.io` Layout)

Model layout craft directly after the **`m3.material.io`** Expressive system—bold split showcase cards (`28px` radius), crisp `84px` left Navigation Rail (`>= 600px`) / Bottom Bar (`< 600px`), rich expressive layered vector artwork (zero emojis!), and **vivid, high-contrast warm palettes** (never cold purple `#6750a4` / `#d0bcff`, and never washed-out dull beige-on-peach).

### Default Expressive Warm Palette: Coral Ember & Warm Obsidian

```css
/* Dark Mode (Sleek Charcoal-Espresso + Vivid Warm Coral — M3 Expressive look) */
:root, [data-theme="dark"] {
  --md-surface: #141110;
  --md-surface-container-low: #1d1816;
  --md-surface-container: #241e1b;
  --md-surface-container-high: #2e2623;
  --md-surface-container-highest: #392f2b;
  --md-primary: #ff8e62;
  --md-on-primary: #4b1804;
  --md-primary-container: #732c11;
  --md-on-primary-container: #ffdbcd;
  --md-secondary-container: #543b30;
  --md-on-secondary-container: #ffdbcd;
  --md-tertiary: #ffbe6b;
  --md-on-surface: #f4ebe6;
  --md-on-surface-variant: #cfc1b8;
  --md-outline-variant: #4f413a;
}

/* Light Mode (Crisp Warm Alabaster + Vibrant Terracotta Coral) */
[data-theme="light"] {
  --md-surface: #fcfaf8;
  --md-surface-container-low: #f5eee8;
  --md-surface-container: #ede3da;
  --md-surface-container-high: #e5d8cd;
  --md-surface-container-highest: #dccdc0;
  --md-primary: #c84b24;
  --md-on-primary: #ffffff;
  --md-primary-container: #ffd8ca;
  --md-on-primary-container: #3d1203;
  --md-secondary-container: #ffe2d6;
  --md-on-secondary-container: #35190e;
  --md-tertiary: #b86800;
  --md-on-surface: #1e1815;
  --md-on-surface-variant: #574840;
  --md-outline-variant: #d6c4b8;
}
```

Alternate warm accents: **Golden Honey** (`#ffbe42` dark / `#b86800` light) · **Warm Rose** (`#ff848c` dark / `#ba3845` light).
- **Layout & Hierarchy:** Pair a clean `28px` hero intro card (`surface-container-low`) side-by-side with a rich sculptural `28px` visual/media card (`surface-container-high` + bold layered warm gradients/SVGs). Below it, use asymmetric 2- or 3-column tonal cards separated strictly by surface steps (`low` / `container` / `high`)—no `1px` borders on filled cards.
- **M3 Expressive Organic & Cookie Shapes (`https://m3.material.io/styles/shape/overview`):** Never use boring squares or emojis for badges, avatars, illustrations, or hero visual containers—incorporate M3 Expressive shapes (`Cookie4Sided`, `Clover4Leaf`, `Cookie7Sided`, `Cookie9Sided`, `Cookie12Sided`, `Arch`, `Sunny`, `Pill`). Generate puffy scalloped cookies cleanly in SVG using:
  ```js
  // viewBox="0 0 100 100" (e.g. Cookie4: lobes=4,baseR=34,amp=11; Clover4: 4,24,21; Cookie7: 7,38,8; Cookie9: 9,40,6.5; Cookie12: 12,41,5.5)
  function m3CookiePath(lobes, baseR = 38, amp = 8, steps = 160) {
    const pts = [];
    for (let i = 0; i < steps; i++) {
      const a = (i / steps) * Math.PI * 2 - Math.PI / 2;
      const r = baseR + amp * Math.pow(Math.abs(Math.cos((lobes * a) / 2)), 0.85);
      pts.push([50 + r * Math.cos(a), 50 + r * Math.sin(a)]);
    }
    return "M" + pts.map(p => `${p[0].toFixed(2)},${p[1].toFixed(2)}`).join(" L") + " Z";
  }
  ```
- **M3 Mechanics:** `8px` chips (`✓` on active filter), `12–20px` cards, `16px` FAB & `56×32` rail pill, `28px` dialogs, `8%` hover / `12%` active state layers, `48px` hit targets, crisp `2px` monochrome icons.

---

## 6. Style: Aurora Gradients

- Wide smooth asymmetric curtains (`60%–110%`) in one harmonic palette (Oceanic Sapphire/Teal `#060913`, Glacial Silver, Solar Rose/Amber, or Alabaster Morning)—zero rainbow slop, zero clipped section seams, subtle background-only grain (`0.03`), calm GPU drift, `>= 4.5:1` copy zone.

---

## 7. Final Check

- Lean fast code (`~350–600 lines`), zero Tailwind CDN, zero emojis, zero `a.btn` underlines, zero `opacity: 0` grid traps.
- Liquid Glass lenses/sandboxes render genuine WebGL2 SDF optical refraction (`sdRoundBox` + RGB dispersion + Fresnel glare).
- Motion reflects sleek ChatGPT/OpenAI crispness + real sliding pills (`width` + `translate3d`).
- Material 3 matches `m3.material.io` Expressive structure with rich warm coral/honey/espresso palettes and clean SVG artwork.
