# Visual Review & Refine Protocol

Mandatory verification routine for **Stage 3 (Visual Review)** and **Stage 4 (Refine)** of `premium-frontend-design`. Combines visual screenshot evidence, quantitative aesthetic scoring, live FPS profiling, DOM/accessibility audits, bundle budget verification, and regression testing.

---

## 1. Viewport, Theme & Before/After Screenshot Matrix

Inspect **every** modified route, interactive state, and active festival theme (`none`, `noel`, `tet`, `mid_autumn`, `national_holiday` when applicable) across all 4 core combinations:

| Pass | Viewport | Dimensions | Theme | Key Checks |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Desktop | `1440×900` | Light | Above-the-fold focal hierarchy, spacing rhythm, banner proportion, CTA contrast, hover states |
| 2 | Desktop | `1440×900` | Dark | Stepped card luminance, `1px` translucent borders, popup surface separation, SVG/Canvas legibility |
| 3 | Mobile | `375×812` | Light | `docOverflow === 0`, `>= 44px` touch targets, sticky header + banner compactness, no floating pill clash |
| 4 | Mobile | `375×812` | Dark | Modal fit within `90dvh`, reachable footer CTAs, input/contrast parity, dark Canvas visibility |

> Also spot-check Tablet (`768×1024`) when multi-column splits or nav strips transition between mobile and desktop.

### Before / After Screenshot Comparison Protocol
1. **Capture Before Baseline**: Before writing CSS/TSX changes, screenshot key routes & themes (`<route>-<theme>-<viewport>-<mode>-before.png`) inside your scratch/artifact folder.
2. **Capture After Verification**: After completing implementation and any Stage 4 refinements, capture matching `<route>-<theme>-<viewport>-<mode>-after.png` views at identical viewports and scroll offsets.
3. **Side-by-Side Diff Summary**: Record tangible visual gains and confirm zero regressions in contrast, alignment, banner height, popup clipping, or floating-button collisions.

---

## 2. Quantitative Aesthetic Scoring Rubric (Ship Gate)

Score every inspected route/theme objectively from **1 to 5** across 5 criteria before clearing Stage 3:

| Criterion | 1–2 (Reject -> Refine) | 3 (Acceptable Baseline) | 4–5 (Premium Standard) |
| :--- | :--- | :--- | :--- |
| **1. Visual Distinctiveness & Brand Cohesion** | Generic neon gradients, clichéd AI cards, or seasonal styling erases host brand | Clean layout, legible theme, minor visual overlap between distinct themes | Intentional art direction per mode/festival; brand identity & culinary warmth stay unmistakable |
| **2. Typography, Hierarchy & VN Diacritics** | Clipped accents (`Ẩ`/`Ổ`), `< 12px` micro-text, competing weights, crowded measure | Clear `h1 > h2 > p`, readable text, acceptable wrapping | Crisp `clamp()` hierarchy, one obvious focal point, clean `60–75ch` flow, `tabular-nums`, zero clipped diacritics |
| **3. Color Harmony, Contrast & Light/Dark Parity** | Muted text `< 4.5:1`, invisible dark borders, muddy glass, harsh `#000`/`#fff` | Meets WCAG AA on main text; slight glare or dark inconsistency | Balanced `60-30-10` ratio, crisp stepped Dark luminance + `1px` borders, `>= 4.5:1` body & `>= 7:1` CTAs in both modes |
| **4. Layout Rhythm & Mobile Ergonomics** | `scrollWidth > innerWidth`, `< 44px` controls, floating pills overlapping sticky CTA | Zero overflow; adequate spacing on desktop and mobile | Balanced alternating cadence, clean `4/8px` grouping, generous breathing room, flawless `375px` stack & clearance |
| **5. Motion Craft & Atmospheric Restraint** | Janky layout animation, distracting dense particles, broken reduced-motion | Smooth CSS transitions; basic Canvas particles | Snappy GPU feedback (`150–300ms`), bespoke Canvas sprites, seamless live Light/Dark switch, quiet under reduced motion |

**Strict Ship Gate**: Mean score **`>= 4.0 / 5`** AND **zero individual criteria `< 4`**. Any criterion scoring `<= 3` forces an entry into **Stage 4 (Refine)** and a re-screenshot of the repaired state.

---

## 3. Live Browser Audit Scripts (`browser` Subagent)

Start or verify the local dev/preview server, clear stale dismiss keys (`localStorage`) when inspecting first-load popups, and run all 3 audit scripts in the browser evaluation pass on Desktop (`1440×900`) and Mobile (`375×812`).

