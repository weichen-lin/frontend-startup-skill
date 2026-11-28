# shadcn/ui on Base UI, tokens, dark mode

shadcn's CLI is a generator: it copies component source into
`src/components/ui/`, and the project owns and edits those files afterwards.
The `shadcn` package itself still ends up in `dependencies` — `init` adds it,
and `src/index.css` imports `shadcn/tailwind.css` from it — so it is a real
build-time dependency. Do not remove it. This
preset uses the **Base UI** flavour (`-b base`), not Radix.

## Preconditions

Both must already be true, or `init` fails with a resolve error that does not
name the cause:

- `src/index.css` starts with `@import "tailwindcss";` (step 2).
- `@/*` is in tsconfig `paths` and `resolve.alias` (step 1).

## Init

Run from `<parent>/<name>` — this initializes the **existing** Vite project, it
does not create one:

```bash
pnpm dlx shadcn@latest init -b base -p nova --css-variables -y
```

- No `-t` — `-t/--template` is shadcn's new-project scaffolding path
  (`init -t vite` creates a fresh Vite app). In an existing project, init
  detects Vite from `vite.config.ts`.
- `-b base` — Base UI primitives. Without `-b`, init prompts for the base.
- `-p nova` — a named preset, so init does not prompt for style; it also picks
  lucide icons. shadcn's source names the Base UI variant `base-nova`, its docs
  say `nova`.
- `--css-variables` — theme via CSS variables, which is what makes `.dark`
  switching work.
- `-y` — skip the confirmation prompt.

Fallbacks, in order — stop at the
first that runs without prompting:

1. Preset rejected → rerun with `-p base-nova`.
2. Anything else rejected, or it still prompts → run
   `pnpm dlx shadcn@latest init --help` and adapt the preset / base flags. The
   goal is fixed: this project, Base UI, CSS variables, no prompts.
3. Init says it cannot detect a framework → add `-t vite`. If it then asks for
   a project name or starts creating a new directory, abort it, delete whatever
   it created outside `<parent>/<name>`, and rerun without `-t` from inside the
   project — the problem is the working directory or the preconditions above,
   not the missing template flag.

Then check what it wrote:

- `components.json` exists with `tailwind.css` = `src/index.css`, an empty
  `tailwind.config` (v4 has none), and `aliases` using `@/`.
- `src/lib/utils.ts` exports `cn()` — newer shadcn writes it as a re-export
  from the `cn` package rather than a `clsx` + `tailwind-merge` function; both
  are fine and the smoke test below covers either.
- `src/index.css` now holds the token block (see below).
- **No `baseUrl` crept into either tsconfig.** shadcn's docs recommend it; if
  init added it, delete it — with it, `pnpm run check` fails
  (`references/vite-plus.md` explains why).
- `lucide-react` is in `dependencies`. If the preset chose another icon library,
  `pnpm add lucide-react` and set `"iconLibrary": "lucide"` in `components.json`.

## Add the components the scaffold uses

```bash
pnpm dlx shadcn@latest add button dropdown-menu -y
pnpm exec vp check --fix && pnpm run check
```

`pnpm exec vp check --fix` reformats the generated files to the project's Oxfmt style —
expected, not a problem. `button.tsx` exporting `buttonVariants` next to
`Button` would trip `react/only-export-components`; the `lint.overrides` block
added in step 3 already turns it off for `src/components/ui/**` and the theme
provider. Do not edit generated files to satisfy lint. If lint flags any other
generated file, say which and ask before widening the override.

## Tokens — what init writes and how to extend it

`init` rewrites `src/index.css`. Next to `@import "tailwindcss";` it adds
`@import`s for `tw-animate-css`, `shadcn/tailwind.css`, and
`@fontsource-variable/geist` (and the matching dependencies, plus
`@base-ui/react`, `class-variance-authority`, `cn`, and `lucide-react`), and an
`@layer base` block. The three parts that make up the token system are:

- `@custom-variant dark (&:is(.dark *));` — makes `dark:` utilities key off a
  `.dark` class instead of the media query.
- A `:root` block defining shadcn's variables (`--background`, `--foreground`,
  `--primary`, `--muted`, `--border`, `--radius`, and the rest), and a `.dark`
  block redefining the same variables.
- An `@theme inline` block such as `--color-background: var(--background);` for
  each variable — it maps them into Tailwind namespaces, which is what produces
  `bg-background`, `text-primary`, and the other utilities.

To add an app token, touch all three token places, in that shape:

```css
:root  { --success: oklch(0.62 0.17 150); }
.dark  { --success: oklch(0.72 0.17 150); }
@theme inline { --color-success: var(--success); }
```

Rules:

- **Every token gets a value in both `:root` and `.dark`.** A token defined only
  in one renders unstyled in the other theme, and nobody notices until a user
  flips the toggle.
- Semantic names (`--success`, `--muted`), never literal ones (`--green-500`).
  The value changes per theme; the name must not.
- Components reference semantic utilities (`bg-primary`, `text-muted-foreground`),
  never raw colours, or dark mode has to be re-solved per component.

## Dark mode — Vite ThemeProvider

No `next-themes`; that is Next.js-only. shadcn's Vite pattern:

