# Premium UI Patterns (React / Next.js + Tailwind + CSS Tokens)

Production-ready patterns for layout architecture, typography, component engineering, responsive behavior, and Light/Dark token systems. Adapt CSS token names to match the target repository (`globals.css`, `tailwind.config.*`).

---

## 1. Premium Layout Architectures & Visual Cadence

Avoid stacking uniform 3-column icon-in-circle card grids. Alternate layout rhythm across sections so every viewport has clear hierarchy and one focal point.

### A. Editorial Split Hero (Clear Focal Point + Weight Separation)
```tsx
export function EditorialHero({ onPrimaryCta }: { onPrimaryCta: () => void }) {
  return (
    <section className="mx-auto grid max-w-6xl items-center gap-10 px-4 py-12 sm:px-6 lg:grid-cols-12 lg:gap-12 lg:py-20">
      <div className="min-w-0 space-y-6 lg:col-span-7">
        <span className="inline-flex items-center gap-2 rounded-full border border-[var(--border)] bg-[var(--card)] px-3.5 py-1.5 text-xs font-medium text-[var(--muted)]">
          <span className="h-2 w-2 rounded-full bg-[var(--accent)]" aria-hidden="true" />
          Đà Lạt • Mở cửa 10:00 – 22:30
        </span>

        <h1 className="max-w-[18ch] text-[clamp(2rem,1.35rem+2.6vw,3.5rem)] font-bold leading-[1.14] tracking-[-0.025em] text-[var(--text)]">
          Hương vị nồi lẩu ấm giữa sương chiều
        </h1>

        <p className="max-w-[60ch] text-base leading-[1.65] text-[var(--muted)] sm:text-lg">
          Nước dùng hầm 8 giờ cùng thảo mộc tươi. Đặt bàn trước chỉ trong{' '}
          <span className="font-semibold tabular-nums text-[var(--text)]">30 giây</span>.
        </p>

        {/* Primary CTA carries solid accent weight; secondary steps back cleanly */}
        <div className="flex flex-wrap items-center gap-3 pt-1">
          <button
            type="button"
            onClick={onPrimaryCta}
            className="inline-flex min-h-[44px] items-center justify-center rounded-xl bg-[var(--accent)] px-6 py-3 text-sm font-semibold text-white shadow-sm hover:opacity-95 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)] focus-visible:ring-offset-2 focus-visible:ring-offset-[var(--bg)]"
          >
            Đặt bàn ngay
          </button>
          <a
            href="#menu"
            className="inline-flex min-h-[44px] items-center justify-center rounded-xl border border-[var(--border)] bg-[var(--card)] px-5 py-3 text-sm font-medium text-[var(--text)] hover:bg-[var(--bg-soft)] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)]"
          >
            Xem thực đơn
          </a>
        </div>
      </div>

      {/* Asymmetric visual anchor (5 cols) */}
      <div className="min-w-0 lg:col-span-5">
        <div className="overflow-hidden rounded-3xl border border-[var(--border)] bg-[var(--card)] p-2 shadow-sm dark:shadow-none">
          <div className="aspect-[4/3] w-full overflow-hidden rounded-2xl bg-[var(--bg-soft)]">
            {/* Use next/image with explicit sizes and priority on LCP hero media */}
          </div>
        </div>
      </div>
    </section>
  );
}
```

### B. Asymmetric Bento Grid (Break Card Monotony)
- Pair one featured `lg:col-span-7` narrative card with supporting `lg:col-span-5` stat/highlight cards, or `md:grid-cols-6` (`col-span-4` + `col-span-2`).
- Keep card padding generous (`p-5 sm:p-6 lg:p-7`) and cap text per card to 1 eyebrow + 1 title + 1–2 concise lines.

### C. Sticky Split & Master-Detail (Forms & Booking Flows)
```tsx
<div className="mx-auto grid max-w-6xl items-start gap-8 px-4 py-10 sm:px-6 lg:grid-cols-12">
  <div className="min-w-0 space-y-6 lg:col-span-7">{/* Main form steps */}</div>
  <aside className="min-w-0 lg:sticky lg:top-24 lg:col-span-5">
    {/* Summary card stays visible on desktop without trapping scroll */}
  </aside>
</div>
```

### D. Admin / Dashboard Shell & Responsive Tables
- **KPI Strip**: `grid-cols-2 lg:grid-cols-4 gap-4`, numbers set in `tabular-nums`, trend deltas paired with clear text/arrow (not color alone).
- **Filter Toolbar**: Keep search + primary filter inline on desktop (`sm:flex-row`); below `640px` (`sm:`), collapse secondary filters inside a compact disclosure toggle so content starts above the fold.
- **Data Tables**: Below `md:`, render crisp stacked summary cards instead of squeezing 6+ narrow columns; on desktop, wrap wide tables in `overflow-x-auto` with sticky left identifier column when needed.

