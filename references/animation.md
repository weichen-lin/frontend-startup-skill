# Animation

## Choosing

| | Motion (ex-Framer Motion) | GSAP |
|---|---|---|
| Model | declarative, React-native — animate props on components | imperative timelines |
| Best at | enter/exit, layout shifts, gestures, shared-element transitions | long choreographed sequences, scroll-driven scenes, SVG morphing, canvas |
| React fit | built for it | needs `@gsap/react` for correct cleanup |
| Bundle | tree-shaken; a mini `motion/react-m` build exists | one core lib, plugins included |

Rough rule: UI states → Motion. Storytelling scroll pages → GSAP. Both in one
project is legal but usually means nobody chose.

## Motion

The package is `motion`, not `framer-motion` — Framer Motion was renamed. Old
tutorials will say otherwise.

```bash
<pm> add motion
```

```tsx
'use client' // Next.js only — motion needs client components
import { motion, AnimatePresence } from 'motion/react'

export function Panel({ open }: { open: boolean }) {
  return (
    <AnimatePresence>
      {open && (
        <motion.div
          initial={{ opacity: 0, y: 8 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: 8 }}
          transition={{ duration: 0.2, ease: 'easeOut' }}
        />
      )}
    </AnimatePresence>
  )
}
```

Two things to get right in the scaffold:

- `AnimatePresence` children need a stable `key` or exit animations silently
  never run.
- Animate `transform` and `opacity`. Animating `width`/`height`/`top` triggers
  layout on every frame; use `layout` prop instead, which does it via transforms.

## GSAP

```bash
<pm> add gsap @gsap/react
```

All plugins — ScrollTrigger, SplitText, MorphSVG — are free as of 2025. No
membership, no private registry.

`useGSAP` is not optional in React. It scopes selectors and reverts every
animation on unmount, which is exactly what StrictMode's double-mount would
otherwise break:

```tsx
'use client'
import { useRef } from 'react'
import gsap from 'gsap'
import { useGSAP } from '@gsap/react'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(useGSAP, ScrollTrigger)

export function Hero() {
  const root = useRef<HTMLDivElement>(null)

  useGSAP(() => {
    gsap.from('.line', {
      y: 24,
      opacity: 0,
      stagger: 0.08,
      scrollTrigger: { trigger: root.current, start: 'top 70%' },
    })
  }, { scope: root })   // selectors resolve inside root only

  return <div ref={root}>{/* .line elements */}</div>
}
```

`registerPlugin` must run once at module scope, and every plugin used must be
registered or it fails at runtime with a vague warning.

## Required for both — reduced motion

Ship this in the global stylesheet. Not optional; it is an accessibility
baseline, and reviewers will ask.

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

Motion also respects it in JS via `useReducedMotion()`, which is the better tool
when an animation needs a different *result* rather than just a shorter one:

```tsx
const reduce = useReducedMotion()
<motion.div animate={reduce ? { opacity: 1 } : { opacity: 1, y: 0 }} />
```
