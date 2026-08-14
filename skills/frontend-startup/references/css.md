# CSS approach

## Tailwind v4

v4 is config-less by default — there is **no `tailwind.config.js`** unless you
need one, and no `content` globs to maintain. Theme lives in CSS.

Vite:

```bash
<pm> add tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import tailwindcss from '@tailwindcss/vite'
export default defineConfig({ plugins: [react(), tailwindcss()] })
```

Next.js (PostCSS, not the Vite plugin):

```bash
<pm> add tailwindcss @tailwindcss/postcss
```

```js
// postcss.config.mjs
export default { plugins: { '@tailwindcss/postcss': {} } }
```

Entry CSS, both cases — one line, no `@tailwind base/components/utilities`
(that was v3):

```css
@import "tailwindcss";
```

Theme tokens are declared with `@theme`, which also generates the matching
utilities:

```css
@theme {
  --color-brand-500: oklch(0.62 0.19 259);
  --font-sans: "Inter Variable", system-ui, sans-serif;
  --radius-card: 0.75rem;
}
```

`--color-brand-500` above yields `bg-brand-500`, `text-brand-500`, and friends
automatically. That naming convention is the whole mechanism — a token named
outside the known namespaces (`--color-*`, `--spacing-*`, `--font-*`,
`--radius-*`, …) produces a variable but no utility.

If a v3-style JS config is genuinely needed (a plugin that has no v4 port):

```css
@config "../tailwind.config.js";
```

## CSS Modules

Zero install in both Vite and Next.

```tsx
import styles from './Card.module.css'
<div className={styles.card} />
```

Pair with plain custom properties in a global stylesheet for tokens. Good when
the team dislikes utility soup; costs you the design-system enforcement Tailwind
gives for free.

## vanilla-extract

Type-safe, zero-runtime, styles authored in TS.

```bash
<pm> add @vanilla-extract/css
<pm> add -D @vanilla-extract/vite-plugin   # Vite
```

```ts
// vite.config.ts
import { vanillaExtractPlugin } from '@vanilla-extract/vite-plugin'
export default defineConfig({ plugins: [react(), vanillaExtractPlugin()] })
```

```ts
// card.css.ts
import { style, createTheme } from '@vanilla-extract/css'
export const card = style({ padding: 16, borderRadius: 12 })
```

Next.js needs `@vanilla-extract/next-plugin`, and it does not compose with
Turbopack cleanly — if the user picked Next + vanilla-extract, say so and
confirm before proceeding.

## Plain CSS

One `src/styles/global.css`, custom properties for tokens, `@layer` for cascade
order. Entirely reasonable for a small app. Still set up the token layer — see
`references/ui-theme.md` — because dark mode with no token layer is a rewrite.

## Cross-cutting

Whatever the choice, the generated project gets:

- a single entry stylesheet imported once, at the app root
- `box-sizing: border-box` and a `prefers-reduced-motion` block, both of which
  the animation setup depends on
- tokens defined in exactly one place, never duplicated per component
