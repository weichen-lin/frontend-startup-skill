# Vite+ skeleton, Node pin, pnpm settings

Vite+ is one toolchain over Vite 8, Vitest, Oxlint, Oxfmt, and tsgolint, with all
of their config in a single `vite.config.ts`. This preset uses only the
**project-local** CLI: the `vite-plus` devDependency, whose `vp` binary runs
through pnpm — `pnpm run <script>` for the scripts below, `pnpm exec vp <cmd>`
for one-offs. No global `vp` is needed. Commands and flags are from the Vite+
1.5 docs and source; the generator's exact output has not been smoke-tested, so
check the generated files against "Expected shape" rather than assuming.

The local CLI uses the Node and pnpm already active in the shell. `vp env`,
`vp upgrade`, and `vp implode` need the global CLI and are not available here —
do not call them.

## Create

First check whether `<parent>` is already inside a git repo:

```bash
git -C <parent> rev-parse --show-toplevel   # error = not in a repo = fine
```

If it prints a path, tell the user the project would become a nested repo
inside that one and ask before continuing — they may want a different
`<parent>`, or no `git init` at all.

Run from `<parent>`; the project is created at `<parent>/<name>`, and every
later command in this skill runs from there:

```bash
pnpm create vite-plus vite:application --no-interactive --directory <name> \
  --package-manager pnpm --no-git --no-hooks --no-agent --no-editor \
  --approve-builds -- --template react-ts
cd <name>
git init
```

Why each part:

- `pnpm create vite-plus` runs `vp create` through the `create-vite-plus`
  package, so no global CLI is involved. Arguments are forwarded unchanged: the
  first one is the template, not the directory. (npm would need a `--` before
  them; pnpm does not.)
- `vite:application` delegates to `create-vite`; there is no Vite+-specific React
  template. `-- --template react-ts` is forwarded to it.
- `--no-hooks` — Vite+ otherwise installs its own git-hook dispatcher and sets
  `core.hooksPath`, which collides with lefthook.
- `--no-git` + a bare `git init` — the repo must exist before lefthook installs
  (step 6), but the one commit is made at the very end, after verification. Do
  not let the generator commit.
- `--approve-builds` — records approvals for the template's own build-script
  dependencies in pnpm's `allowBuilds` instead of leaving a half-built install.
- `--no-agent` / `--no-editor` — skip writing agent/editor config the user did
  not ask for.

If a flag is rejected, run `pnpm create vite-plus --help` and adapt. The
fallback closest to the docs uses the `vite` shorthand and passes `<name>` as
create-vite's positional target, from `<parent>`:

```bash
pnpm create vite-plus vite -- <name> --template react-ts
cd <parent>/<name>
```

If that does not land in `<parent>/<name>` either, check
`pnpm create vite-plus --help` for how this version takes a target directory,
rather than guessing again.

## Expected shape

- `vite.config.ts` importing `defineConfig` from `'vite-plus'` — not `'vite'`.
- `index.html`, `src/`, `public/`, `tsconfig.json` (references only),
  `tsconfig.app.json`, `tsconfig.node.json`.
- `vite-plus` in `devDependencies`, and `package.json` scripts rewritten to call
  `vp`.
- `lint.options.typeAware` and `lint.options.typeCheck` both `true` — `vp create`
  enables them by default. If either is missing, add it; it is what makes the
  `check` script a type check too.

If an `.oxlintrc.json` survived next to the `lint` block, copy its `plugins`,
`rules`, and any `settings` / `env` / `globals` / `overrides` keys verbatim into
the matching keys of `lint` (merging with what is already there), then delete
the file. Vite+ recommends against separate Oxlint config, and two sources of
lint truth drift.

Leave dependency versions as generated, including `typescript` (~7.x) and
`@types/node` (which trails the runtime — harmless). Do not add `vitest`,
`oxlint`, or `vite` directly; `vite-plus` provides them.

## Scripts

