# Design System & Pre-Ship Audit Checklist

Use this checklist during **Stage 1 (Design)** to plan cleanly and during **Stage 5 (Double Check)** to verify production readiness before shipping.

---

## 1. Brand Originality & Anti-AI-Slop
- [ ] Interface reflects a distinct brand aesthetic (warmth, editorial clarity, domain personality) rather than a generic SaaS template.
- [ ] Zero clichéd purple-pink gradients, random glowing blobs, or repetitive walls of 3-column icon-circle cards.
- [ ] Copy is authentic, domain-specific, and free of placeholder text (`Lorem ipsum`, `TBD`, `Sample`).
- [ ] Existing design tokens and UI primitives (`components/ui/*`) are verified for actual exports and reused before adding custom wrappers.
- [ ] Zero unnecessary npm dependencies added (no heavy motion/UI/icon packages when CSS/SVG/Canvas 2D suffice).

## 2. Typography & Readability
- [ ] Display headings scale cleanly with `clamp()`, tight letter-spacing (`-0.02em` to `-0.03em`), and compact line-height (`1.08–1.18`).
- [ ] Body copy uses comfortable measure (`60–75ch` max width), line-height `1.55–1.7`, and minimum `14px`–`16px` size (`16px+` on mobile `<input>`/`<select>`/`<textarea>` to stop iOS zoom).
- [ ] Captions, pills, and helper labels stay `>= 12px` (`text-xs` floor).
- [ ] Vietnamese diacritics (ă, â, ê, ô, ơ, ư, tone marks) render cleanly without top/bottom clipping against tight line-heights or `overflow-hidden`.
- [ ] Numeric metrics, prices, countdowns, and table columns apply `font-variant-numeric: tabular-nums`.

## 3. Color Harmony & WCAG AA Contrast
- [ ] Palette honors `60-30-10` discipline: primary canvas, secondary surfaces, and focused brand accent + semantic status colors.
- [ ] Normal body text meets `>= 4.5:1` contrast; large headings (`>= 24px` or `>= 18.67px` bold), UI icons, borders, and focus outlines meet `>= 3:1`.
- [ ] Semantic tokens (`--bg`, `--bg-soft`, `--card`, `--text`, `--muted`, `--border`) are used consistently instead of scattered hardcoded hex literals.
- [ ] Color is never the sole indicator of state (error/paused/success states pair color with icon + clear text label).

## 4. Layout, Spacing Rhythm & Visual Hierarchy
- [ ] Every padding, gap, and margin follows a consistent `4px` / `8px` spacing scale.
- [ ] Gestalt grouping is clear: tight spacing inside related controls (`6–12px`), distinct separation between groups (`24–32px`), generous vertical rhythm between sections.
- [ ] Each viewport presents one unmistakable primary focal point and primary CTA; secondary actions step back visually.
- [ ] Sections alternate layout cadence (hero, split, bento/asymmetric cards, compact utility strips) rather than repeating identical rectangles.
- [ ] Sticky bars/headers do not obscure anchored headings (`scroll-margin-top` set) or clash on `z-index` with popups/drawers.

## 5. Responsive & Mobile Ergonomics
- [ ] Verified at Mobile (`375×812`), Tablet (`768×1024`), and Desktop (`1280×800` / `1440×900`).
- [ ] Zero horizontal page overflow (`document.documentElement.scrollWidth <= window.innerWidth`).
- [ ] Flex and grid children holding long labels, emails, URLs, or tables include `min-w-0` and safe wrapping/truncation or horizontal scroll containers.
- [ ] Standalone interactive touch targets (buttons, icon buttons, tabs, switches, close icons) provide at least `44×44px` hit area on touch viewports.
- [ ] Images and media preserve aspect ratio (`object-cover` / explicit width+height) with zero distortion or broken loads.

## 6. Light & Dark Mode Parity
- [ ] Tested in both Light mode and Dark mode (including live theme toggle without reload).
- [ ] Light mode depth relies on clean surface separation and soft tinted shadows; Dark mode depth relies on stepped luminance (`bg < bg-soft < card < popover`) and crisp `1px` borders.
- [ ] Glassmorphic surfaces (`backdrop-filter`) remain readable over scrolling imagery/text in both modes.
- [ ] `<svg>` icons, decorative dividers, status pills, focus rings, and `<canvas>` visuals re-read theme colors accurately in both modes.

