# Festival & Seasonal Themes Design System (Noel, Tết, Trung Thu, Lễ lớn VN)

Comprehensive guide for art-directing, implementing, and verifying distinct seasonal atmospheres across Vietnamese web storefronts without bloating SSR edge bundles, cluttering readability, or mutating core brand flows.

---

## 1. Architecture, Brand Preservation & Zero-Regression Contract

1. **Token-Scoped Layering (`[data-festival]`)**:
   - Wrap public pages with `<div data-festival={activeThemeKey}>`, leaving `activeThemeKey` as `undefined` when `themeKey === "none"`.
   - Scope all seasonal background shifts, radial auras, headers, banners, popups, and scroll progress tints under `[data-festival="<key>"]` and `html.dark [data-festival="<key>"]` in `components/event-theme/festival-themes.css` (imported in `EventThemeShell.tsx`, `EventThemeBanner.tsx`, and `EventThemePopup.tsx` so public pages and Admin Live Preview load festival tokens while keeping `/order` CSS at baseline size). When no festival is active, zero seasonal CSS overrides fire (`themeKey === "none"` regression = zero visual delta).
2. **Preserve Brand Core & Operational Routes**:
   - Keep the host brand's logo geometry, core culinary warmth, typography (`Be Vietnam Pro`), booking/checkout hierarchy, Admin CMS contracts, and public/admin APIs unchanged.
   - **Never inject decorative Canvas loops or greeting popups into `/admin` or transactional QR ordering (`/order`)**, where high task density and readability win.
3. **Cloudflare / Edge Bundle Hygiene**:
   - Dynamically import `EventThemeParticles` and `EventThemePopup` using `next/dynamic(..., { ssr: false, loading: () => null })` inside the client shell so edge SSR workers carry `0` extra bytes.
   - All seasonal ornaments must be compact inline SVGs (`< 8 KB` total across all 4 themes) and Canvas 2D offscreen sprites—never external video, Lottie JSON, or WebGL libraries.

### Required Semantic Festival Token Contract

Every `[data-festival="<key>"]` and `html.dark [data-festival="<key>"]` rule MUST define these tokens consistently:

```text
Page & Hero:     --festival-bg, --festival-bg-image, --festival-canvas-scrim,
                 --festival-bg-radial, --festival-header-bg, --festival-header-border,
                 --festival-section-alt-bg, --festival-progress-gradient,
                 --festival-cta-primary-bg, --festival-cta-primary-text,
                 --festival-cta-primary-shadow, --festival-hero-highlight-bg,
                 --festival-hero-underline, --festival-hero-badge-bg,
                 --festival-hero-badge-border, --festival-hero-badge-text,
                 --festival-card-border, --festival-card-shadow,
                 --festival-aura-1, --festival-aura-2, --festival-dock-bg
Banner:          --festival-banner-bg, --festival-banner-text, --festival-banner-muted,
                 --festival-banner-border, --festival-banner-ornament,
                 --festival-badge-bg, --festival-badge-border, --festival-badge-text,
                 --festival-cta-bg, --festival-cta-text, --festival-cta-shadow
Popup & Dialog:  --festival-popup-header-bg, --festival-popup-header-text,
                 --festival-popup-surface, --festival-popup-surface-soft,
                 --festival-popup-border, --festival-popup-body-text, --festival-popup-muted,
                 --festival-popup-cta-bg, --festival-popup-cta-text,
                 --festival-popup-secondary-bg, --festival-popup-secondary-text,
                 --festival-popup-secondary-border, --festival-popup-ornament
Accents:         --festival-accent, --festival-accent-ring
```

For rich colored backgrounds (`data-festival-canvas="rich"` on all 4 festival themes: `noel`, `tet`, `mid_autumn`, `national_holiday`), render a 2-tier system:
1. Tier-1 Hero & Popup Invitation Header: CSS-only Hero readability overlay (`FestivalHeroBackdrop` inside `EventThemeShell` so it never injects a competing `<img>` over Hero LCP) + Popup header `<picture>` using WebP artwork (`public/themes/bg-*.webp` desktop / `bg-*-mobile.webp` mobile, cached via `public/_headers`, 0 bytes in Cloudflare Worker JS).
2. Tier-2 iOS-Safari-safe fixed GPU layer (`.festival-fixed-backdrop` `position: fixed; inset: 0; z-index: 0;` + `--festival-canvas-scrim`), while cards/forms/add-on boxes remain elevated cream/white (`dark: #191512`) surfaces and canvas headings/navs switch to crisp ivory/gold (`festival-canvas-title`, `festival-canvas-eyebrow`, `festival-canvas-muted`, `festival-addon-surface`, `festival-subpage-panel`).

---

## 2. Art Direction & Seasonal Color Palettes (Light & Dark, WCAG AA)