Make `package.json` scripts the one way to run the toolchain — Vite+'s docs
recommend scripts that call `vp`, so contributors never need the global CLI.
Keep what the generator wrote where it is equivalent; add what is missing:

```jsonc
// package.json → scripts
"dev": "vp dev",
"build": "vp build",          // keep the generator's `tsc -b && vp build` if it wrote that
"preview": "vp preview",
"check": "vp check",
"lint": "vp lint",
"fmt": "vp fmt",
"test": "vp test",
"test:watch": "vp test watch"
```

Inside scripts, `vp` resolves from `node_modules/.bin`. Invoke them as
`pnpm run <script>` — the `run` form never collides with a pnpm built-in
command name.

## Node 26 pin

Node 26 "Lithium" is Active LTS (since 2026-10-28).

```bash
printf '26\n' > .node-version
```

```jsonc
// package.json
"engines": { "node": "^26.0.0" }
```

- Without the global CLI nothing switches Node automatically. `.node-version`
  is the file version managers read, so whichever one the user runs picks up
  26; `engines` documents the requirement for everyone else.
- `26`, not `lts` — an `lts` pin follows the next LTS major the day it lands,
  which is an unreviewed runtime upgrade.

## pnpm settings

pnpm 11+ is required (§1 of SKILL.md checks it): `allowBuilds` does not exist
before 11. Create `pnpm-workspace.yaml` at the project root, or merge into the
one the generator wrote — keep any `allowBuilds` entries it recorded and any
`overrides` it already set. Final shape:

```yaml
overrides:
  vite@*: npm:@voidzero-dev/vite-plus-core@<vite-plus-version>
  vitest@*: <vitest-version>
allowBuilds:
  lefthook: true
```

- `overrides` — plugins and dependencies import `vite` / `vitest` directly even
  though the app imports `vite-plus`; these make them share Vite+'s single copy
  (two copies broke `instanceof` checks in Vite+ issue #1391, and split Vitest's
  mocks and `expect`). Whether or not the generator wrote them, the values must
  equal the installed toolchain — add them if missing, overwrite on mismatch:

  ```bash
  pnpm list vite-plus --depth 0       # <vite-plus-version>
  pnpm exec vp toolchain vitest       # <vitest-version>, the bundled Vitest
  ```

  Use the bare version numbers (e.g. `1.5.0`), not whole output lines. If the
  `vp toolchain` output is unclear, read `version` from
  `node_modules/vitest/package.json` instead. Then `pnpm install`. When `vite-plus` is
  upgraded later, both values move with it.
- `allowBuilds` — pnpm 11 replaced `onlyBuiltDependencies` with this map. Write
  `lefthook: true` now so step 6's install does not fail (see
  `references/git-hooks.md`).
- `strictDepBuilds` defaults to `true`: any later install that reaches a
  dependency with an unreviewed build script fails with
  `ERR_PNPM_IGNORED_BUILDS`. Rule on each one listed — `true` only if it needs a
  native build to work, otherwise `false` — and say which you chose. Do not set
  `strictDepBuilds: false` to make the error go away.
- No `runtimeOnFail` / `pmOnFail`. Vite+'s docs ask for those only when Vite+'s
  global CLI manages Node and pnpm, so pnpm's own runtime and version switching
  does not fight it. With the local CLI only, nothing competes.

Then `pnpm install` and continue.

## Path alias — `paths` only, never `baseUrl`

