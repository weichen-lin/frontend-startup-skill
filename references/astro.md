# Astro skeleton (content-first)

Offer this only when the project is mostly content — docs, marketing, a blog —
with islands of interactivity. If the app is an app, this is the wrong pick and
Next.js or Vite is the answer.

## Generate

```bash
npm create astro@latest <name> -- --template minimal --typescript strict --no-install --no-git
```

`--no-git` matters: this skill runs `git init` itself at the end, and Astro's
generator would otherwise create a repo with its own initial commit.

## Add React only where needed

Astro components are `.astro` and ship zero JS. React is an integration, added
only if interactive islands are actually required:

```bash
npx astro add react
```

Then each island needs an explicit hydration directive, or it renders as static
HTML and every event handler is dead:

```astro
<Counter client:load />    <!-- hydrate immediately -->
<Chart client:visible />   <!-- hydrate when scrolled into view -->
```

`client:visible` is the right default for below-the-fold animation-heavy
components.

## CSS and Tailwind

```bash
npx astro add tailwind
```

That wires the v4 Vite plugin into `astro.config.mjs` for you. Entry stylesheet
still gets the single `@import "tailwindcss";` line — see `references/css.md`.

## Routing

File-based, `src/pages/`. Skip the routing question.

```
src/pages/
  index.astro          # /
  about.astro          # /about
  blog/[slug].astro    # /blog/:slug
```

Content collections (`src/content/`) with a Zod schema are the reason to choose
Astro at all — set one up rather than leaving loose markdown:

```ts
// src/content.config.ts
import { defineCollection, z } from 'astro:content'
import { glob } from 'astro/loaders'

export const collections = {
  blog: defineCollection({
    loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
    schema: z.object({ title: z.string(), date: z.coerce.date() }),
  }),
}
```

## Scripts

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "typecheck": "astro check",
    "test": "vitest run"
  }
}
```

`astro check` replaces `tsc --noEmit` — it type-checks `.astro` files, which
`tsc` cannot see.

## Testing caveat

Vitest cannot render `.astro` components. Unit-test the React islands and plain
TS modules; cover pages with Playwright. Do not scaffold a test that imports an
`.astro` file.
