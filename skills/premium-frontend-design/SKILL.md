---
name: premium-frontend-design
description: >-
  Craft, redesign, audit, and polish production-ready web user interfaces
  (landing pages, dashboards, admin panels, forms, modals, cards, navigation,
  responsive layouts, Light/Dark themes, Festival/Seasonal Themes for Noel/Tet/Mid-Autumn/National Holiday,
  and micro-interactions/Canvas effects) to a premium, modern, creative standard.
  Use automatically whenever the user asks to design, build, style, beautify,
  enhance, refactor, or review frontend web UI/UX (thiết kế giao diện, làm đẹp
  UI/UX, theme lễ tết, tối ưu responsive, Light/Dark mode, animation). Enforces
  a Design -> Implement -> Visual Review (Before/After screenshots, Aesthetic
  Scoring, FPS, Bundle & A11y audits) -> Refine -> Double Check workflow with
  live Desktop/Mobile verification, existing primitive reuse, and zero
  unnecessary dependencies. Do NOT use for inline Antigravity chat HTML widgets
  (use `generative_ui`), Figma-file authoring (use `figma-*`), or backend-only tasks.
---

# Premium Frontend Design

Deliver production web interfaces that feel intentionally art-directed, effortless to navigate, and crisp across every viewport, theme, and interaction state—without bloating bundles or breaking existing architecture.

## 1. Core Philosophy & Anti-AI-Slop Guardrails

Every interface must carry a **deliberate aesthetic point of view** shaped by the brand, domain, and user task—not a generic template.

### Never Ship These AI Clichés
- **Generic gradients & neon soup**: Purple/indigo-to-pink SaaS hero gradients on stark `#ffffff` backgrounds, glowing rainbow borders, traffic-light Christmas red/green, or unfocused heavy blur blobs competing with content.
- **Template monotony**: Repeating identical 3-column icon-in-a-circle feature grids, symmetric card walls without hierarchy, or cookie-cutter centered hero + 3 badges + 3 cards.
- **Shallow polish**: Unstyled browser inputs/scrollbars, inconsistent radii, cramped inner padding (`p-2` inside heavy outer borders), floating pills colliding with sticky bottom bars, or placeholder copy.
- **Muddy glass & weak contrast**: Frosted backgrounds where underlying text bleeds through, invisible dark-mode borders, or muted text failing readability.

### Engineering Discipline
1. **Reuse First**: Before writing a new UI component or CSS class, inspect existing design tokens (`app/globals.css`, Tailwind config) and primitives (`components/ui/*` — verify exact exported subcomponents/props before importing).
2. **Zero Unnecessary Dependencies**: Do **not** install `framer-motion`, `gsap`, `three`, `lottie`, extra icon packs, or heavy component libraries when CSS transitions/keyframes, semantic HTML (`<dialog>`, `<details>`), inline SVG, or Canvas 2D achieve equal or better craft at a fraction of the edge bundle cost.
3. **Production Completeness**: Every interactive component must handle `default`, `hover`, `focus-visible`, `active`, `disabled`, `loading`, `empty`, and `error` states gracefully.

---

## 2. Design System & Visual Craft Standards

### Design Tokens & Palette Architecture
- **Semantic Tokens Only**: Use CSS custom properties (`--bg`, `--bg-soft`, `--card`, `--text`, `--muted`, `--border`, `--accent`) switched via Light/Dark root classes (`[data-festival="<key>"]` for seasonal overlays). Never scatter raw hex values across JSX when a token applies.
- **60-30-10 Color Harmony**:
  - `60%` primary canvas and breathing whitespace (warm tinted neutral or crisp dark slate—never raw `#000000` or sterile `#ffffff` everywhere).
  - `30%` secondary surfaces, cards, navigation rails, and subtle dividers.
  - `10%` disciplined primary brand accent reserved for key CTAs, active tabs, and critical highlights, plus semantic status colors (`success`, `warning`, `error`, `info`).
- **WCAG AA Minimum Contrast**: `>= 4.5:1` for normal body text (`< 18px` bold / `< 24px` regular); `>= 3:1` for large headings, icons, borders, and focus rings.

