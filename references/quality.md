# Lint, format, testing

## Biome

One binary for lint + format. Fast, no plugin ecosystem.

```bash
<pm> add -D @biomejs/biome
npx biome init
```

```json
// biome.json
{
  "$schema": "https://biomejs.dev/schemas/2.0.0/schema.json",
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "files": { "ignoreUnknown": true },
  "formatter": { "indentStyle": "space", "indentWidth": 2, "lineWidth": 100 },
  "linter": { "enabled": true, "rules": { "recommended": true } },
  "javascript": { "formatter": { "quoteStyle": "single", "semicolons": "asNeeded" } },
  "assist": { "actions": { "source": { "organizeImports": "on" } } }
}
```

The `$schema` version must match the installed Biome major, or the config is
silently half-ignored. Read the installed version and write it in.

Scripts:

```json
{
  "lint": "biome check .",
  "lint:fix": "biome check --write .",
  "format": "biome format --write ."
}
```

If Biome is chosen alongside Next.js, delete the `eslint.config.mjs` +
`eslint-config-next` that `create-next-app` wrote and drop `next lint`. Two
linters disagreeing on the same file is worse than either alone.

## ESLint + Prettier

Flat config (ESLint 9+). Vite's `react-ts` template already ships
`eslint.config.js`; extend it rather than replacing.

```bash
<pm> add -D prettier eslint-config-prettier
```

```js
// eslint.config.js
import prettier from 'eslint-config-prettier'
export default [
  // …existing template config
  prettier,   // must be LAST — it turns off stylistic rules that fight Prettier
]
```

```json
// .prettierrc.json
{ "semi": false, "singleQuote": true, "printWidth": 100 }
```

Pick this over Biome when a needed plugin has no Biome equivalent — the common
ones being `eslint-plugin-tailwindcss` class sorting and framework-specific
a11y rules.

## Vitest + Testing Library

```bash
<pm> add -D vitest jsdom @testing-library/react @testing-library/dom \
  @testing-library/user-event @testing-library/jest-dom
```

Vite project — extend the existing `vite.config.ts`:

```ts
export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    globals: true,
    css: true,
  },
})
```

Next.js project — there is no `vite.config.ts`, so create `vitest.config.ts` and
supply the React plugin yourself:

```bash
<pm> add -D @vitejs/plugin-react
```

```ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: { environment: 'jsdom', setupFiles: ['./src/test/setup.ts'], globals: true },
})
```

`vite-tsconfig-paths` is what makes `@/*` imports resolve in tests. Without it
every test importing via the alias fails to resolve, which reads like a Vitest
bug and is not one.

Setup file:

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest'
```

With `globals: true`, also add the types or `describe`/`expect` are untyped:

```json
// tsconfig.json → compilerOptions
{ "types": ["vitest/globals"] }
```

Write one real smoke test so `test` is not green-because-empty:

```tsx
import { render, screen } from '@testing-library/react'
import { expect, test } from 'vitest'
import App from '../App'

test('renders', () => {
  render(<App />)
  expect(screen.getByRole('heading')).toBeInTheDocument()
})
```

Server components cannot be unit-tested this way — they are async and return
promises. Cover those with Playwright instead, and say so rather than leaving a
failing test.

## Playwright E2E (only if asked)

```bash
npx playwright install --with-deps chromium
<pm> add -D @playwright/test
```

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  use: { baseURL: 'http://localhost:5173' },   // 3000 for Next.js
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
  },
})
```

Keep `e2e/` out of the Vitest glob (`test.exclude`) or Vitest tries to run
Playwright specs and fails on the imports.

## Scripts, final shape

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "biome check .",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test"
  }
}
```

`test` must be non-watch. A watch-mode `test` script hangs CI and hangs this
skill's own verification step.