### Anti-Cliché Guardrails
- **Warm Dalat Pine & Velvet Christmas (No traffic-light neon)**: Never pair saturated `#FF0000` + `#00FF00` or cold glacial sky-blue for Noel. Pair deep Dalat evergreen pine canvas (`#0C3526` Light / `#071C15` Dark), rich velvet berry crimson (`#B91C1C` / `#991B1B`), luminous snow white, and champagne gold (`#FACC15` / `#FEF08A`).
- **Separate Tết from National Holiday**: Both feature red + gold, yet represent distinct cultural moods. Give **Tết** vibrant festive vermilion + warm mai gold + peach highlights (`#DC2626` + `#E11D48` + `#FACC15` on warm cream-gold `#FFF6DF`); give **Lễ lớn VN / Quốc Khánh (30/4 – 2/9)** official **Cờ Đỏ Sao Vàng** silk crimson (`#DA251D`) + bright 5-point Golden Star (`#FFEC3D` / `#FACC15`) with silk-fold gradients & Hero backdrop.
- **Keep Trung Thu Warm & Earthy (No Indigo)**: Use warm honey gold (`#D97706` / `#FCD34D`) and roasted chestnut brown (`#3E2212` / `#6B3B1E`) reminiscent of mooncake boxes and wooden Dalat warmth.
- **Keep Dark Mode Rich, Not Muddy**: Avoid raw `#000000` black or eye-straining neon; step popup surfaces cleanly (`--festival-popup-surface`) with crisp `1px` translucent borders.
- **WCAG AA Contrast**: Body copy inside popups and muted subtitles inside gradient banners must hit `>= 4.5:1` contrast; CTAs, icons, and badges must hit `>= 3:1` (target `>= 7:1` on primary CTA text).

### Palette Blueprints Across All 4 Themes

| Festival Key | Art Direction Mood | Mode | Canvas (`--festival-bg` + Artwork) | Banner Gradient (`--festival-banner-bg`) | CTA (`bg` / `text`) | Primary CTA & Accent |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`noel`** | *Dalat Pine Forest Night* — rich evergreen pine canvas, velvet berry, champagne gold & snow white | Light | `#0c3526` + `bg-noel.webp` *(rich canvas)* | `108deg, #0f3d24 → #14532d → #7f1d1d` | `#facc15` / `#450a0a` | `#b91c1c → #dc2626` |
| **`noel`** | Midnight Dalat pine forest, warm fairy-light gold & crimson ornaments | Dark | `#071c15` + `bg-noel.webp` *(rich canvas)* | `108deg, #09291d → #14532d → #7f1d1d` | `#facc15` / `#3b0d0c` | `#facc15 → #f59e0b` |
| **`tet`** | *Imperial Crimson & Hoa Mai / Đào / Fireworks* — rich lacquer red + bright gold | Light | `#820c13` + `bg-tet.webp` *(rich canvas)* | `102deg, #7f0d14 → #b91c1c → #c81e18 → #9a3412` | `#facc15` / `#5c080c` | `#fde047 → #f59e0b` |
| **`tet`** | New Year Eve velvet crimson & golden lantern glow | Dark | `#3f060a` + `bg-tet.webp` *(rich canvas)* | `102deg, #5e090e → #991b1b → #b45309` | `#facc15` / `#450a0a` | `#fde047 → #f59e0b` |
| **`mid_autumn`** | *Honey Gold & Roasted Chestnut Brown* — warm wood, full moon & silk lanterns | Light | `#462310` + `bg-mid-autumn.webp` *(rich canvas)* | `106deg, #361c0e → #633419 → #92400e` | `#fcd34d` / `#3e2212` | `#fcd34d → #f59e0b` |
| **`mid_autumn`** | Warm dark chestnut night & honey full-moon glow | Dark | `#1c0f08` + `bg-mid-autumn.webp` *(rich canvas)* | `106deg, #28150a → #4e2a14 → #854d0e` | `#fcd34d` / `#28150a` | `#fcd34d → #f59e0b` |
| **`national_holiday`** | *Silk Cờ Đỏ Sao Vàng* — waving flag red `#DA251D`, Golden Star `#FFEC3D` & fireworks | Light | `#9c110d` + `bg-national-holiday.webp` *(rich canvas)* | `112deg, #8f0e0b → #b91c1c → #c81e18 → #8f0e0b` | `#ffec3d` / `#690a08` | `#ffec3d → #facc15` |
| **`national_holiday`** | Deep ceremonial silk flag crimson & luminous Golden Star | Dark | `#4d0808` + `bg-national-holiday.webp` *(rich canvas)* | `112deg, #680b08 → #a81813 → #c81e18 → #680b08` | `#fde047` / `#450707` | `#fde047 → #facc15` |

---