### Typography & Visual Hierarchy
- **Modular Fluid Scale**: Use `clamp()` for hero/display headings (e.g., `clamp(2rem, 1.35rem + 2.6vw, 3.5rem)`) with tight display tracking (`-0.02em` to `-0.03em`) and leading `1.08–1.18`.
- **Body & Micro-Copy**: Keep reading measures at `60–75ch`, line-height `1.55–1.7`, and minimum readable size `>= 12px` for badges/captions (`>= 14–16px` for body text and `<input>` fields to prevent iOS Safari auto-zoom).
- **Data & Diacritics**: Set `font-variant-numeric: tabular-nums` on prices, counts, timers, and table numbers. Always verify Vietnamese diacritics (dấu thanh, ă/â/ê/ô/ơ/ư) never clip against tight `line-height` or `overflow-hidden`.
- **One Focal Point per Viewport**: Differentiate primary action, supporting metadata, and secondary links through size, weight, contrast, and placement—never make every element shout at equal weight.

### Spacing, Layout & Responsive Ergonomics
- **4px / 8px Rhythm**: Align padding, gaps, and section cadence cleanly to a `4px`/`8px` grid (`6–12px` within controls, `24–32px` between distinct groups, `64–112px` desktop / `40–64px` mobile section rhythm).
- **Varied Layout Cadence**: Alternate visual pacing across sections (editorial split, bento/asymmetric grid, sticky detail summary, compact strip) instead of stacking identical boxed grids.
- **Mobile-First Breakpoints**: Design from `375px` up (`375px` mobile, `768px` tablet, `1280px–1440px` desktop). Guarantee zero horizontal overflow (`scrollWidth <= innerWidth`), `min-w-0` on flex/grid children, and `>= 44×44px` standalone interactive touch targets.

### Light & Dark Mode Parity
- **Light Mode Craft**: Build depth with soft tinted surfaces, subtle warm shadows (`rgba(15, 23, 42, 0.06)` + subtle accent tint), and hairline borders.
- **Dark Mode Craft**: Do **not** simply invert colors or use heavy black shadows. Step surface luminance cleanly (`bg < bg-soft < card < elevated-popover`) and define edges with crisp `1px` translucent borders (`rgba(...)`) and slightly desaturated accents.
- **Full Coverage**: Audit glass blur overlays, status badges, SVG ornaments, `<canvas>` particles, focus rings, and form borders in **both** Light and Dark modes.

### Motion & Micro-Interactions
- **Purposeful Feedback**: Animations must clarify spatial transitions, reveal hierarchy, or confirm tactile interaction (button press `scale(0.98)`, pointer-safe card lift, smooth tab indicator, skeleton shimmer).
- **60fps Hygiene**: Animate GPU-composited properties (`transform`, `opacity`) with smooth deceleration (`cubic-bezier(0.22, 1, 0.36, 1)`); avoid animating `width`, `height`, `top`, `left`, or `box-shadow` across large lists.
- **Accessibility & Edge Perf**: Always respect `@media (prefers-reduced-motion: reduce)`. Lazy-load non-critical decorative effects (e.g., Canvas particles/popups via `next/dynamic` `ssr: false` with DPR cap, offscreen sprite cache, delta-time loop, visibility pause, and full cleanup on unmount).

---

## 3. Mandatory 5-Stage Workflow

Follow these five stages in order on every non-trivial frontend UI task:

```text
1. Design ──▶ 2. Implement ──▶ 3. Visual Review ──▶ 4. Refine ──▶ 5. Double Check
                                      │                    │
                                      └──── Fix & Re-check ┘
```

### Stage 1: Design (Before Editing Code)
1. Inspect existing tokens, `app/layout.tsx` fonts, and `components/ui/*` exports to preserve brand continuity and maximize reuse.
2. Load the matching reference files from Section 4 ([ui-patterns.md](./references/ui-patterns.md), [animation-guidelines.md](./references/animation-guidelines.md), and [festival-themes.md](./references/festival-themes.md) for seasonal themes).
3. Capture baseline **Before** metrics/screenshots (`Visual Review` prep) and write concise design notes: visual direction, token plan, responsive behavior, interactive states, and zero-new-dependency check.

