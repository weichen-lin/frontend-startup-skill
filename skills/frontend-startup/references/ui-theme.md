# Component library + theming

## shadcn/ui (requires Tailwind)

Not a dependency — a generator that copies component source into your repo. You
own and edit the files afterwards.

```bash
npx shadcn@latest init
npx shadcn@latest add button dialog input
```

`init` asks about base colour and CSS location; it detects Next vs Vite. For Vite
it needs the `@/*` path alias already working — set that up first
(`references/spa-vite.md`) or init fails with a confusing resolve error.

It writes `components.json`, `src/lib/utils.ts` (the `cn()` helper), and the
token block in your entry CSS.

## Base UI

Unstyled, accessible primitives from the MUI + Radix maintainers — the
successor line to Radix's primitives, one package rather than one per component.

Not Uber's Base Web (`baseui` on npm), which is a styled library with its own
Styletron runtime. If the user meant that one, confirm before installing.

```bash
<pm> add @base-ui-components/react
```

```tsx
import { Dialog } from '@base-ui-components/react/dialog'

<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Backdrop className="fixed inset-0 bg-black/50" />
    <Dialog.Popup className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2">
      <Dialog.Title>Title</Dialog.Title>
      <Dialog.Close>Close</Dialog.Close>
    </Dialog.Popup>
  </Dialog.Portal>
</Dialog.Root>
```

Two things that differ from Radix and trip people up:

- Import per-component from a subpath (`/dialog`, `/menu`), not from the package
  root — the root barrel is not the supported entry.
- Styling hooks are `data-*` attributes on the parts (`data-open`,
  `data-closed`, `data-side`). Target those instead of trying to drive state
  from React, and exit animations work without `AnimatePresence`.

Pair it with the token layer below and, if Tailwind was chosen, a `cn()` helper.
`'use client'` is required on any file using these in Next.js.

## Radix primitives only

Unstyled, accessible behaviour — focus traps, ARIA wiring, keyboard nav — with
your own styles on top. Pick this when the design is bespoke enough that shadcn's
defaults would all be overwritten anyway.

```bash
<pm> add @radix-ui/react-dialog @radix-ui/react-dropdown-menu
```

Install per-primitive, not a monolith.

## Headless / hand-rolled

No library. Then the token layer below is the entire design system, and every
interactive component must be built with real keyboard and ARIA support. Say out
loud that this is the most work — it is chosen deliberately, not by default.

## Styling unstyled primitives

Base UI, Radix, and the headless path all hand you behaviour with no styles. That
leaves an unanswered question — *how does a styled component get written here* —
and if it stays unanswered every component ends up a different shape. Pick one
convention and scaffold one worked example of it.

shadcn skips this: its generated files already use CVA + `cn()`, so the
convention arrives with the components.

### The `cn()` helper — needed by all three options

```bash
<pm> add clsx tailwind-merge
```

```ts
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

`twMerge` is the part that matters: it makes a caller's `className="px-8"` beat
the component's own `px-4` instead of both landing in the class list and letting
source order decide. Without it, overrides fail unpredictably.

### Option A — CVA + `cn()` wrapper

The default. Explicit variant maps, widely recognised.

```bash
<pm> add class-variance-authority
```

```tsx
// src/components/ui/button.tsx
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@/lib/utils'

const button = cva(
  'inline-flex items-center justify-center rounded-card font-medium transition-colors ' +
  'focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent ' +
  'disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        solid: 'bg-accent text-surface hover:bg-accent/90',
        outline: 'border border-border text-fg hover:bg-surface-muted',
        ghost: 'text-fg hover:bg-surface-muted',
      },
      size: { sm: 'h-8 px-3 text-sm', md: 'h-10 px-4', lg: 'h-12 px-6 text-lg' },
    },
    defaultVariants: { variant: 'solid', size: 'md' },
  },
)

type ButtonProps = React.ComponentProps<'button'> & VariantProps<typeof button>

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return <button className={cn(button({ variant, size }), className)} {...props} />
}
```

Three rules that make this hold up:

- Variants reference **semantic tokens** (`bg-accent`, `text-fg`), never literal
  colours. Otherwise dark mode has to be re-solved per component.
- `className` is destructured and passed to `cn()` **last**, so callers can
  override. Spreading `...props` without pulling `className` out silently drops it.
- Focus-visible styling lives in the base string, not a variant. Every variant
  needs it, and a variant that forgets it ships an inaccessible component.

### Option B — tailwind-variants

Same idea, with slots for multi-part components — which is the reason to prefer
it, since Base UI components *are* multi-part (`Root` / `Trigger` / `Popup`).

```bash
<pm> add tailwind-variants
```

```tsx
import { tv } from 'tailwind-variants'

