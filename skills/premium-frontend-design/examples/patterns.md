# Premium Frontend Patterns (Do vs. Don't)

Focused side-by-side **Do vs. Don't** comparisons for React / Next.js + Tailwind CSS. For full token definitions, motion rules, and seasonal art direction, see [ui-patterns.md](../references/ui-patterns.md), [animation-guidelines.md](../references/animation-guidelines.md), and [festival-themes.md](../references/festival-themes.md).

---

## Pattern 1: Tokenized Light & Dark Surfaces (Stepped Luminance + Contrast)

### Don't: Hardcode colors or rely on heavy black shadows in Dark mode
```tsx
// Anti-pattern: clashes on Dark mode, weak micro-text (< 12px), arbitrary shadow bloat
<article className="rounded-xl bg-white text-black shadow-2xl border border-gray-200 p-4">
  <span className="text-gray-400 text-[10px]">FEATURED</span>
  <h3 className="text-lg font-bold">Hotpot Signature</h3>
</article>
```

### Do: Bind semantic tokens (`--card`, `--border`, `--muted`) & step Dark elevation
*(Token definitions live once in [ui-patterns.md](../references/ui-patterns.md).)*

```tsx
<article className="rounded-2xl border border-[var(--border)] bg-[var(--card)] p-6 text-[var(--text)] shadow-sm dark:shadow-none transition-colors duration-200">
  <p className="text-xs font-semibold uppercase tracking-[0.14em] text-[var(--muted)]">
    Món đặc trưng
  </p>
  <h3 className="mt-2 text-xl font-semibold leading-snug tracking-tight">
    Lẩu Gà Lá É Đà Lạt
  </h3>
</article>
```

---

## Pattern 2: Offer / Pricing Strip, Diacritics & Tabular Metrics

### Don't: Loud SaaS gradient, cramped padding & jittery numbers
```tsx
<section className="p-3 bg-gradient-to-r from-purple-600 to-pink-500 text-white overflow-hidden">
  <h2 className="text-xl font-bold leading-none uppercase">ƯU ĐÃI CUỐI TUẦN</h2>
  <p className="text-sm">Còn lại 03:45 phút giữ bàn với giá 299.000đ</p>
</section>
```

### Do: Tokenized surface, clipped-proof Vietnamese leading & `tabular-nums`
```tsx
<section className="rounded-2xl border border-[var(--border)] bg-[var(--bg-soft)] p-5 sm:p-6">
  <div className="flex flex-wrap items-baseline justify-between gap-4">
    <div className="min-w-0 space-y-1">
      <p className="text-xs font-semibold uppercase tracking-[0.12em] leading-[1.3] text-[var(--accent)]">
        Combo đặc biệt cuối tuần
      </p>
      <h2 className="text-xl font-bold leading-[1.25] tracking-[-0.015em] text-[var(--text)]">
        Lẩu Cá Tầm Đà Lạt cho 4 khách
      </h2>
    </div>
    <div className="shrink-0 text-right tabular-nums">
      <span className="text-2xl font-extrabold text-[var(--text)]">499.000₫</span>
      <p className="text-xs text-[var(--muted)]">Giữ bàn còn 03:45</p>
    </div>
  </div>
</section>
```

---

## Pattern 3: Tactile Micro-Interactions, Full States & Reduced Motion

### Don't: `transition-all`, missing focus ring, or tiny hit area
```tsx
<button onClick={onSubmit} className="bg-orange-500 text-white px-3 py-1 rounded hover:scale-110 transition-all">
  Gửi
</button>
```

### Do: GPU-composited motion, `>= 44px` hit target, clear states & A11y
*(Pair with `@media (prefers-reduced-motion: reduce)` from [animation-guidelines.md](../references/animation-guidelines.md).)*

```tsx
<button
  type="submit"
  disabled={isSubmitting}
  aria-busy={isSubmitting}
  className="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-[var(--accent)] px-5 py-2.5 text-sm font-semibold text-white transition-[transform,opacity,background-color] duration-150 ease-[cubic-bezier(0.22,1,0.36,1)] hover:opacity-95 active:scale-[0.98] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)] focus-visible:ring-offset-2 focus-visible:ring-offset-[var(--bg)] disabled:pointer-events-none disabled:opacity-55"
>
  {isSubmitting ? (
    <>
      <span className="h-4 w-4 animate-spin rounded-full border-2 border-white/40 border-t-white" aria-hidden="true" />
      <span>Đang xác nhận...</span>
    </>
  ) : (
    <span>Xác nhận đặt bàn</span>
  )}
</button>
```