### E. Z-Index Layering Scale
Standardize stacking layers per feature/app to prevent overlapping banners, headers, and dialogs:
- `z-10`: Local sticky table/section subheaders
- `z-30`: Sticky site header & announcement bars (`scroll-margin-top` set on section anchors)
- `z-40`: Floating action pills, popovers, toasts
- `z-50`: Modal / drawer backdrops and dialogs (`[role="dialog"]`)

---

## 2. Typography System & Vietnamese Diacritic Craft

### Fluid Modular Type Scale
| Role | Size Formula / Utility | Line Height | Tracking | Weight | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display / Hero** | `clamp(2rem, 1.35rem + 2.6vw, 3.5rem)` | `1.10–1.18` | `-0.025em` | `700` | Single `<h1>` focal headline |
| **Section H2** | `clamp(1.5rem, 1.15rem + 1.4vw, 2.25rem)` | `1.18–1.25` | `-0.02em` | `700` | Major section titles |
| **Card H3** | `1.125rem–1.25rem` (`text-lg`/`text-xl`) | `1.30–1.38` | `-0.01em` | `600` | Card & modal titles |
| **Body** | `1rem` (`16px`) | `1.55–1.70` | `0` | `400–500` | Paragraphs (`max-w-[65ch]`) |
| **Input / Control** | `>= 1rem` (`16px`) on mobile, `>= 0.875rem` desktop | `1.4` | `0` | `400–500` | Prevents iOS Safari auto-zoom |
| **Meta / Badge** | `0.75rem–0.8125rem` (`>= 12px` floor) | `1.35` | `0.02em–0.12em` (if uppercase) | `500–600` | Eyebrows, timestamps, chips |

### `next/font/google` & Vietnamese Legibility Rules
```tsx
// app/layout.tsx — match the font CSS variable & weights configured in the target repository
import { Be_Vietnam_Pro } from 'next/font/google';

const beVietnamPro = Be_Vietnam_Pro({
  subsets: ['latin', 'vietnamese'],
  weight: ['400', '600', '700', '800'],
  variable: '--font-be-vietnam',
  display: 'swap',
});
```
- **Prevent Diacritic Clipping**: Never combine `leading-none` (`line-height: 1`) + `overflow-hidden` on uppercase Vietnamese headings (`ĐẶT BÀN NGAY`, `ƯU ĐÃI TẾT`), where dấu mũ (`Â`, `Ê`, `Ô`) + tone marks (`Ấ`, `Ở`, `Ụ`) extend above cap-height. Use `leading-[1.15]` or add `py-0.5`.
- **Tabular Data**: Always apply `tabular-nums` (`font-variant-numeric: tabular-nums`) on prices (`299.000₫`), countdown timers, booking counts, and dashboard columns.

---

## 3. Production Component Patterns (React / Next.js)

### A. Layered Cards & Primitive Reuse
Inspect `components/ui/*` first so you only import subcomponents and props that the repository actually exports (e.g. avoid assuming Radix `asChild` or `CardHeader`/`CardTitle` unless exported):

```tsx
import { Card, CardContent } from '@/components/ui/card';

export function BookingPausedBanner({
  message,
  hotline,
  resumeLabel,
}: {
  message: string;
  hotline: string;
  resumeLabel?: string | null;
}) {
  return (
    <Card
      role="status"
      aria-live="polite"
      className="min-w-0 rounded-2xl border-amber-500/35 bg-amber-500/10 dark:border-amber-400/30 dark:bg-amber-400/10"
    >
      <CardContent className="space-y-3 p-5">
        <div className="space-y-1">
          <h3 className="text-base font-semibold leading-snug text-[var(--text)]">
            Tạm ngưng nhận đơn trực tuyến
          </h3>
          <p className="text-sm leading-relaxed text-[var(--muted)]">{message}</p>
        </div>

        <div className="flex flex-wrap items-center justify-between gap-3 pt-1">
          {resumeLabel ? (
            <span className="text-xs font-medium tabular-nums text-[var(--muted)]">
              Dự kiến mở lại: {resumeLabel}
            </span>
          ) : null}
          <a
            href={`tel:${hotline.replace(/\s+/g, '')}`}
            className="inline-flex min-h-[44px] items-center justify-center rounded-xl border border-[var(--border)] bg-[var(--card)] px-4 py-2 text-sm font-semibold text-[var(--text)] transition-colors hover:bg-[var(--bg-soft)] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)]"
          >
            Gọi hỗ trợ: {hotline}
          </a>
        </div>
      </CardContent>
    </Card>
  );
}
```

### B. Forms, Validation, Tabs & Complete Interactive States
```tsx
interface FieldProps {
  id: string;
  label: string;
  value: string;
  onChange: (val: string) => void;
  error?: string;
  disabled?: boolean;
}

export function AccessibleTextField({ id, label, value, onChange, error, disabled }: FieldProps) {
  const errorId = `${id}-error`;
  return (
    <div className="min-w-0 space-y-1.5">
      <label htmlFor={id} className="block text-sm font-medium text-[var(--text)]">
        {label}
      </label>
      <input
        id={id}
        type="text"
        value={value}
        disabled={disabled}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
        onChange={(e) => onChange(e.target.value)}
        className="min-h-[44px] w-full rounded-xl border border-[var(--border)] bg-[var(--card)] px-4 py-2.5 text-base text-[var(--text)] placeholder:text-[var(--muted)]/75 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent-ring)] disabled:cursor-not-allowed disabled:opacity-55 sm:text-sm"
      />
      {error ? (
        <p id={errorId} role="alert" className="text-xs font-medium text-red-600 dark:text-red-400">
          {error}
        </p>
      ) : null}
    </div>
  );
}
```