const dialog = tv({
  slots: {
    backdrop: 'fixed inset-0 bg-black/50 transition-opacity data-[closed]:opacity-0',
    popup: 'fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-card ' +
           'bg-surface p-6 text-fg shadow-lg',
    title: 'text-lg font-semibold',
  },
  variants: { size: { sm: { popup: 'w-80' }, md: { popup: 'w-[32rem]' } } },
  defaultVariants: { size: 'md' },
})

const { backdrop, popup, title } = dialog({ size: 'sm' })
```

`tv` includes `tailwind-merge` internally, so `cn()` is only needed for one-off
class joins.

### Option C — plain `className` passthrough

No variant library. Components accept `className` and merge with `cn()`; callers
compose utilities at the call site.

```tsx
export function Card({ className, ...props }: React.ComponentProps<'div'>) {
  return <div className={cn('rounded-card border border-border bg-surface p-4', className)} {...props} />
}
```

Honest for a small app, and the least machinery. It stops scaling once a
component has more than about two visual states — at that point the variant
logic moves into caller-side ternaries, which is exactly what A and B exist to
prevent. Say this when offering it.

### Styling Base UI state — the part that is not obvious

Base UI exposes state as `data-*` attributes on the parts, so state styling is
CSS, not React. Target it with Tailwind's arbitrary-variant syntax:

```tsx
<Dialog.Popup className="transition-opacity data-[closed]:opacity-0 data-[open]:opacity-100" />
<Menu.Item className="data-[highlighted]:bg-surface-muted" />
<Popover.Positioner className="data-[side=top]:mb-2 data-[side=bottom]:mt-2" />
```

Because exit state is an attribute rather than an unmount, close animations work
with plain CSS transitions — no `AnimatePresence` needed for these. Reach for
Motion only when a primitive is *not* driving the transition.

### File layout, whichever option was chosen

```
src/
  lib/utils.ts          cn()
  components/ui/        one file per primitive wrapper — button.tsx, dialog.tsx
  components/           app-level composites built from ui/
```

Keep `components/ui/` as the only place raw primitives are imported. When an app
component imports `@base-ui-components/react` directly, the convention has been
bypassed and the styling drifts.

## Token layer — all three paths get this

Semantic names, not literal ones. `--color-surface`, never `--color-gray-100`,
because the whole point is that the value changes per theme and the name does
not.

Tailwind v4:

```css
@import "tailwindcss";

@theme {
  --color-surface: oklch(1 0 0);
  --color-surface-muted: oklch(0.97 0.005 260);
  --color-fg: oklch(0.21 0.02 260);
  --color-fg-muted: oklch(0.55 0.02 260);
  --color-border: oklch(0.92 0.008 260);
  --color-accent: oklch(0.62 0.19 259);
  --radius-card: 0.75rem;
}
```

Dark mode via a `data-theme` attribute plus the system default. Three blocks,
because there are three states — explicit light, explicit dark, and unset:

```css
:root:not([data-theme="light"]) {
  @media (prefers-color-scheme: dark) {
    --color-surface: oklch(0.19 0.015 260);
    --color-fg: oklch(0.96 0.005 260);
    /* … every token redefined, none introduced here for the first time */
  }
}

:root[data-theme="dark"] {
  --color-surface: oklch(0.19 0.015 260);
  --color-fg: oklch(0.96 0.005 260);
}
```

The rule that prevents the classic bug: **every token gets its light value on
bare `:root`**. A token defined only inside a media query or only inside
`[data-theme="dark"]` is undefined in one of the three states, and the component
using it renders unstyled.

Non-Tailwind CSS is the same shape with plain custom properties on `:root` —
drop the `@theme` wrapper, and reference them as `var(--color-surface)`.

## Theme toggle

Next.js — use `next-themes`, which handles the flash-of-wrong-theme via a
pre-hydration script:

```bash
<pm> add next-themes
```

```tsx
// src/components/providers.tsx
'use client'
import { ThemeProvider } from 'next-themes'
export function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider attribute="data-theme" enableSystem>{children}</ThemeProvider>
}
```

Vite SPA — a small hook plus a blocking inline script in `index.html`. The script
must be inline and in `<head>`, or the page paints light before the toggle runs:

```html
<script>
  const t = localStorage.getItem('theme')
  if (t) document.documentElement.dataset.theme = t
</script>
```

Ship the toggle wired to a real control, not a TODO. An unreachable theme is
untested.