### Script 1: DOM Layout, Touch Targets, Micro-Text & Overlay Collision Audit
```js
(() => {
  const docOverflow = document.documentElement.scrollWidth - window.innerWidth;
  const brokenImages = [...document.querySelectorAll('img')]
    .filter((img) => img.complete && img.naturalWidth === 0)
    .map((img) => img.getAttribute('src') || img.alt || 'unnamed-img');

  const isVisible = (el) => {
    const s = window.getComputedStyle(el);
    if (s.display === 'none' || s.visibility === 'hidden' || parseFloat(s.opacity) === 0) return false;
    const r = el.getBoundingClientRect();
    return r.width > 0 && r.height > 0;
  };

  // Distinguish standalone controls (buttons, tabs, inputs, pill links) from inline paragraph prose links
  const standaloneTargets = [...document.querySelectorAll('button, input, select, textarea, [role="button"], [role="tab"], a')]
    .filter((el) => {
      if (!isVisible(el)) return false;
      if (el.tagName === 'A' && el.closest('p, li') && window.getComputedStyle(el).display === 'inline') return false;
      const r = el.getBoundingClientRect();
      return r.width < 44 || r.height < 44;
    })
    .slice(0, 15)
    .map((el) => ({
      tag: el.tagName.toLowerCase(),
      text: (el.textContent || el.getAttribute('aria-label') || '').trim().slice(0, 40),
      w: Math.round(el.getBoundingClientRect().width),
      h: Math.round(el.getBoundingClientRect().height),
    }));

  const microText = [...document.querySelectorAll('p, span, a, button, label, li, td, th')]
    .filter((el) => isVisible(el) && el.textContent?.trim() && parseFloat(window.getComputedStyle(el).fontSize) < 12)
    .slice(0, 10)
    .map((el) => ({ text: el.textContent.trim().slice(0, 35), px: window.getComputedStyle(el).fontSize }));

  // Check overlapping fixed elements (e.g., floating reopen pill vs mobile bottom CTA dock)
  const fixedRects = [...document.querySelectorAll('*')]
    .filter((el) => {
      const s = window.getComputedStyle(el);
      return s.position === 'fixed' && isVisible(el) && el.getBoundingClientRect().width < window.innerWidth * 0.95;
    })
    .map((el) => ({
      label: (el.getAttribute('aria-label') || el.textContent || el.tagName).trim().slice(0, 30),
      r: el.getBoundingClientRect(),
    }));

  const fixedOverlaps = [];
  for (let i = 0; i < fixedRects.length; i++) {
    for (let j = i + 1; j < fixedRects.length; j++) {
      const a = fixedRects[i].r, b = fixedRects[j].r;
      if (a.left < b.right && a.right > b.left && a.top < b.bottom && a.bottom > b.top) {
        fixedOverlaps.push([fixedRects[i].label, fixedRects[j].label]);
      }
    }
  }

  return {
    viewport: `${window.innerWidth}x${window.innerHeight}`,
    docOverflow,
    brokenImagesCount: brokenImages.length,
    brokenImages,
    standaloneSmallTargets: standaloneTargets,
    microText,
    fixedOverlaps,
  };
})()
```

### Script 2: Live FPS & Main-Thread Long-Task Check (2-Second Sample)
Run during active scrolling/animation (and with Canvas particles visible) to verify smooth frame pacing:
```js
(async () => {
  const longTasks = [];
  let obs;
  if (typeof PerformanceObserver !== 'undefined' && PerformanceObserver.supportedEntryTypes?.includes('longtask')) {
    obs = new PerformanceObserver((list) => {
      for (const e of list.getEntries()) {
        if (e.duration > 50) longTasks.push(Math.round(e.duration));
      }
    });
    obs.observe({ entryTypes: ['longtask'] });
  }

  const deltas = [];
  let prev = performance.now();
  const start = prev;
  await new Promise((resolve) => {
    const step = (now) => {
      deltas.push(now - prev);
      prev = now;
      if (now - start >= 2000) resolve();
      else requestAnimationFrame(step);
    };
    requestAnimationFrame(step);
  });
  obs?.disconnect();

  const valid = deltas.slice(1).filter((d) => d > 0);
  const avgDelta = valid.reduce((a, b) => a + b, 0) / Math.max(valid.length, 1);
  const maxDelta = Math.max(...valid, 0);
  return {
    frameCount: valid.length,
    avgFps: Math.round(1000 / Math.max(avgDelta, 1)),
    worstFrameFps: Math.round(1000 / Math.max(maxDelta, 1)),
    longTasksOver50ms: longTasks,
  };
})()
```
- **Pass Criteria**: Display `requestAnimationFrame` cadence `avgFps >= 55` (browser display loop runs at 60Hz+ while intentionally 30fps-capped internal Canvas timers skip paint ticks cleanly), zero `longTasksOver50ms` exceeding `100ms`, and smooth visual particle glide without stutter.

