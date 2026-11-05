# Git hooks — lefthook

One pre-commit job: `pnpm exec vp check --fix` on the staged files, re-staging
whatever it fixed. Format, lint, and type check in one pass — the same tool the
`check` script runs.

## Vite+ ships its own hooks — keep them off

Vite+ has a built-in hook system (`vp config` / `vp hooks enable` install a
dispatcher into `.vite-hooks` and set `core.hooksPath`; `vp staged` reads a
`staged` block). It and lefthook both want to own `.git/hooks`, and whichever
installs second silently wins or refuses. So:

- The project was scaffolded with `--no-hooks` (step 1).
- Never run `vp config` or `vp hooks enable`, in any form (`pnpm exec vp config`
  included).
- Never put `vp config` in `prepare`.
- No `staged` block in `vite.config.ts`.

## Install

`pnpm-workspace.yaml` already has `allowBuilds: { lefthook: true }` from step 1.
Without it, pnpm 11's `strictDepBuilds` fails the install with
`ERR_PNPM_IGNORED_BUILDS`, because lefthook's `postinstall` (which installs the
hooks) is an unreviewed build script. Lefthook's own docs still say
`onlyBuiltDependencies` — that setting was removed in pnpm 11; `allowBuilds`
replaces it.

```bash
pnpm add -D lefthook
```

Add a `prepare` script so every `pnpm install` (re)installs the hooks. If the
generator already wrote a `prepare` script (e.g. `vp config`), replace it — the
value must be exactly this:

```jsonc
// package.json → scripts
"prepare": "lefthook install"
```

This is a project choice, not something lefthook's docs require: it makes hook
installation an explicit, visible step of every root install instead of relying
only on the dependency's `postinstall`. In environments with no `.git`
(some Docker builds) `lefthook install` fails — install there with
`pnpm install --ignore-scripts`, do not weaken the script.

## `lefthook.yml`

```yaml
pre-commit:
  jobs:
    - name: check
      run: pnpm exec vp check --fix {staged_files}
      glob: "*.{js,jsx,ts,tsx,mjs,cjs,mts,cts,json,css}"
      exclude:
        - src/routeTree.gen.ts
      stage_fixed: true
```

- The glob includes `json` and `css` so staged config and stylesheets get
  formatted too. Whether the check accepts those as explicit file arguments is
  not verified: if the dry run below shows it rejecting or erroring on a
  `.json` / `.css` path, narrow the glob to `"*.{js,jsx,ts,tsx,mjs,cjs,mts,cts}"`
  and say so.
- `pnpm exec vp`, never bare `vp` — this preset has no global CLI, and Vite+'s
  project-local CLI guide says to prefix `vp` with the package manager's
  local-binary executor (`pnpm exec`) when the global CLI is absent.
- `--fix` comes before `{staged_files}`: `vp check` treats everything after the
  first path as arguments for the underlying tools.
- `stage_fixed: true` re-adds files the fix changed, so the commit contains the
  fixed content rather than leaving fixes unstaged.
- `exclude` keeps the generated route tree out, matching the `ignorePatterns`
  in `vite.config.ts`. Unverified: the list form of `exclude` is assumed from
  lefthook ≥ 1.10.10's list-style `glob`. If lefthook rejects it, or the dry run
  below still passes `src/routeTree.gen.ts` to the check, check lefthook's
  `exclude` docs (lefthook.dev) and use the form they show.
- Whether the check type-checks the whole project or only the passed files is
  unverified. It does not matter for correctness here: §4 Verify runs a full
  `pnpm run check` before the commit, so the hook is a second gate, not the
  only one.

## Confirm it is live

```bash
pnpm install                        # runs prepare → lefthook install
git config core.hooksPath           # must print nothing
ls .git/hooks/pre-commit            # lefthook's hook script
```

If `core.hooksPath` prints a value, find where it comes from with
`git config --show-origin core.hooksPath`. `.vite-hooks` in the repo's own
config means Vite+'s hook setup ran. Unset it with
`git config --unset core.hooksPath` and rerun `pnpm exec lefthook install`. If it
points somewhere the user set up deliberately (a global hooks directory), stop
and ask — do not override it with `lefthook install -f`.

Dry-run the hook before the real commit:

```bash
git add -A && pnpm exec lefthook run pre-commit
```

The `check` job must run, not report "skipped". A skip means the `glob` matched
no staged files — fix the glob rather than accepting a hook that never fires.