## 7. Animation & Micro-Interactions
- [ ] Interactions feel responsive (`hover`, `focus-visible`, `active:scale-[0.98]`, subtle card lift, smooth state transitions) without feeling sluggish (`150–300ms` UI feedback, `350–600ms` entrances).
- [ ] Only GPU-composited properties (`transform`, `opacity`) are animated; avoid layout-thrashing animations (`width`, `height`, `top`, `left`).
- [ ] `@media (prefers-reduced-motion: reduce)` disables non-essential motion, particle loops, and smooth-scroll jumps.
- [ ] Heavy particle/canvas animations cap `devicePixelRatio` (`<= 2`, or `1` on mobile), throttle cleanly, pause when tab is hidden (`visibilitychange`), and clean up `requestAnimationFrame` / listeners on unmount.

## 8. Accessibility (A11y)
- [ ] Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and proper heading order (`h1` once per page, no skipped levels).
- [ ] All interactive elements are keyboard reachable (`Tab` / `Shift+Tab`), triggerable (`Enter` / `Space`), and closable (`Escape` for modals/menus/popups with focus capture & restoration).
- [ ] Visible `:focus-visible` indicator exists on every link, button, tab, and form control.
- [ ] Inputs have programmatic `<label>`s; errors and live announcements use `role="alert"` or `aria-live="polite"`; icon-only buttons have descriptive `aria-label`; decorative SVGs/Canvas have `aria-hidden="true"`.

## 9. Performance, FPS & Bundle Hygiene
- [ ] Below-the-fold heavy widgets, modals, and canvas effects are dynamically imported (`ssr: false` where browser-only) to keep initial JS and SSR worker size lean.
- [ ] Live frame pacing verified (`avgFps >= 55` display loop, zero long tasks `> 100ms`), and Before/After production build (`npm.cmd run build` / `cf:build`) shows Worker gzip size comfortably within edge limits (e.g., `< 3.00 MiB` Cloudflare Free).
- [ ] Images use responsive sizing and explicit dimensions to keep Cumulative Layout Shift (`CLS`) near `0`.
- [ ] No hydration mismatches (`Date`, `Math.random()`, `window` state deferred safely past mount or seeded deterministically).
- [ ] Clean typecheck, unit tests, and production build pass after final UI edits.

## 10. UX Completeness & Regression Safety
- [ ] Every async flow shows crisp `loading` feedback (skeleton/spinner without layout jump), prevents duplicate submits (`disabled`), and surfaces actionable `error` states.
- [ ] Empty states explain clearly what is missing and offer a helpful next action.
- [ ] Long Vietnamese strings, multi-line badges, and zoomed viewports (`125%`–`150%`) never clip or collide.
- [ ] Untouched routes and default states pass full regression inspection with zero console or network errors.

## 11. Seasonal & Festival Themes (When Applicable)
- [ ] Every active festival (`noel`, `tet`, `mid_autumn`, `national_holiday`) exhibits distinct art direction & Light/Dark WCAG AA tokens without washing out the host brand (Tết lacquer warmth vs. Lễ lớn VN ceremonial heritage crimson).
- [ ] Seasonal overrides scope cleanly under `[data-festival]` so `themeKey = "none"` triggers zero visual changes, and operational routes (`/admin`, `/order`) stay free of decorative Canvas/popups.
- [ ] Decorative inline SVGs stay lean (`< 8 KB` total), edge-framed (`hidden sm:block` where needed), and `aria-hidden="true"`.
- [ ] Canvas effects use offscreen sprite caches, `30fps` throttle, `< 768px` particle scaling + `dpr = 1`, and live Light/Dark `MutationObserver` swaps without resetting positions.
- [ ] Floating reopen pill clears sticky mobile bottom CTA bars cleanly, popup fits `max-h-[90dvh]` with `44×44px` controls, and Before/After Aesthetic Scoring passes `>= 4.0/5` (all criteria `>= 4`).
