# Animation & Micro-Interaction Guidelines (React / Next.js)

Engineering standards for tactile, 60fps, accessible motion using native CSS, Web Platform APIs, and Canvas 2D—with **zero heavy animation libraries** (`framer-motion`, `gsap`, `lottie`, `three`) unless explicitly required.

---

## 1. Motion System Tokens & Timing Scale

Define standardized timing and easing curves in `globals.css` so motion feels cohesive rather than arbitrary:

```css
:root {
  --ease-out-expo: cubic-bezier(0.22, 1, 0.36, 1); /* snappy deceleration for UI entrances */
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);     /* balanced state/theme switches */
  --dur-fast: 150ms;   /* tactile press, hover color, focus ring */
  --dur-base: 240ms;   /* tabs, cards, dropdowns, modals */
  --dur-slow: 420ms;   /* hero/section scroll reveals */
}
```

- **Tactile controls** (`120–180ms`): Fast response so buttons and switches feel crisp, never sluggish.
- **Panel & overlay state** (`200–300ms`): Long enough to trace spatial origin, short enough not to block the user.
- **Reveal entrances** (`350–500ms`): Subtle `12–16px` vertical slide + `opacity` fade; never exceed `700ms` for interactive sections.

---

## 2. Micro-Interactions & Pointer-Safe Hover Craft

### A. Guard Hover Lift Against Sticky Touch States
On touch devices (`hover: none`), hover lift/transform can stick awkwardly after tapping. Wrap pointer-only lift effects cleanly:

```css
.card-interactive {
  transition:
    transform var(--dur-base) var(--ease-out-expo),
    border-color var(--dur-base) var(--ease-in-out),
    background-color var(--dur-base) var(--ease-in-out);
}

@media (hover: hover) and (pointer: fine) {
  .card-interactive:hover {
    transform: translateY(-2px);
    border-color: var(--accent);
  }
}

.btn-tactile {
  transition:
    transform var(--dur-fast) var(--ease-out-expo),
    opacity var(--dur-fast) var(--ease-in-out),
    background-color var(--dur-fast) var(--ease-in-out);
}

.btn-tactile:active:not(:disabled) {
  transform: scale(0.98);
}
```

### B. Directional Icon Nudge & Focus Clarity
```tsx
<button
  type="button"
  className="btn-tactile group inline-flex min-h-[44px] items-center gap-2 rounded-xl bg-[var(--accent)] px-5 py-2.5 text-sm font-semibold text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)] focus-visible:ring-offset-2 focus-visible:ring-offset-[var(--bg)]"
>
  <span>Tiếp tục</span>
  <span
    aria-hidden="true"
    className="transition-transform duration-150 ease-[cubic-bezier(0.22,1,0.36,1)] group-hover:translate-x-0.5"
  >
    &rarr;
  </span>
</button>
```

### C. GPU-Composited Skeleton Shimmer
Never animate `background-position` on large grids. Translate a pseudo-element across `transform: translateX()`:

```css
.skeleton-shimmer {
  position: relative;
  overflow: hidden;
  background: var(--bg-soft);
}

.skeleton-shimmer::after {
  content: "";
  position: absolute;
  inset: 0;
  transform: translateX(-100%);
  background: linear-gradient(
    90deg,
    transparent,
    color-mix(in srgb, var(--card) 75%, transparent),
    transparent
  );
  animation: shimmer-slide 1.4s var(--ease-in-out) infinite;
}

@keyframes shimmer-slide {
  100% {
    transform: translateX(100%);
  }
}
```

---

## 3. Zero-Dependency UI Transitions & Choreography

### A. Smooth Accordion / Expandable Panel (CSS Grid Trick)
Animate height cleanly from `0` to `auto` without measuring DOM `scrollHeight` in JavaScript:

```tsx
export function ExpandableDetails({
  open,
  children,
}: {
  open: boolean;
  children: React.ReactNode;
}) {
  return (
    <div
      className={`grid transition-[grid-template-rows,opacity] duration-300 ease-[cubic-bezier(0.22,1,0.36,1)] ${
        open ? 'grid-rows-[1fr] opacity-100' : 'grid-rows-[0fr] opacity-0'
      }`}
      aria-hidden={!open}
    >
      <div className="min-h-0 overflow-hidden">{children}</div>
    </div>
  );
}
```

### B. Bounded Staggered Entrances
Cap stagger delay (`min(..., 7)`) so item #20 in a list never waits over a second to appear:

```css
@keyframes fade-up-enter {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stagger-item {
  animation: fade-up-enter var(--dur-slow) var(--ease-out-expo) both;
  animation-delay: calc(min(var(--stagger-i, 0), 7) * 55ms);
}
```

```tsx
{items.map((item, idx) => (
  <li
    key={item.id}
    className="stagger-item"
    style={{ '--stagger-i': idx } as React.CSSProperties}
  >
    {item.label}
  </li>
))}
```

---