### Stage 2: Implement
1. Build with semantic HTML landmarks (`header`, `nav`, `main`, `section`, `footer`), verified UI primitives, tokenized Light/Dark variables, and lazy-loaded (`ssr: false`) visual enhancements.
2. Implement complete keyboard navigation (`Tab`, `Enter`, `Space`, `Escape` + focus capture/restoration for overlays/popups), `focus-visible` rings, `prefers-reduced-motion` safety, and `loading`/`empty`/`error`/`disabled` states.

### Stage 3: Visual Review (Live Desktop & Mobile Inspection)
1. Start or connect to the local dev/preview server and inspect via the `browser` subagent across **Desktop (`1440×900`)** and **Mobile (`375×812`)** in **both Light and Dark modes** (plus every active festival theme when applicable).
2. Follow [visual-review-protocol.md](./references/visual-review-protocol.md) to run:
   - **Before / After Screenshot Comparison**
   - **Aesthetic Scoring Rubric** (Gate: mean `>= 4.0 / 5`, zero criteria `< 4`)
   - **Live Browser Scripts** (DOM overflow, broken images, touch targets, fixed-overlay collision, 2-second live FPS/long-task check, accessibility & modal semantics)
3. **Honesty Rule**: If no browser tool or runnable server exists, **never** claim a visual or FPS pass—explicitly state `Visual Review: UNVERIFIED (reason: <exact blocker>)` and verify statically + via builds/tests.

### Stage 4: Refine
1. Log every defect found (`[Viewport / Theme / Mode] Location — Symptom -> Root Cause -> Fix`), including any Aesthetic Criterion `<= 3`.
2. Fix root causes cleanly (never arbitrary `!important` or negative-margin patches), capture updated **After** screenshots, and re-run failing checks until zero defects remain.

### Stage 5: Double Check (Pre-Ship Gate)
1. Complete an independent audit against [design-system-checklist.md](./references/design-system-checklist.md) (Sections 1–10, plus Section 11 for Festival Themes).
2. Run typecheck, unit tests, and production build checks (`npm.cmd run build` / `npm.cmd run cf:build`), verifying Before/After Cloudflare Worker bundle budgets (`< 3.00 MiB` gzip) and `themeKey = "none"` / operational route regressions.
3. Report exact verified viewports, modes, Aesthetic Scores, FPS readings, build/bundle metrics, and any untouched-route checks.

---

## 4. Reference Routing & Library (Read Before Designing)

Load the exact guide(s) matching your active sub-task:

| When working on... | Read first | Covers |
| :--- | :--- | :--- |
| Layouts, typography, cards, forms, modals, responsive grids, Light/Dark tokens | [ui-patterns.md](./references/ui-patterns.md) | React/Next.js layout cadence, Vietnamese `clamp()` scale, verified primitives, responsive blueprint, single-source CSS tokens |
| Hover lift, transitions, accordions, scroll reveals, Canvas effects, reduced motion | [animation-guidelines.md](./references/animation-guidelines.md) | Motion tokens, pointer-safe hover, `IntersectionObserver`, `dt`-normalized offscreen Canvas 2D, 60fps & A11y rules |
| Festival & Seasonal Themes (Noel, Tết, Trung Thu, Lễ lớn VN) | [festival-themes.md](./references/festival-themes.md) | Seasonal `[data-festival]` Light/Dark palettes, cultural SVG art direction, sprite-atlas Canvas physics, banners, popups & micro-interactions |
| Quick code sanity check (anti-patterns vs. clean implementation) | [patterns.md](./examples/patterns.md) | Side-by-side **Do vs. Don't** JSX snippets (tokens, pricing/offers, states, primitive reuse, lazy Canvas, festival isolation) |
| Stage 3 & 4 browser verification, scoring & profiling | [visual-review-protocol.md](./references/visual-review-protocol.md) | Before/After screenshot matrix, 5-criteria Aesthetic Scoring Gate, DOM/FPS/A11y JS audits, bundle & regression gates |
| Stage 1 planning & Stage 5 pre-ship audit | [design-system-checklist.md](./references/design-system-checklist.md) | 11-section Pass/Fail gate covering Brand, Type, WCAG AA, Rhythm, Light/Dark, Motion, A11y, FPS/Bundle, Regression & Festivals |
