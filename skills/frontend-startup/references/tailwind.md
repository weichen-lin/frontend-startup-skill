# Tailwind CSS v4

v4 is config-less — there is **no `tailwind.config.js`** and no `content` globs.
Theme lives in CSS. Old tutorials showing `@tailwind base; @tailwind components;`
are v3 and wrong here.

## Install

```bash
pnpm add tailwindcss @tailwindcss/vite
```

## Wire the plugin

Add `tailwindcss()` to `plugins` in `vite.config.ts` — after `react()`, as shown
in the final file in `references/vite-plus.md`:

```ts
import tailwindcss from '@tailwindcss/vite';

// in the defineConfig() object in vite.config.ts:
plugins: lazyPlugins(() => [react(), tailwindcss()]),   // tanstackRouter() goes in front in step 3
```

Use the Vite plugin, not `@tailwindcss/postcss`. The PostCSS route is for
bundlers without a native plugin and adds a config file for nothing.

## Entry stylesheet

The template's entry CSS is `src/index.css`, imported once from `src/main.tsx`.
Replace its whole content:

```css
@import "tailwindcss";

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

- Delete `src/App.css` and its import — template demo styles fight the token
  layer that step 4 writes.
- The reduced-motion block is not optional. shadcn components animate with CSS
  (enter/exit keyframes) whether or not Motion is installed, so this baseline
  belongs here, not in the animation step.
- Do not hand-write theme tokens yet. `shadcn init` (step 4) writes the token
  block into this file; tokens written now get duplicated or clobbered.

## Tokens, once shadcn has written them

`@theme` declarations generate utilities by namespace: `--color-brand` yields
`bg-brand`, `text-brand`, and so on. A variable outside the known namespaces
(`--color-*`, `--spacing-*`, `--font-*`, `--radius-*`, and the others Tailwind
documents) is a plain variable
with no utility. How shadcn's `@theme inline` block maps its CSS variables onto
these namespaces is covered in `references/ui-theme.md`.

## Check

```bash
pnpm exec vp check --fix && pnpm run check
```