```tsx
// src/components/theme-provider.tsx
import { createContext, useContext, useEffect, useState } from 'react';

type Theme = 'dark' | 'light' | 'system';

type ThemeProviderProps = {
  children: React.ReactNode;
  defaultTheme?: Theme;
  storageKey?: string;
};

type ThemeProviderState = {
  theme: Theme;
  setTheme: (theme: Theme) => void;
};

const ThemeProviderContext = createContext<ThemeProviderState>({
  theme: 'system',
  setTheme: () => null,
});

export function ThemeProvider({
  children,
  defaultTheme = 'system',
  storageKey = 'vite-ui-theme',
}: ThemeProviderProps) {
  const [theme, setTheme] = useState<Theme>(
    () => (localStorage.getItem(storageKey) as Theme) || defaultTheme,
  );

  useEffect(() => {
    const root = window.document.documentElement;
    root.classList.remove('light', 'dark');
    if (theme === 'system') {
      const dark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      root.classList.add(dark ? 'dark' : 'light');
      return;
    }
    root.classList.add(theme);
  }, [theme]);

  const value = {
    theme,
    setTheme: (next: Theme) => {
      localStorage.setItem(storageKey, next);
      setTheme(next);
    },
  };

  return <ThemeProviderContext.Provider value={value}>{children}</ThemeProviderContext.Provider>;
}

export const useTheme = () => useContext(ThemeProviderContext);
```

Wrap it **outside** the Query and Router providers in `src/main.tsx`, so every
route and every portal (menus, dialogs) sees the class:

```tsx
import { ThemeProvider } from '@/components/theme-provider';
// queryClient, router, and the Register block stay as in router.md

<StrictMode>
  <ThemeProvider defaultTheme="system" storageKey="vite-ui-theme">
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  </ThemeProvider>
</StrictMode>
```

`defaultTheme="system"` — follow the OS until the user picks; shadcn's docs show
`"dark"`, which ignores the OS.

The provider sets the class in an effect, after first paint, so a dark-mode user
sees a light flash on every load. Fix it with a blocking inline script in the
`<head>` of `index.html` (create-vite puts the module script at the end of
`<body>`, so anything in `<head>` runs before it). It must be inline — an
external or module script runs too late:

```html
<script>
  try {
    const t = localStorage.getItem('vite-ui-theme') || 'system';
    const dark = t === 'dark' || (t === 'system' && matchMedia('(prefers-color-scheme: dark)').matches);
    document.documentElement.classList.add(dark ? 'dark' : 'light');
  } catch {}
</script>
```

The storage key in the script and the provider must match.

## Worked component — mode toggle

Wire the toggle into a real control; an unreachable theme is an untested one.

```tsx
// src/components/mode-toggle.tsx
import { Moon, Sun } from 'lucide-react';

import { useTheme } from '@/components/theme-provider';
import { Button } from '@/components/ui/button';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';

export function ModeToggle() {
  const { setTheme } = useTheme();

  return (
    <DropdownMenu>
      <DropdownMenuTrigger render={<Button variant="outline" size="icon" />}>
        <Sun className="h-[1.2rem] w-[1.2rem] scale-100 rotate-0 transition-all dark:scale-0 dark:-rotate-90" />
        <Moon className="absolute h-[1.2rem] w-[1.2rem] scale-0 rotate-90 transition-all dark:scale-100 dark:rotate-0" />
        <span className="sr-only">Toggle theme</span>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme('light')}>Light</DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme('dark')}>Dark</DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme('system')}>System</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

Render it in the root layout. Replace `src/routes/__root.tsx` with this complete
file — the version from `references/router.md` plus the `ModeToggle` import and
header slot:

```tsx
// src/routes/__root.tsx
import type { QueryClient } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import { createRootRouteWithContext, Link, Outlet } from '@tanstack/react-router';
import { TanStackRouterDevtools } from '@tanstack/react-router-devtools';

import { ModeToggle } from '@/components/mode-toggle';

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
        <div className="ml-auto">
          <ModeToggle />
        </div>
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

**`render`, not `asChild`.** shadcn's dark-mode docs write
`<DropdownMenuTrigger asChild>` — that is the Radix API. Base UI composes through
a `render` prop, and `asChild` on a Base UI part is a type error. If the
generated `dropdown-menu.tsx` exposes a different prop, follow the generated
file; it is the source of truth.

## Base UI — what differs from Radix

- State is exposed as `data-*` attributes on the parts (`data-open`,
  `data-closed`, `data-highlighted`, `data-side`). Style state with Tailwind's
  arbitrary variants — `data-[open]:opacity-100` — not by threading React state.
- Because exit state is an attribute rather than an unmount, close animations
  work with plain CSS transitions; no animation library is needed for them.
- Import primitives only inside `src/components/ui/`. An app component importing
  Base UI directly has bypassed the styled wrapper, and the styling drifts.
- To change how a component looks, edit its `cva` variants in
  `src/components/ui/<name>.tsx` — that is the styling convention shadcn ships,
  so there is no separate variant library to choose.

## Smoke test

`cn()` now exists, so write the test that keeps `pnpm run test` from being
green-because-empty (Vitest also fails outright when it finds no test files):

```ts
// src/lib/utils.test.ts
import { describe, expect, it } from 'vite-plus/test';

import { cn } from './utils';

describe('cn', () => {
  it('lets a later class override a conflicting earlier one', () => {
    expect(cn('px-2 py-1', 'px-4')).toBe('py-1 px-4');
  });
});
```

Import from `vite-plus/test`, not `vitest`. Component-rendering tests need a DOM
environment (`jsdom`) plus Testing Library, which this preset does not install —
add them with the first real component test, not speculatively.

```bash
pnpm exec vp check --fix && pnpm run check && pnpm run test
```
