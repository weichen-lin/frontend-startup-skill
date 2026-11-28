# Vite+ skeleton, Node pin, pnpm settings

Vite+ is one toolchain over Vite 8, Vitest, Oxlint, Oxfmt, and tsrs (a Rust
port of the TypeScript 7 compiler, for type-aware lint and type check), with all
of their config in a single `vite.config.ts`. This preset uses only the
**project-local** CLI: the `vite-plus` devDependency, whose `vp` binary runs
through pnpm — `pnpm run <script>` for the scripts below, `pnpm exec vp <cmd>`
for one-offs. No global `vp` is needed.

Always use the latest Vite+: `pnpm create vite-plus` fetches the latest
`create-vite-plus`, which writes the latest `vite-plus` into the project. Never
pin an older one by hand. "Expected shape" below was checked against
`create-vite-plus` / `vite-plus` 1.8.0 (2026-11-24); a newer release may differ,
so compare the generated files against it rather than assuming.

The local CLI uses the Node and pnpm already active in the shell. `vp env`,
`vp upgrade`, and `vp implode` need the global CLI and are not available here —
do not call them.

## Create

SKILL.md §2 has already settled the location (non-empty target, enclosing
workspace, enclosing git repo); nothing here asks again except a file-name
collision in the non-empty flow.

If `<name>` already exists and is not empty, skip to "Create into a non-empty
directory" below. Otherwise run from `<parent>`; the project is created at
`<parent>/<name>`, and every later command in this skill runs from there:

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
- `--no-git` + a bare `git init` — the repo must exist before step 6 (the
  lefthook dry run stages files and needs a repository), but the one commit is
  made at the very end, after verification. Do not let the generator commit.
- `--approve-builds` — records approvals for the template's own build-script
  dependencies in pnpm's `allowBuilds` instead of leaving a half-built install.
- `--no-agent` / `--no-editor` — skip writing agent/editor config the user did
  not ask for.

If a flag is rejected, run `pnpm create vite-plus --help` and adapt. The
fallback closest to the docs uses the `vite` shorthand and passes `<name>` as
create-vite's positional target, from `<parent>` — keep every other flag; in
non-interactive mode Vite+ sets up its own hooks unless told `--no-hooks`:

```bash
pnpm create vite-plus vite --no-interactive --package-manager pnpm \
  --no-git --no-hooks --no-agent --no-editor --approve-builds \
  -- <name> --template react-ts
cd <parent>/<name>
git init
```

If that does not land in `<parent>/<name>` either, check
`pnpm create vite-plus --help` for how this version takes a target directory,
rather than guessing again. Drop a flag only if `--help` no longer lists it,
and say which.

After any fallback (here or in the non-empty flow below), check that the
generator neither set up hooks nor committed:

```bash
git config core.hooksPath     # must print nothing
git log --oneline 2>&1 | head -n 1   # must say there are no commits yet
```

If `core.hooksPath` prints a value, see "Check the config" in
`references/git-hooks.md`. If there is a commit and `.git` did not exist
before this step, `rm -rf .git && git init`.

### Create into a non-empty directory

Supported. The usual case is a directory that already holds the skill install
itself (`.agents/`, `.claude/`, `skills-lock.json`) or editor config. The
generator refuses a non-empty target ("Target directory … is not empty"), so
generate in a temporary directory and copy the result in, never overwriting
what was there. From `<parent>`:

```bash
tmp=$(mktemp -d)
(cd "$tmp" && pnpm create vite-plus vite:application --no-interactive \
  --directory <name> --package-manager pnpm --no-git --no-hooks --no-agent \
  --no-editor --approve-builds -- --template react-ts)

# 1. conflicts — any name the generator wrote that already exists
for f in $(ls -A "$tmp/<name>"); do [ -e "<name>/$f" ] && echo "conflict: $f"; done
```