Router files (step 3) and shadcn (step 4) both import via `@/`, so set the alias
now. Add to `compilerOptions` in **both** `tsconfig.json` and `tsconfig.app.json`
(shadcn's CLI reads the root one; the compiler uses the app one):

```json
{
  "compilerOptions": {
    "paths": { "@/*": ["./src/*"] }
  }
}
```

and the matching `resolve.alias` in `vite.config.ts` — add only that block now;
the plugins arrive in their own steps (final file below).

Do **not** add `"baseUrl"`, even though shadcn's docs say to. Vite+'s type-aware
lint and type check (tsgolint, TypeScript 7) do not support `baseUrl`: with it
present, Vite+ skips `typeAware` and `typeCheck` — one warning line in the
output, after which type errors no longer fail the `check` script. `paths`
values starting with `./` resolve relative to the tsconfig without it. If any
tool adds `baseUrl` later, remove it.

## `vite.config.ts` — final shape

Each later step adds one piece. This is the file once all steps are done; merge
into what the generator wrote (keep its existing `lint` / `fmt` options and
rules) rather than replacing it wholesale.

```ts
import { fileURLToPath, URL } from 'node:url';

import tailwindcss from '@tailwindcss/vite';
import { tanstackRouter } from '@tanstack/router-plugin/vite';
import react from '@vitejs/plugin-react';
import { defineConfig } from 'vite-plus';

export default defineConfig({
  plugins: [
    // Must come before react() — the router docs make this a hard requirement.
    tanstackRouter({ target: 'react', autoCodeSplitting: true }),
    react(),
    tailwindcss(),
  ],
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  lint: {
    ignorePatterns: ['dist/**', 'src/routeTree.gen.ts'],
    options: { typeAware: true, typeCheck: true },
    // CONDITIONAL — add only if the check flags these paths (see below).
    overrides: [
      {
        files: [
          'src/components/ui/**',
          'src/components/theme-provider.tsx',
          'src/routes/**',
        ],
        rules: { 'react-refresh/only-export-components': 'off' },
      },
    ],
  },
  fmt: {
    ignorePatterns: ['dist/**', 'src/routeTree.gen.ts'],
  },
  test: {
    include: ['src/**/*.test.{ts,tsx}'],
  },
});
```

- Plugins and `resolve` are standard Vite config; Vite+ passes them through.
- The alias uses `import.meta.url`, not `__dirname`, because the config is ESM.
  It must match the tsconfig `paths` set above.
- `routeTree.gen.ts` is generated by the router plugin and rewritten on every
  dev/build. Linting or formatting it produces churn nobody wrote.
- `lint.overrides` is conditional. The fast-refresh rule flags files that export
  a non-component next to a component: shadcn's `button.tsx` (`buttonVariants`),
  the theme provider (`useTheme`), and every route file (`Route`). If
  `pnpm run check` reports it on exactly those paths, add the block; if it
  reports nothing, leave it out. The whole block is unverified — the `overrides`
  key, its `files` / `rules` shape, and the rule name. If any part is rejected,
  check the Vite+ lint config docs (viteplus.dev/config/lint) or
  `pnpm exec vp lint --help`, and use the rule name exactly as the check printed
  it.
- Test config lives in the `test` block; do not add `vitest.config.ts`. Test
  files import from `vite-plus/test`, not `vitest`.
- Do not add a `staged` block — that feeds Vite+'s own staged-files hook runner,
  which this preset does not use.

## Toolchain behaviour worth knowing

- `pnpm run build` runs the `build` script — including a `tsc -b` prefix if the
  generator wrote one. `pnpm exec vp build` runs the built-in Vite build
  directly and skips anything else in the script; use it only for one-offs like
  generating the route tree. Either way the Vite build itself does not type
  check — `pnpm run check` is the type gate.
- `test` (`vp test`) is a single run and exits; `test:watch` (`vp test watch`)
  is the watch mode. A watch-by-default test command would hang the verify step
  and CI.
- `check` (`vp check`) = format, then lint, then type check. If formatting fails
  it stops before lint. `pnpm exec vp check --fix` formats and applies lint
  autofixes. Flags go before file paths.
- Add dependencies with `pnpm add` / `pnpm add -D`; run package binaries with
  `pnpm dlx` or `pnpm exec`.
- A user who has the global `vp` installed can keep using it: for `dev`,
  `build`, `test`, and `run` it delegates to this project's installed
  `vite-plus`, so both CLIs run the same toolchain version.
