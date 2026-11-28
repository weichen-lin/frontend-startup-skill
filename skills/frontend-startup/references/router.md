# TanStack Router (file-based) + TanStack Query

Routes are files under `src/routes/`; the Vite plugin generates
`src/routeTree.gen.ts` from them on every dev and build. The `QueryClient`
travels through router context, so loaders prefetch into the same cache the
components read from.

## Install

```bash
pnpm add @tanstack/react-router @tanstack/react-router-devtools \
  @tanstack/react-query @tanstack/react-query-devtools
pnpm add -D @tanstack/router-plugin
```

Both devtools render nothing in production builds, so they ship as plain
dependencies with no environment guard.

## Plugin

Put `tanstackRouter()` **first** in `plugins`, before `react()` — the docs make
this a hard requirement:

```ts
import { tanstackRouter } from '@tanstack/router-plugin/vite';

// in the defineConfig() object in vite.config.ts:
plugins: lazyPlugins(() => [
  tanstackRouter({ target: 'react', autoCodeSplitting: true }),
  react(),
  tailwindcss(),
]),
```

Then add `'src/routeTree.gen.ts'` to both `lint.ignorePatterns` and
`fmt.ignorePatterns`, and add the whole `lint.overrides` block that turns
`react/only-export-components` off for `src/components/ui/**`,
`src/components/theme-provider.tsx`, and `src/routes/**` — not conditional;
`references/vite-plus.md` explains why (final file there).

## Files

Delete `src/App.tsx` (and `src/App.css` if step 2 left it) — the root route
replaces it.

```ts
// src/queries/greeting.ts
import { queryOptions } from '@tanstack/react-query';

export const greetingQuery = queryOptions({
  queryKey: ['greeting'],
  queryFn: async () => ({ message: 'Scaffold is running' }),
});
```

```tsx
// src/routes/__root.tsx   (two underscores)
import type { QueryClient } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { createRootRouteWithContext, Link, Outlet } from '@tanstack/react-router';
import { TanStackRouterDevtools } from '@tanstack/react-router-devtools';

interface RouterContext {
  queryClient: QueryClient;
}

export const Route = createRootRouteWithContext<RouterContext>()({
  component: RootLayout,
});

function RootLayout() {
  return (
    <>
      <header className="flex items-center gap-4 border-b p-4">
        <Link to="/" className="font-semibold">Home</Link>
      </header>
      <main className="p-4">
        <Outlet />
      </main>
      <TanStackRouterDevtools />
      <ReactQueryDevtools />
    </>
  );
}
```

```tsx
// src/routes/index.tsx
import { useSuspenseQuery } from '@tanstack/react-query';
import { createFileRoute } from '@tanstack/react-router';

import { greetingQuery } from '@/queries/greeting';

export const Route = createFileRoute('/')({
  loader: ({ context }) =>
    context.queryClient.query({ ...greetingQuery, staleTime: 'static' }),
  component: Home,
});

function Home() {
  const { data } = useSuspenseQuery(greetingQuery);
  return <h1 className="text-2xl font-semibold">{data.message}</h1>;
}
```

```tsx
// src/main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { createRouter, RouterProvider } from '@tanstack/react-router';
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';

import './index.css';
import { routeTree } from './routeTree.gen';

const queryClient = new QueryClient();

const router = createRouter({ routeTree, context: { queryClient } });

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router;
  }
}

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  </StrictMode>,
);
```

Rules that make this hold up:

- **Loaders use `queryClient.query({ ...options, staleTime: 'static' })`.**
  `ensureQueryData` and `fetchQuery` are deprecated since TanStack Query 5.102 and
  marked for removal in the next major; old tutorials still show them.
- `queryOptions` live in their own module, not in the route file. With
  `autoCodeSplitting` the component is moved into a separate chunk; importing
  the options from a shared module keeps loader and component on the same
  object no matter how the route file is split.
- The `declare module` block is what type-checks `<Link to="/">` and route
  params. Without it the main reason to pick TanStack Router is gone.
- `createRootRouteWithContext<RouterContext>()` — note the extra `()`. It is a
  factory that returns the route creator; dropping it is a type error that reads
  like a generics bug.
- `QueryClientProvider` wraps `RouterProvider` so components inside routes can
  call `useSuspenseQuery`. The theme provider from step 4 goes outside both.

## Generate the route tree

The `check` script type-checks `main.tsx`, which imports `./routeTree.gen` — so
the file must exist before the first check. Generate it once with the built-in
build (`pnpm exec vp build`, not `pnpm run build` — a `tsc -b` prefix in the
script would fail on the not-yet-generated import):

```bash
pnpm exec vp build
ls src/routeTree.gen.ts
pnpm exec vp check --fix && pnpm run check
```

**Commit `routeTree.gen.ts`**, do not gitignore it. `pnpm run check` on a fresh clone
type-checks before any dev or build has regenerated it, and fails on the missing
import. It is excluded from lint and format, so committing it costs nothing.

## SPA hosting caveat

This is a client-side SPA with browser-history URLs. Any host must rewrite
unknown paths to `/index.html`, or a refresh on `/anything` returns 404.

No host is known at scaffold time, so **do not create host files**. Put the
caveat and both snippets below in the generated project's README. Only if the
user named Netlify or Vercel, also create that one file.

Netlify — `public/_redirects`:

```
/*  /index.html  200
```

Vercel — `vercel.json` at the project root:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```
