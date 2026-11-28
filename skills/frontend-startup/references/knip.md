# knip — unused files, exports, dependencies

knip walks the module graph from the project's entry points and reports files
nothing imports, exports nothing uses, and `package.json` dependencies nothing
references. It is the last build step (after shadcn, Motion, and the git
hooks) because it judges the final file set.

## Install

```bash
pnpm add -D knip
```

Take the version it resolves. Add the script next to the others:

```jsonc
// package.json → scripts
"knip": "knip"
```

It stays its own script. `check` remains `vp check`; do not chain knip into it.

## `knip.json`

```json
{
  "$schema": "https://unpkg.com/knip@6/schema.json",
  "ignoreDependencies": ["lefthook"],
  "ignoreIssues": {
    "src/components/ui/**": ["exports", "types"]
  }
}
```

That is the whole config. knip's built-in plugins turn themselves on from
`package.json` and cover the rest of this preset with no entries
(checked on knip 6.48):

- **Vite+** — the `vite-plus`, Vite, and Vitest plugins all list `vite-plus` as
  an enabler, so `vite.config.ts` (importing from `'vite-plus'`) and
  `src/**/*.test.{ts,tsx}` are entry points even though `vite` / `vitest` are
  not direct dependencies.
- **TanStack Router** — route files under `src/routes/` and
  `src/routeTree.gen.ts` are entries; the `Route` exports are not reported.
- **CSS-only dependencies** — knip reads the `@import`s in `src/index.css`, so
  `tailwindcss`, `tw-animate-css`, `shadcn` (`shadcn/tailwind.css`), and
  `@fontsource-variable/geist` count as used. Remove one of those imports and
  its package is reported.
- **lefthook** — its plugin reads `lefthook.yml` (step 6), so the binaries
  the hook's `run` commands call count as used. lefthook itself does not; see
  the ignore below.

Do not add `entry`, `project`, `ignore`, or more `ignoreDependencies` unless a
real run reports something wrong. When one is needed, give it the narrowest pattern
that fixes that report, and add its reason under "Why each ignore" below.

### Why each ignore

- `ignoreDependencies: ["lefthook"]` — knip counts `lefthook` as used only when
  an installed `.git/hooks` script calls it or `CI` is set. This preset leaves
  the hook uninstalled (`references/git-hooks.md`) and has no script that calls
  lefthook, so without this entry knip reports it as an unused devDependency on
  the fresh scaffold and stops reporting it once the user installs the hook. The
  ignore covers that one package name and nothing else.
- `src/components/ui/**` → `exports`, `types` — shadcn components are vendored
  library code. `dropdown-menu.tsx` exports about fifteen parts and the scaffold
  uses four; `button.tsx` exports `buttonVariants`, which nothing uses yet. That
  export list is the component's API: trimming it breaks the next use of it and
  makes the file drift from upstream for later `shadcn add` updates. Only the
  export checks are off, and only there. A whole `ui/` file that nothing imports
  is still reported as an unused file, and everything outside `ui/` is checked
  in full.

## Check

```bash
pnpm run knip
```

It must exit 0 with no output. If it reports something:

- In the app code the steps wrote → the code is wrong. Fix the code; do not
  ignore the report.
- In a generated file outside `src/components/ui/` → say which file and what
  was reported, and ask before adding an ignore.
- `Unused dependencies` for a package a generator added → check whether a
  config file or CSS `@import` uses it before removing it.
