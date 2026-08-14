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