---

## Pattern 4: Reuse Actual Repository `components/ui/*` Primitives

### Don't: Duplicate card/button markup or invent unexported compound subcomponents
```tsx
// Anti-pattern: re-inventing custom box styles per feature or importing CardHeader/Button asChild without checking exports
<div className="rounded-[18px] border border-orange-200 bg-white p-5 shadow-md">...</div>
```

### Do: Compose exported `Card`, `CardContent`, and `Button` cleanly
```tsx
import { Button } from '@/components/ui/button';
import { Card, CardContent } from '@/components/ui/card';

export function ReservationSummaryCard({ onConfirm }: { onConfirm: () => void }) {
  return (
    <Card className="min-w-0 rounded-2xl border-[var(--border)] bg-[var(--card)] text-[var(--text)]">
      <CardContent className="space-y-4 p-6">
        <div className="space-y-1">
          <h3 className="text-lg font-semibold leading-snug">Thông tin đặt bàn</h3>
          <p className="text-sm leading-relaxed text-[var(--muted)]">
            Kiểm tra lại khung giờ và số khách trước khi xác nhận.
          </p>
        </div>
        {/* domain fields */}
        <Button type="button" onClick={onConfirm} className="min-h-[44px] w-full">
          Xác nhận ngay
        </Button>
      </CardContent>
    </Card>
  );
}
```

---

## Pattern 5: Zero-Bloat Lazy Visual Effects (Edge/Cloudflare Friendly)

### Don't: Bundle heavy animation/3D libraries onto the SSR critical path
```tsx
// Anti-pattern: +80KB–200KB JS added for background particles
import Particles from 'heavy-particles-lib';
```

### Do: `next/dynamic` (`ssr: false`) + full Canvas engine invariants
*(See [animation-guidelines.md](../references/animation-guidelines.md) for DPR cap, `30fps` throttle, sprite cache, `visibilitychange` pause, and `prefers-reduced-motion` cleanup.)*

```tsx
'use client';

import dynamic from 'next/dynamic';

// Isolated browser chunk; 0 bytes added to SSR worker bundle
const AmbientParticles = dynamic(() => import('./AmbientParticles'), {
  ssr: false,
  loading: () => null,
});
```

---

## Pattern 6: Festival Theme Art Direction & Token Isolation

### Don't: Hardcode neon red/green overlays or heavy blurry blobs behind headlines
```tsx
// Anti-pattern: leaks onto normal pages, clashes in Dark mode, blurry text background
<section className="bg-gradient-to-r from-red-600 to-green-500 relative">
  <div className="absolute inset-0 bg-yellow-300/40 blur-3xl" />
  <span className="text-[10px]">MERRY XMAS</span>
</section>
```

### Do: Scope via `[data-festival]` semantic tokens, crisp badge sizing & edge-framed SVG
*(Full Light/Dark festival token tables & Canvas specs live in [festival-themes.md](../references/festival-themes.md).)*

```tsx
<section
  data-festival={activeKey}
  style={{
    background: 'var(--festival-banner-bg)',
    color: 'var(--festival-banner-text)',
    borderColor: 'var(--festival-banner-border)',
  }}
  className="festival-banner-enter relative overflow-hidden border-b px-3 py-3 sm:py-3.5"
>
  <div className="section-shell relative flex min-w-0 flex-wrap items-center justify-between gap-3">
    <span
      style={{
        backgroundColor: 'var(--festival-badge-bg)',
        color: 'var(--festival-badge-text)',
        borderColor: 'var(--festival-badge-border)',
      }}
      className="inline-flex items-center gap-1.5 rounded-full border px-3 py-1 text-xs font-bold"
    >
      {/* Inline SVG ornament (< 8KB total library) */}
      <span>Giáng Sinh An Lành</span>
    </span>
    <a
      href="#booking"
      style={{
        backgroundColor: 'var(--festival-cta-bg)',
        color: 'var(--festival-cta-text)',
      }}
      className="festival-cta-btn inline-flex min-h-[44px] items-center rounded-full px-4 text-xs font-bold focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/85"
    >
      Đặt bàn Giáng Sinh
    </a>
  </div>
</section>
```