## 3. Bespoke Decorative Elements (Edge-Framed Inline SVG Craft)

Replace generic `rounded-full blur-2xl` orbs with intentional cultural vector motifs placed inside edge/margin slots (`pointer-events-none select-none`) at low opacity (`0.14–0.26`) so typography always sits over clean contrast.

### Cultural Motif Matrix

| Theme Key | Badge Emblem (`14–16px`) | Banner & Popup Art | Hero Ambient Backdrop (`FestivalHeroBackdrop`) |
| :--- | :--- | :--- | :--- |
| **`noel`** | 6-point snow crystal paired with holly berry & pine sparkle | Frosted pine branch + crimson baubles + golden bell & fairy stars | Subtle twilight readability dissolve over deep pine artwork (`opacity-[0.06..0.26]`) |
| **`tet`** | 5-petal *Hoa Mai* apricot blossom with crimson-gold stamen | Traditional *Hồi văn* corner fretwork + arching *Mai* branch + blossoms | Arching golden blossom silhouette & festive warm glow (`opacity-[0.14]`) |
| **`mid_autumn`** | Full/crescent moon paired with flowing cloud ribbon | Glowing full-moon halo + clouds + swaying honey-brown silk lanterns | Roasted amber full-moon halo + auspicious cloud waves (`opacity-[0.15]`) |
| **`national_holiday`** | Iconic 5-point Golden Star inside subtle ring | Silk Flag fold waves + bright 5-point Golden Star (`#FFEC3D`) | Waving **Silk Cờ Đỏ Sao Vàng** backdrop ribbon across Hero (`opacity-[0.14]`–`0.18`) |

### Inline SVG Hygiene Rules & Component Structure
- Mark all purely decorative `<svg>` artwork `aria-hidden="true" focusable="false"`.
- Keep combined SVG markup (`EventThemeArt.tsx`) compact (~13 KB TSX / `< 4 KB` gzipped).
- Expose focused primitives matching component slots:
  - `FestivalEmblem({ themeKey, className })` — badge & floating pill icon.
  - `FestivalBannerArt({ themeKey })` — right/left edge ornament framed cleanly so `375px` mobile banners never crowd headlines.
  - `FestivalPopupArt({ themeKey })` — backdrop artwork inside the popup header.
- `FestivalHeroBackdrop()` — low-opacity CSS-only Hero readability dissolve (`linear-gradient` without extra `<img>` tags) supplied cleanly via `EventThemeShell`.
  - `FestivalDividerMotif({ themeKey })` — `1px` gradient hairline divider flanking a tiny `12px` emblem above the popup brand signature.

---

## 4. High-Craft Canvas 2D Seasonal Particle Engine

Build ambient atmospheric motion via lazy-loaded (`ssr: false`) Canvas 2D using **pre-rendered offscreen sprite tiles** (`64×64` `HTMLCanvasElement` cached per motif and Light/Dark mode) rather than expensive per-frame `ctx.shadowBlur` or multi-arc DOM geometry.

### Sprite Atlas & Physics per Festival

| Theme Key | Offscreen Sprites (Light & Dark Variants) | Motion Physics | Count (`< 768px` / Desktop) |
| :--- | :--- | :--- | :--- |
| **`noel`** | `noel-bokeh` (luminous snow white), `noel-crystal` (bright 6-arm snow crystal), `noel-holly` (luminous evergreen leaf & crimson berry), `noel-glint` (champagne star) | Gentle downward fall (`vy > 0`), slow sine breeze sway, subtle berry drift & golden twinkle | `18` / `36` |
| **`tet`** | `tet-mai` (5-petal gold), `tet-dao` (5-petal blush pink), `tet-petal-mai`, `tet-petal-dao`, `tet-goldleaf`, `fw-*` firework sparks | Diagonal blossom drift + 2D petal flutter + upper-sky mini firework bursts (max 2 desktop / 1 mobile) | `14` / `26` |
| **`mid_autumn`** | `ma-lantern` (chestnut frame + honey core lantern), `ma-firefly` (warm honey orb), `ma-star` (antique-gold glint) | Slow upward rise (`vy < 0`) for sky lanterns, gentle lantern tilt, breathing firefly twinkle | `14` / `26` |
| **`national_holiday`** | `nh-star` (`#FFEC3D` 5-point star), `nh-ribbon-red` (`#DA251D`), `nh-ribbon-gold`, `nh-spark`, `fw-*` firework sparks | Celebratory float + 2D silk ribbon twist (`tilt`) + upper-sky gentle golden firework bursts | `14` / `26` |

