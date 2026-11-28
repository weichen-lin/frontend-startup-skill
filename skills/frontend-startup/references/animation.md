# Motion

Only when the user said yes in SKILL.md §2. Otherwise skip this file — Base UI
state attributes plus CSS transitions already cover menus, dialogs, and
popovers.

The package is `motion`, imported from `motion/react`. It is the renamed Framer
Motion; tutorials that install `framer-motion` or import from it are describing
the old package.

## Install

```bash
pnpm add motion
```

## Respect reduced motion globally

Wrap the app once in `MotionConfig` so every Motion animation honours the OS
setting without each component remembering to. In `src/main.tsx`, inside
`ThemeProvider`:

```tsx
import { MotionConfig } from 'motion/react';
// other imports and the router setup in main.tsx stay as they are

<ThemeProvider defaultTheme="system" storageKey="vite-ui-theme">
  <MotionConfig reducedMotion="user">
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  </MotionConfig>
</ThemeProvider>
```

`reducedMotion="user"` disables transform and layout animations when the user
prefers reduced motion, keeping opacity fades. The CSS block from
`references/tailwind.md` covers CSS animations; this covers JS-driven ones —
both are needed.

When an animation must produce a different *result* under reduced motion, not
just a shorter one, branch on the hook:

```tsx
import { motion, useReducedMotion } from 'motion/react';

export function FadeIn() {
  const reduce = useReducedMotion();
  return <motion.div animate={reduce ? { opacity: 1 } : { opacity: 1, y: 0 }} />;
}
```

## Worked example

One real use, so the import path and conventions are copyable. Animate the home
heading in `src/routes/index.tsx`:

```tsx
import { motion } from 'motion/react';
// keep the existing imports and the `Route` export from router.md

function Home() {
  const { data } = useSuspenseQuery(greetingQuery);
  return (
    <motion.h1
      className="text-2xl font-semibold"
      initial={{ opacity: 0, y: 8 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.2, ease: 'easeOut' }}
    >
      {data.message}
    </motion.h1>
  );
}
```

## Rules

- Animate `transform` and `opacity`. Animating `width` / `height` / `top`
  triggers layout every frame; use the `layout` prop, which does it via
  transforms.
- `AnimatePresence` children need a stable `key`, or exit animations silently
  never run.
- Do not wrap shadcn / Base UI parts in Motion to animate open and close. Those
  already animate via `data-open` / `data-closed` and CSS; layering Motion on top
  makes two systems fight over the same element. Reach for Motion when no
  primitive is driving the transition — page content, lists, layout shifts,
  gestures.

```bash
pnpm exec vp check --fix && pnpm run check
```