### C. Accessible Modal / Bottom Sheet Pattern
- Trap/restore focus cleanly, bind `Escape` key dismissal, support backdrop click without closing when clicking inside dialog surface (`e.stopPropagation()`).
- Constrain height to `max-h-[90dvh]` with flex-column layout (`shrink-0` header, `min-h-0 flex-1 overflow-y-auto` body, `shrink-0 pb-[max(1rem,env(safe-area-inset-bottom))]` footer) so mobile keyboards or long content never trap the close/submit button off-screen.

### D. Geometry-Matched Skeletons & Actionable Empty States
- Match skeleton aspect ratios and row heights to loaded cards (`animate-pulse` disabled under `prefers-reduced-motion`) to keep `CLS = 0`.
- Every empty state includes: clear reason ("Chưa có đơn đặt bàn nào trong khung giờ này"), helpful guidance, and 1 action button ("Xóa bộ lọc" / "Tạo mới").

---

## 4. Responsive Engineering Blueprint

| Breakpoint | Target Devices | Structural Rules |
| :--- | :--- | :--- |
| `< 640px` (`default` / `375px`) | Phones | 1-column stack, full-width primary CTAs (`min-h-[44px]`), horizontally scrollable tab strips (`overflow-x-auto flex-nowrap snap-x`), collapsible secondary admin filters |
| `640px–767px` (`sm:`) | Large phones | 2-column compact KPIs/chips, inline form action pairs |
| `768px–1023px` (`md:`) | Tablets (`768×1024`) | 2-column cards, desktop tables or compact split panels |
| `1024px–1440px+` (`lg:`/`xl:`) | Laptops & Desktops | Editorial/sticky asymmetric splits, generous vertical rhythm (`py-16`–`py-24`), capped reading containers (`max-w-6xl`/`1240px`) |

**Zero-Overflow Rules**:
- Apply `min-w-0` on flex/grid children containing dynamic text, long emails, or URLs.
- Use `break-words` / `overflow-wrap: anywhere` for user-generated notes or links.
- Wrap horizontal scroll strips cleanly inside their own `overflow-x-auto` box rather than relying on `body { overflow-x: hidden }` (which breaks `position: sticky`).

---

## 5. Light & Dark Mode Token Architecture

### Stepped Luminance + Tinted Glass Tokens
```css
:root {
  --bg: #fdf8f3;               /* 60% warm neutral canvas */
  --bg-soft: #fff9f2;          /* subtle alternate band */
  --card: #ffffff;             /* elevated primary card */
  --card-elevated: #ffffff;    /* popovers / dropdowns */
  --text: #0f172a;             /* >= 15:1 on --card */
  --muted: #475569;            /* >= 7.0:1 on --card */
  --border: rgba(15, 23, 42, 0.10);
  --accent: #ea580c;
  --accent-ring: rgba(234, 88, 12, 0.36);
}

html.dark {
  --bg: #080c14;               /* deep slate base (never pure #000) */
  --bg-soft: #0d1322;          /* stepped band luminance */
  --card: #111827;             /* elevated card surface */
  --card-elevated: #182235;    /* popover / sticky bar elevation */
  --text: #f1f5f9;             /* >= 14:1 on --card */
  --muted: #94a3b8;            /* >= 5.5:1 on --card */
  --border: rgba(248, 250, 252, 0.12); /* crisp 1px edge instead of black shadows */
  --accent: #fb923c;           /* lifted orange for dark-surface readability */
  --accent-ring: rgba(251, 146, 60, 0.42);
}

.glass-surface {
  background: color-mix(in srgb, var(--card) 84%, transparent);
  backdrop-filter: blur(20px) saturate(1.4);
  -webkit-backdrop-filter: blur(20px) saturate(1.4);
  border: 1px solid var(--border);
}
```

### Dual-Theme Parity Checklist
1. **Light mode**: Separate layers with soft warm tint + light drop shadow (`0 8px 28px rgba(15, 23, 42, 0.05)`).
2. **Dark mode**: Drop heavy dark shadows (`dark:shadow-none`) and rely on stepped background luminance (`--bg` → `--bg-soft` → `--card` → `--card-elevated`) + `1px` crisp translucent borders.
3. **Accents & Status Badges**: Slightly lighten dark-mode text/border tones (`text-emerald-700 dark:text-emerald-300`, `border-emerald-500/25`) so badges maintain `>= 4.5:1` contrast on dark cards without neon glare.