- No conflicts → continue.
- `.gitignore` conflicts → after the copy, append the generated lines that are
  missing from the existing file; keep its own lines.
- Any other conflict (including `README.md`) → list it and ask before
  continuing — the one question SKILL.md §2 leaves for this step. Never
  overwrite silently. If the user keeps their own
  `README.md`, §3 of SKILL.md adds a project section to it instead of
  replacing it.

```bash
# 2. copy without node_modules (pnpm's symlinks are rebuilt by install)
rm -rf "$tmp/<name>/node_modules"
cp -Rn "$tmp/<name>/." <name>/      # -n: never overwrite an existing file
rm -rf "$tmp"
cd <name>
# machine-local file: ignore it now, before step 6's dry run runs `git add -A`
[ -e .claude/settings.local.json ] && printf '.claude/settings.local.json\n' >> .gitignore
pnpm install
```

Then `git init` only if `<name>/.git` does not already exist — an existing repo
is reused as-is. If the generator command needed the fallback flags above, use
them inside the `$tmp` subshell too, and run the post-fallback check. Continue
with "Expected shape".

Files that were there before are the user's. They go into the final commit with
everything else, except the machine-local `.claude/settings.local.json` ignored
above.

## Expected shape

What `create-vite-plus` 1.8.0 writes — compare, do not assume:

- `vite.config.ts` importing `defineConfig` and `lazyPlugins` from
  `'vite-plus'` — not `'vite'` — with `plugins: lazyPlugins(() => [react()])`.
  Keep `lazyPlugins`; later steps add their plugins inside that array.
- A `lint` block with `plugins`, `rules` (including
  `react/only-export-components`), `jsPlugins` (the `vite-plus` Oxlint plugin),
  and `options`. Keep all of it.
- `lint.options.typeAware` and `lint.options.typeCheck` both `true`. If either
  is missing, add it; it is what makes the `check` script a type check too.
- `index.html`, `src/`, `public/`, `tsconfig.json` (references only),
  `tsconfig.app.json`, `tsconfig.node.json`.
- `package.json`: `vite` and `vite-plus` in `devDependencies` as `"catalog:"`;
  scripts `dev`, `build` (`tsc -b && vp build`), `lint`, `preview`; and
  `devEngines.packageManager` pinning a pnpm version with `onFail: "download"`.
  Keep `devEngines` — when the user's pnpm differs, pnpm downloads the pinned
  one instead of failing. (It also makes `npm` refuse to run in the project,
  which is intended.)
- `pnpm-workspace.yaml` with a `catalog` holding the `vite` and `vite-plus`
  versions, and `overrides: { vite@*: "catalog:" }`.
- No `.node-version` (a different generator version may write one with a full
  version such as `26.12.1`; "Node 26 pin" below overwrites it either way).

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
before 11. Merge into the `pnpm-workspace.yaml` the generator wrote — keep its
`catalog` values and any `allowBuilds` entries it recorded. Final shape:

```yaml
catalog:
  vite: npm:@voidzero-dev/vite-plus-core@<as generated>
  vite-plus: <as generated>
  vitest: <vite-plus's own vitest dependency>   # added
overrides:
  vite@*: "catalog:"
  vitest@*: "catalog:"                          # added
allowBuilds:
  lefthook: false                               # added — explicit deny
```

- `overrides` — plugins and dependencies import `vite` / `vitest` directly even
  though the app imports `vite-plus`; these make them share Vite+'s single copy
  (two copies broke `instanceof` checks in Vite+ issue #1391, and split Vitest's
  mocks and `expect`). The generator already routes `vite` through the
  catalog; add `vitest` the same way. Its version is whatever `vite-plus`
  itself depends on — read it, do not guess. The read needs `node_modules`;
  the install is a no-op if the generator already installed:

  ```bash
  pnpm install
  node -p "require('./node_modules/vite-plus/package.json').dependencies.vitest"
  ```

  Do not derive the `vite` value from the `vite-plus` version: the core package
  has its own numbering (`vite-plus` 1.8.0 ships `vite-plus-core` 8.3.8001).
  If the generator did not write a catalog, copy `dependencies.vite` and
  `dependencies.vitest` from that same `package.json` verbatim into the
  catalog. When `vite-plus` is upgraded later, update all three catalog values
  from its new `package.json`.
