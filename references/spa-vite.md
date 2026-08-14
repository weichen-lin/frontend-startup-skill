# Vite + React SPA skeleton

Chosen for pure frontend — static hosting, no server runtime, no SSR.

## Generate

```bash
# npm
npm create vite@latest <name> -- --template react-ts
# pnpm
pnpm create vite <name> --template react-ts
# bun
bun create vite <name> --template react-ts
```

Then `cd <name> && <pm> install`.

## Path alias

Vite's template ships without one. Add it in both places or TS and the bundler
disagree:

`tsconfig.app.json` (the template splits tsconfig — edit the *app* one, not the
root):

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

`vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
})
```

## Structure to lay down

```
src/
  main.tsx          # createRoot, providers, router
  App.tsx
  routes/           # only if a router was chosen
  components/ui/    # component-library primitives
  lib/utils.ts      # cn() helper etc.
  styles/global.css
```

## Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "biome check .",
    "test": "vitest run"
  }
}
```

`tsc -b` in `build` is the template's default and is worth keeping — it means a
type error fails the build instead of shipping.

## Static hosting caveat

A browser-history router needs a server rewrite (`/*` → `/index.html`). If the
user has no control over the host, that is exactly why the hash-router option
exists — see `references/routing.md`. Note the constraint in the generated
README so the first 404 on refresh is not a mystery.
