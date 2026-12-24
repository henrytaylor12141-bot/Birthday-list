---
name: premium-build
description: Applies the owner's design, animation, UX and security standard when building, redesigning or reviewing a website or app. Use for any new page, screen, component, landing page, redesign, animation, color palette choice, pre-ship check, login flow, file upload, payment work or App Store listing (screenshots, app previews, in-app events).
---

# Premium build

Simple on the surface, high craft underneath. Every project must look different from the last one.

## Workflow

Copy this checklist and work through it:

```
- [ ] 1. Lock the fingerprint (below) before writing UI code
- [ ] 2. Build
- [ ] 3. Screenshot at phone and desktop width, look at it, fix, repeat
- [ ] 4. Pass reference/ship-gate.md (0-3 AI tells allowed)
- [ ] 5. Pass the parts of reference/security.md that apply
- [ ] 6. App Store release only: follow reference/app-store.md
```

## 1. Fingerprint

State all six in a few lines. Check them against the log at the bottom and do not repeat a past combination.

1. **Layout archetype**: editorial split, bento app, single-rail utility, full-bleed showcase, command-driven workspace, or another distinct structure.
2. **Palette**: one from [reference/palettes.md](reference/palettes.md), mapped to `canvas`, `surface_elevated`, `ink_primary`, `ink_muted`, `accent`, `border`.
3. **Type**: a distinctive display face with a UI or mono partner, or one variable family used at extremes. Not Inter, Roboto, Open Sans, Lato, system defaults or Space Grotesk.
4. **Corners**: sharp, soft or squircle. Nested radius = outer radius - padding.
5. **Motion signature**: snappy spring, damped scroll scrub, or calm fade-slide. One only.
6. **Hero hook**: the real product, a demo or a visual loop, understood within 3 seconds.

## 2. Color and type

- Let one color dominate, with a sharp accent. Evenly spread color looks timid.
- In apps, save the accent for the primary action. On brand pages, color may carry whole sections.
- No pure black or white. Tint darks slightly and warm the whites.
- Check contrast by calculation: 4.5:1 for body text, 3:1 for large text.
- Put the number first and large, its label second and small.
- Mascots and illustrations: flat vector, at most three colors, readable at small size.

## 3. Motion

- Prefer one well-staged page load over many scattered effects.
- Animate `transform` and `opacity` only. Always honor `prefers-reduced-motion`.
- Content must stay visible if an animation never runs.
- Every tap gets a visible response at once, and always within 400ms.
- Put hover styles inside `@media (hover: hover)` so taps do not leave them stuck.

Start with CSS. Add a library only when CSS cannot do the job, and pick one per job:

| Need | Use |
|---|---|
| Scroll-driven timelines | GSAP |
| React layout, gesture and shared-element motion | Motion |
| Smooth scrolling | Lenis |
| Interactive vector states | Rive |
| One signature 3D moment | Three.js |
| Page transitions without React | Barba.js |
| Small SVG accents | Anime.js |
| React component starting points | 21st.dev, React Bits (restyle them) |

## 4. Small details people feel

- Corners that ease in (`corner-shape: squircle`) where supported.
- Center icons by eye: a play triangle sits slightly right of center.
- Offer undo instead of "are you sure?" where the action can be reversed.
- Keep platform habits working: swipe back, tap the top to scroll up, briefly show the last password character on mobile.
- At a paywall, a theme change can regain attention. Keep price, terms and the close button obvious.

## Past fingerprints

Add a line after each build.

- **Birthday List**: stacked full-bleed sheets, palette 01, Archivo Expanded, large curved top corners, scroll slide-over, hero tabs that double as navigation.