## 4. Scroll Effects (SSR-Safe & Main-Thread Friendly)

### A. Production `useRevealOnScroll` Hook (`IntersectionObserver`)
Keep SSR content visible by default for crawlers/no-JS, or start animation cleanly once mounted with immediate `prefers-reduced-motion` bailout:

```tsx
'use client';

import { useEffect, useRef, useState } from 'react';

export function useRevealOnScroll<T extends HTMLElement>() {
  const ref = useRef<T | null>(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const el = ref.current;
    if (!el) return;

    if (
      window.matchMedia('(prefers-reduced-motion: reduce)').matches ||
      typeof IntersectionObserver === 'undefined'
    ) {
      setVisible(true);
      return;
    }

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0]?.isIntersecting) {
          setVisible(true);
          observer.disconnect();
        }
      },
      { rootMargin: '0px 0px -8% 0px', threshold: 0.08 }
    );

    observer.observe(el);
    return () => observer.disconnect();
  }, []);

  return { ref, visible };
}
```

### B. Sticky Scroll-State Header Without Scroll Jank
Never run `setState` on raw `scroll` pixel updates. Guard with `passive: true`, a threshold boolean, and `requestAnimationFrame` throttling so React re-renders **only when crossing** the threshold (`false <-> true`):

```tsx
useEffect(() => {
  let rafId = 0;
  const onScroll = () => {
    if (rafId) return;
    rafId = window.requestAnimationFrame(() => {
      rafId = 0;
      const next = window.scrollY > 24;
      setScrolled((prev) => (prev === next ? prev : next));
    });
  };
  onScroll();
  window.addEventListener('scroll', onScroll, { passive: true });
  return () => {
    if (rafId) window.cancelAnimationFrame(rafId);
    window.removeEventListener('scroll', onScroll);
  };
}, []);
```

### C. Progressive CSS Scroll-Driven Animations
When subtle depth cues enhance storytelling, progressively layer CSS `animation-timeline: view()` inside `@supports` with `@media (prefers-reduced-motion: no-preference)` so older browsers gracefully show the static state with zero JS cost.

---

## 5. High-Performance Canvas 2D Effects (Edge / Cloudflare Friendly)

When implementing ambient seasonal effects, particle fields, or interactive backgrounds:

1. **Lazy Client-Only Loading**: Load via `next/dynamic(() => import('./CanvasLayer'), { ssr: false })` so SSR server workers pay `0` bytes and main hydration stays unblocked.
2. **Offscreen Sprite Caching**: Pre-render shapes/gradients/glows onto small offscreen `<canvas>` tiles once (or on theme change), then stamp with `ctx.drawImage(sprite, x, y)` per frame—avoid `ctx.shadowBlur` or rebuilding complex paths 60 times/second.
3. **Cap Device Pixel Ratio & Particle Count**: Clamp `const dpr = Math.min(window.devicePixelRatio || 1, 2)` and reduce density by `~45–55%` on viewports `< 768px`.
4. **Pause When Hidden**: Listen to `document.addEventListener('visibilitychange', ...)` and pause `requestAnimationFrame` whenever `document.hidden === true`.
5. **Live Light/Dark Theme Sync**: Observe `document.documentElement` class mutations (`attributeFilter: ['class']`) or read CSS custom properties via `getComputedStyle(document.documentElement)` to swap palette sprites seamlessly without resetting positions.
6. **Zero-Leak Cleanup**: Always cancel `requestAnimationFrame`, disconnect `MutationObserver` / `ResizeObserver`, and remove listeners on unmount.

> For multi-theme seasonal Canvas sprite atlases (Noel, Tết, Trung Thu, Lễ lớn VN) with depth layering and flutter physics, see [festival-themes.md](./festival-themes.md).