### Mandatory Engine Invariants
1. **3-Plane Depth**: Assign `depth` (`0.55` to `1.15`) per particle to scale size, vertical speed, and opacity so foreground and background feel layered without obscuring page copy.
2. **Delta-Time & Frame Cap**: Normalize movement by `dt = Math.min((now - lastTime) / 1000, 0.1)` and throttle background decorative loops cleanly to **30fps** (`FRAME_INTERVAL_MS = 1000 / 30`) so battery and scrolling remain ultra-smooth.
3. **Responsive DPR Cap**: `const isMobile = width < 768; dpr = isMobile ? 1 : Math.min(window.devicePixelRatio || 1, 1.5);` and resize particle array cleanly without resetting active particles unnecessarily.
4. **Live Light/Dark Sync**: Use `MutationObserver` watching `document.documentElement` (`attributeFilter: ["class"]`) so switching Dark/Light flips offscreen sprites on the very next frame without resetting particle positions.
5. **Accessibility & Cleanup**: Listen to `document.visibilitychange` (pause when hidden) and `window.matchMedia("(prefers-reduced-motion: reduce)")` (`change` listener stops loop and clears canvas immediately); cancel `requestAnimationFrame` and detach all observers/listeners on unmount.

---

## 5. Festival Banner, Greeting Popup & Micro-Interaction Craft

### Banner Ergonomics (`EventThemeBanner.tsx`)
- **Compact & Diacritic-Safe**: Keep badge text `>= 12px` (`text-xs`), title `leading-[1.3] tracking-[-0.01em]`, description `max-w-[66ch] leading-[1.55]` (`--festival-banner-muted`), and `min-w-0` on text containers so Vietnamese accents (`Giáng Sinh Ấm Áp`, `Kỳ Nghỉ Lễ Rộn Ràng`) never clip or push the hero CTA off the `375px` first screen.
- **Touch Target & Sheen**: Banner CTA (`<Link>` internal / `<a rel="noopener noreferrer">` external via URL allowlist `#`, `/`, `https://`) must enforce `min-h-[44px]` (`px-4`), `.festival-cta-btn` GPU diagonal light sheen (`::after` animated via `transform: translateX()`), directional arrow nudge (`group-hover:translate-x-0.5`), and clear `focus-visible` ring.

### Greeting Popup & Floating Reopen Pill (`EventThemePopup.tsx`)
- **Flex-Column Viewport Fit**: Frame modal as `max-h-[90dvh] w-full max-w-[460px] flex flex-col overflow-hidden rounded-[26px]` with 3 distinct bands:
  1. `shrink-0` gradient editorial header (`<FestivalPopupArt />`, `text-xs` badge + `<FestivalEmblem />`, `clamp(1.2rem, 1.05rem + 0.7vw, 1.45rem)` heading with `pr-12` clearance, and `h-11 w-11` (`44×44px`) Close button).
  2. `min-h-0 flex-1 overflow-y-auto` body (optional Cloudinary `aspect-[16/9]` image with responsive `srcSet`, readable `15px` `leading-[1.65]` paragraphs, `<FestivalDividerMotif />`, and subdued brand signature).
  3. `shrink-0` footer (`--festival-popup-surface-soft`, `1px` top `--festival-popup-border`, `pb-[max(1rem,env(safe-area-inset-bottom))]`) holding full-flex `min-h-[44px]` primary CTA and `min-h-[44px]` secondary Close button.
- **Focus Management**: Capture `document.activeElement` before opening, move focus to the Close button on open, trap `Tab` / `Shift+Tab` inside the modal dialog, support `Escape` + backdrop dismissal, lock `document.body.style.overflow` while open, and restore previous focus cleanly on close.
- **Floating Reopen Pill Collision Guard**: When dismissed for the day (keyed by `themeKey + updatedAt + calendarDay`), position the `min-h-[44px]` reopen button at `bottom-[76px] left-3 sm:bottom-6 sm:left-6` on landing pages (and `bottom-4` on subpages) so it clears mobile sticky bottom CTA docks cleanly.

### Micro-Interactions & Reduced Motion CSS
- Use GPU-only transforms for seasonal motion:
  - `.festival-banner-enter`: `opacity 0 -> 1`, `translateY(-6px -> 0)` (`260ms var(--ease-out-expo)`).
  - `.festival-popup-backdrop-in` / `.festival-popup-card-in`: smooth fade + `translateY(12px) scale(0.97) -> 1`.
  - `.festival-lantern-sway`: `rotate(-2.4deg) <-> rotate(2.4deg)` around `top center` (`4.4s ease-in-out infinite`).
  - `.festival-star-twinkle`: `opacity: 0.45 <-> 0.95` (`2.8s ease-in-out infinite`).
  - `.festival-progress-bar`: applies `--festival-progress-gradient` onto sticky scroll indicators.
- Disable all entrance, sway, twinkle, and sheen pseudo-element motion inside `@media (prefers-reduced-motion: reduce)` while keeping interactive controls crisp.