- `allowBuilds` — pnpm 11 replaced `onlyBuiltDependencies` with this map. Write
  `lefthook: false` now: step 6's install then neither fails nor runs
  lefthook's `postinstall`, which would install the git hooks (see
  `references/git-hooks.md`). It must be `false`, not absent.
- `strictDepBuilds` defaults to `true`: any later install that reaches a
  dependency with an unreviewed build script fails with
  `ERR_PNPM_IGNORED_BUILDS`. Rule on each one listed — `true` only if it needs a
  native build to work, otherwise `false` — and say which you chose. Do not set
  `strictDepBuilds: false` to make the error go away.
- pnpm 12 also prints `Agent skills awaiting approval: … Run "pnpm approve"`
  on installs. That is about agent skills shipped in packages, not build
  scripts; it fails nothing. Ignore it.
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

and the matching `resolve.alias` in `vite.config.ts`. In the same edit, add the
parts of the final file that do not depend on a later step: `'dist/**'` in
both `lint.ignorePatterns` and `fmt.ignorePatterns` (a rerun after a failed
build must not lint or format the build output), and the `test.include` block.
The plugins, `routeTree.gen.ts`, and `lint.overrides` arrive in their own steps
(final file below).

Do **not** add `"baseUrl"`, even though shadcn's docs say to. TypeScript 7 —
which Vite+'s type-aware lint and type check run through tsrs — removed it: with
`baseUrl` present, `pnpm run check` fails with
`typescript(tsconfig-error): Invalid tsconfig … Option 'baseUrl' has been removed`
(seen on Vite+ 1.8.0). `paths` values starting with `./` resolve relative to
the tsconfig without it. If any tool adds `baseUrl` later, remove it.

## `vite.config.ts` — final shape

Each later step adds one piece. This is the file once all steps are done; merge
into what the generator wrote (keep its existing `lint` / `fmt` options and
rules) rather than replacing it wholesale.

```ts
import { fileURLToPath, URL } from 'node:url';

import tailwindcss from '@tailwindcss/vite';
import { tanstackRouter } from '@tanstack/router-plugin/vite';
import react from '@vitejs/plugin-react';
import { defineConfig, lazyPlugins } from 'vite-plus';

export default defineConfig({
  plugins: lazyPlugins(() => [
    // Must come before react() — the router docs make this a hard requirement.
    tanstackRouter({ target: 'react', autoCodeSplitting: true }),
    react(),
    tailwindcss(),
  ]),
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
  },
  lint: {
    // plugins, rules, jsPlugins: keep exactly what the generator wrote.
    ignorePatterns: ['dist/**', 'src/routeTree.gen.ts'],
    options: { typeAware: true, typeCheck: true },
    overrides: [
      {
        files: [
          'src/components/ui/**',
          'src/components/theme-provider.tsx',
          'src/routes/**',
        ],
        rules: { 'react/only-export-components': 'off' },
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
- `lazyPlugins` is the generator's; keep it and put every plugin inside its
  callback.
- `lint.overrides` is always added, in the step that creates the first of these
  files (router, step 3). `react/only-export-components` (Oxlint prints it as
  `react(only-export-components)`) warns when a file exports something other
  than components, because fast refresh then reloads the whole page. This
  preset always has such files, all generated or framework-shaped: shadcn's
  `button.tsx` (`buttonVariants`), the theme provider (`useTheme`), and every
  route file (`Route`). Rewriting them is not worth it, so the rule is off for
  exactly those paths and stays on everywhere else. Verified on Vite+ 1.8.0.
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
