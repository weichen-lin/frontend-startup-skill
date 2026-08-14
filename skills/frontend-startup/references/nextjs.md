# Next.js (App Router) skeleton

Chosen when the answer to "pure frontend or full-stack" was Next.js — the user
wants server rendering, route handlers, or both in one deploy unit.

## Generate

Pass every flag so the generator never prompts:

```bash
npx create-next-app@latest <name> \
  --typescript \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --tailwind \        # drop this flag if CSS answer was not Tailwind
  --eslint \          # drop if the lint answer was Biome
  --use-pnpm \        # or --use-npm / --use-bun
  --no-turbopack      # omit to accept the dev-server default
```

Flags vary across versions. If a flag is rejected, run `npx create-next-app@latest --help`
once and match the real flag names rather than retrying blind.

## What the generator already gives you

Do not re-add these — check before writing:

- `tsconfig.json` with `strict: true` and the `@/*` path alias
- `next.config.ts`
- App Router tree under `src/app/` with `layout.tsx` and `page.tsx`
- Tailwind wiring (`postcss.config.mjs` + `@import "tailwindcss"` in
  `globals.css`) when `--tailwind` was passed
- `.gitignore` including `.next/`

## Routing

File-based, no library. Skip the routing question entirely. Structure to
document in the README:

```
src/app/
  layout.tsx          # root shell, <html>/<body>, providers
  page.tsx            # /
  (marketing)/        # route group, no URL segment
  dashboard/
    layout.tsx        # nested shell
    page.tsx          # /dashboard
    [id]/page.tsx     # /dashboard/:id
  api/health/route.ts # route handler
```

## Server / client boundary

The one thing worth stating explicitly in the generated README, because it is
the most common early mistake:

- Components are **server** components by default.
- `"use client"` is needed for hooks, event handlers, and browser APIs — which
  means every animation component and most component-library primitives.
- Providers (theme, query client) go in a client component imported by the root
  layout, not in the layout itself.

## Scripts to ensure in `package.json`

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "typecheck": "tsc --noEmit",
    "lint": "next lint",
    "test": "vitest run"
  }
}
```

Replace `lint` with `biome check .` if Biome was chosen, and drop the ESLint
config the generator wrote.

## Testing note

Vitest needs a jsdom environment and the React plugin to handle JSX in
Next-flavoured TS. See `references/quality.md` — the Next config differs from
the Vite one because there is no `vite.config.ts` to extend.
