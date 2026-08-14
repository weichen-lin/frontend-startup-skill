# Routing (pure-frontend only)

Skip this file entirely for Next.js and Astro — both are file-based.

## Choosing

| Option | Pick it when | Cost |
|---|---|---|
| TanStack Router | app has real data-loading per route, search params as state, type-safe links | more concepts, codegen step |
| React Router — hash | host cannot be configured for SPA rewrites (GitHub Pages, S3 without redirects, embedded webview) | ugly `#/` URLs, no server-side anything |
| React Router — browser | normal SPA on a host you control | needs a `/*` → `index.html` rewrite |
| No router | single screen, or a widget | rewriting later is cheap at this size |

## TanStack Router

```bash
<pm> add @tanstack/react-router
<pm> add -D @tanstack/router-plugin
```

`vite.config.ts` — the plugin must come **before** `react()`:

```ts
import { tanstackRouter } from '@tanstack/router-plugin/vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [
    tanstackRouter({ target: 'react', autoCodeSplitting: true }),
    react(),
  ],
})
```

File-based routes under `src/routes/`, and the plugin generates
`src/routeTree.gen.ts` on dev/build. Gitignore that file.

```tsx
// src/routes/__root.tsx
import { createRootRoute, Outlet } from '@tanstack/react-router'
export const Route = createRootRoute({ component: () => <Outlet /> })

// src/routes/index.tsx
import { createFileRoute } from '@tanstack/react-router'
export const Route = createFileRoute('/')({ component: () => <h1>Home</h1> })
```

```tsx
// src/main.tsx
import { RouterProvider, createRouter } from '@tanstack/react-router'
import { routeTree } from './routeTree.gen'

const router = createRouter({ routeTree })

declare module '@tanstack/react-router' {
  interface Register { router: typeof router }
}
```

That `declare module` block is what makes `<Link to="...">` type-checked. Without
it the whole reason to pick TanStack is gone — always include it.

## React Router

```bash
<pm> add react-router-dom
```

Hash variant:

```tsx
import { createHashRouter, RouterProvider } from 'react-router-dom'

const router = createHashRouter([
  { path: '/', element: <Home /> },
  { path: '/about', element: <About /> },
])
```

Browser variant — same shape, `createBrowserRouter`. Also add the host rewrite:

```
# public/_redirects  (Netlify)
/*  /index.html  200
```

```json
// vercel.json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

Document whichever one matches the user's stated host; if unstated, write the
Netlify file and note the alternative in the README.