```tsx
'use client';

import { useEffect, useRef } from 'react';

const FRAME_INTERVAL_MS = 1000 / 30; // 30fps cap saves mobile battery while keeping gentle ambient drift smooth

export function AmbientCanvasLayer({ enabled }: { enabled: boolean }) {
  const canvasRef = useRef<HTMLCanvasElement | null>(null);

  useEffect(() => {
    if (!enabled || typeof window === 'undefined') return;
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    if (!ctx) return;

    const mq =
      typeof window.matchMedia === 'function'
        ? window.matchMedia('(prefers-reduced-motion: reduce)')
        : null;

    let rafId = 0;
    let lastTime = 0;
    let width = 0;
    let height = 0;
    let dpr = 1;
    let isDark = document.documentElement.classList.contains('dark');
    let isReduced = Boolean(mq?.matches);

    // Offscreen sprite cache rebuilt only when theme changes
    const sprite = document.createElement('canvas');
    const rebuildSprite = () => {
      sprite.width = 24;
      sprite.height = 24;
      const sctx = sprite.getContext('2d');
      if (!sctx) return;
      sctx.clearRect(0, 0, 24, 24);
      sctx.fillStyle = isDark ? 'rgba(251, 146, 60, 0.38)' : 'rgba(234, 88, 12, 0.24)';
      sctx.beginPath();
      sctx.arc(12, 12, 6, 0, Math.PI * 2);
      sctx.fill();
    };

    const particles: Array<{ x: number; y: number; vy: number }> = [];

    const resize = () => {
      const w = window.innerWidth;
      const h = window.innerHeight;
      const isMobile = w < 768;
      dpr = isMobile ? 1 : Math.min(window.devicePixelRatio || 1, 1.5);
      width = w;
      height = h;
      canvas.width = Math.round(w * dpr);
      canvas.height = Math.round(h * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      const target = isMobile ? 14 : 28;
      while (particles.length < target) {
        const i = particles.length;
        particles.push({
          x: ((i * 97) % 100) * 0.01 * w,
          y: ((i * 53) % 100) * 0.01 * h,
          vy: 18 + (i % 5) * 6,
        });
      }
      if (particles.length > target) particles.length = target;
    };

    const stopLoop = () => {
      if (rafId) {
        window.cancelAnimationFrame(rafId);
        rafId = 0;
      }
    };

    const clearCanvas = () => {
      ctx.setTransform(1, 0, 0, 1, 0, 0);
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    };

    const tick = (now: number) => {
      if (isReduced || document.hidden) {
        rafId = 0;
        return;
      }
      if (lastTime && now - lastTime < FRAME_INTERVAL_MS) {
        rafId = window.requestAnimationFrame(tick);
        return;
      }
      const dt = lastTime ? Math.min((now - lastTime) / 1000, 0.1) : 1 / 30;
      lastTime = now;

      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, width, height);
      for (const p of particles) {
        p.y += p.vy * dt;
        if (p.y > height + 16) p.y = -16;
        ctx.drawImage(sprite, p.x, p.y);
      }
      rafId = window.requestAnimationFrame(tick);
    };

    const start = () => {
      if (!isReduced && !document.hidden && !rafId) {
        lastTime = 0;
        rafId = window.requestAnimationFrame(tick);
      }
    };

    const onVisibility = () => {
      if (document.hidden) stopLoop();
      else start();
    };

    const onReducedChange = () => {
      isReduced = Boolean(mq?.matches);
      if (isReduced) {
        stopLoop();
        clearCanvas();
      } else {
        start();
      }
    };

    const themeObserver = new MutationObserver(() => {
      const nextDark = document.documentElement.classList.contains('dark');
      if (nextDark !== isDark) {
        isDark = nextDark;
        rebuildSprite();
      }
    });

    rebuildSprite();
    resize();
    start();

    themeObserver.observe(document.documentElement, {
      attributes: true,
      attributeFilter: ['class'],
    });
    window.addEventListener('resize', resize, { passive: true });
    document.addEventListener('visibilitychange', onVisibility);
    mq?.addEventListener('change', onReducedChange);

    return () => {
      stopLoop();
      themeObserver.disconnect();
      window.removeEventListener('resize', resize);
      document.removeEventListener('visibilitychange', onVisibility);
      mq?.removeEventListener('change', onReducedChange);
    };
  }, [enabled]);

  if (!enabled) return null;
  return (
    <canvas
      ref={canvasRef}
      aria-hidden="true"
      className="pointer-events-none fixed inset-0 z-10 h-full w-full"
    />
  );
}
```

---

## 6. Performance Budget & Compositor Rules

| Allowed (Compositor Thread) | Avoid Animating (Layout / Paint Thrash) |
| :--- | :--- |
| `transform` (`translate3d`, `scale`, `rotate`) | `width`, `height`, `padding`, `margin` |
| `opacity` | `top`, `left`, `right`, `bottom` |
| `clip-path` (small overlays) | Continuous `box-shadow` spread/blur on lists |
| Canvas `ctx.drawImage` from sprite cache | Per-frame `ctx.shadowBlur` / DOM read-write loops |

- **Scoped `will-change`**: Never apply `will-change: transform` globally across many cards (wastes GPU VRAM). Use only transiently on an actively dragged/scrubbed element.

---

## 7. Accessibility & Vestibular Safety

Always honor user motion preferences in both CSS and JS:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

```tsx
'use client';

import { useEffect, useState } from 'react';

// Reusable hook for disabling JS-driven motion (timers, scroll reveals, canvas loops)
export function usePrefersReducedMotion(): boolean {
  const [reduced, setReduced] = useState(false);

  useEffect(() => {
    if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') return;
    const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
    const update = () => setReduced(mq.matches);
    update();
    mq.addEventListener('change', update);
    return () => mq.removeEventListener('change', update);
  }, []);

  return reduced;
}
```

- Replace spatial motion (sliding/zooming/parallax) with instant or subtle opacity crossfades under reduced motion—**keep** critical feedback intact (focus indicators, form error states, loading text/aria-busy).
- Never exceed `3` flashes per second, and never auto-play distracting persistent ambient effects inside reading-heavy admin forms.