### Script 3: Accessibility & Modal Semantics Check
```js
(() => {
  const h1Count = document.querySelectorAll('h1').length;
  const missingLandmarks = ['header', 'main', 'footer'].filter((tag) => !document.querySelector(tag));
  const unlabeledIconButtons = [...document.querySelectorAll('button')]
    .filter((btn) => !btn.textContent?.trim() && !btn.getAttribute('aria-label') && !btn.getAttribute('aria-labelledby'))
    .map((btn) => btn.className.slice(0, 40));
  const activeDialogs = [...document.querySelectorAll('[role="dialog"]')].map((d) => ({
    ariaModal: d.getAttribute('aria-modal'),
    hasLabel: Boolean(d.getAttribute('aria-labelledby') || d.getAttribute('aria-label')),
    activeElementInside: d.contains(document.activeElement),
  }));
  const canvasAriaHidden = [...document.querySelectorAll('canvas')].every(
    (c) => c.getAttribute('aria-hidden') === 'true' || Boolean(c.closest('[aria-hidden="true"]')),
  );
  return { h1Count, missingLandmarks, unlabeledIconButtons, activeDialogs, canvasAriaHidden };
})()
```

---

## 4. Bundle Size & Regression Verification Gates

### Bundle Budget Gate (Next.js & Cloudflare Workers)
1. Measure production build output (`npm.cmd run build`, plus `npm.cmd run cf:build` on OpenNext/Cloudflare repos) before and after changes.
2. Confirm:
   - Lazy-loaded effects (`ssr: false`) live in async browser chunks and add **`0` bytes** to SSR server worker critical path.
   - OpenNext Worker total gzipped size stays comfortably below the platform ceiling (e.g., `< 3.00 MiB` on Cloudflare Workers Free) with minimal delta (`<= +25 KB` unless justified by user-requested assets).
   - Zero unrequested npm dependencies added to `package.json`.

### End-to-End Regression Checklist
Verify in the live browser + network panel:
1. **`themeKey = "none"` Parity**: With seasonal themes disabled, landing page matches pre-change baseline with zero stray CSS overrides or Canvas nodes.
2. **Multi-Route Parity**: Spot-check SEO subpages (e.g., `/thuc-don`) to verify relative anchor rewriting (`#booking` → `/#booking`) and compact header/banner spacing.
3. **Operational Isolation**: Confirm `/admin` and `/order` load cleanly with zero decorative Canvas particles or promotional popups injected.
4. **Live Theme & Reduced-Motion Reactivity**: Toggle Light <-> Dark without reloading (verify instant token/sprite update) and emulate `prefers-reduced-motion: reduce` (verify entrance animations & particle loops stop cleanly).
5. **Runtime Hygiene**: Zero uncaught console errors, zero hydration mismatch warnings, and zero failed HTTP requests.

---

## 5. Refine Loop (Stage 4)

1. Log every visual, scoring (`<= 3`), DOM, FPS, A11y, bundle, or regression defect explicitly:
   `[Viewport / Theme / Mode] Location — Symptom -> Root Cause -> Fix`.
2. Fix root causes cleanly in tokens/components/Canvas (never patch alignment issues with arbitrary negative margins or `!important` hacks).
3. Re-capture **After** screenshots and re-run the failing audit script(s) until Aesthetic Mean `>= 4.0/5` (all criteria `>= 4`), zero defects remain, and all builds/tests pass.

---

## 6. Honest Fallback Rule (When No Live Browser/Server Is Available)

If a headless browser tool is unavailable or a local server cannot be started in the current environment:
- **DO NOT** claim or imply that desktop/mobile screenshots, visual rendering, or live FPS checks passed.
- Explicitly report: `Visual Review: UNVERIFIED (reason: <exact blocker>)`.
- Complete all available static & build checks (`typecheck`, unit tests, production build/bundle delta, token contrast verification, responsive JSX audit) and label each clearly.
