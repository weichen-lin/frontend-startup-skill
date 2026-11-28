# Git hooks — lefthook

One pre-commit job: `pnpm exec vp check --fix` on the staged files, re-staging
whatever it fixed. Format, lint, and type check in one pass — the same tool the
`check` script runs.

The skill **configures** the hook and does **not install** it. After the
scaffold, `.git/hooks` holds only git's `*.sample` files and `core.hooksPath`
is unset; the user turns the hook on with `pnpm exec lefthook install`.

## Vite+ ships its own hooks — keep them off

Vite+ has a built-in hook system (`vp config` / `vp hooks enable` install a
dispatcher into `.vite-hooks` and set `core.hooksPath`; `vp staged` reads a
`staged` block). It and lefthook both want to own `.git/hooks`, and whichever
installs second silently wins or refuses. So:

- The project was scaffolded with `--no-hooks` (step 1).
- Never run `vp config` or `vp hooks enable`, in any form (`pnpm exec vp config`
  included).
- No `prepare` script at all (see below), so neither `vp config` nor
  `lefthook install` runs on install.
- No `staged` block in `vite.config.ts`.

## Install

`pnpm-workspace.yaml` already has `allowBuilds: { lefthook: false }` from
step 1. lefthook's `postinstall` runs `lefthook install`, which writes the
hooks into `.git/hooks` (and a stub `lefthook.yml` if none exists) — exactly
what this skill must not do. `false` is an explicit deny: pnpm skips the script
and the install succeeds. Leaving lefthook out of `allowBuilds` is not the same
— pnpm 11's `strictDepBuilds` then fails the install with
`ERR_PNPM_IGNORED_BUILDS`. The binary itself does not depend on the
`postinstall`. Lefthook's own docs still say `onlyBuiltDependencies` — that
setting was removed in pnpm 11; `allowBuilds` replaces it.

```bash
pnpm add -D lefthook
pnpm exec lefthook version      # the binary works without its postinstall
```

**No `prepare` script.** If the generator wrote one (e.g. `vp config`), delete
it. A `"prepare": "lefthook install"` would install the hooks on every root
`pnpm install` — including the one §4 Verify runs.

## `lefthook.yml`

If a `lefthook.yml` already exists (a stub from an earlier `postinstall`),
replace its whole content with:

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
  formatted too; `vp check --fix` accepts `.json` and `.css` paths as explicit
  arguments.
- `pnpm exec vp`, never bare `vp` — this preset has no global CLI, and Vite+'s
  project-local CLI guide says to prefix `vp` with the package manager's
  local-binary executor (`pnpm exec`) when the global CLI is absent.
- `--fix` comes before `{staged_files}`: `vp check` treats everything after the
  first path as arguments for the underlying tools (`vp check src/a.ts --fix`
  fails with `no such flag: --fix`).
- `stage_fixed: true` re-adds files the fix changed, so the commit contains the
  fixed content rather than leaving fixes unstaged.
- `exclude` keeps the generated route tree out, matching the `ignorePatterns`
  in `vite.config.ts`. lefthook takes it as a list; the dry run leaves
  `src/routeTree.gen.ts` out of `{staged_files}`.
- With paths, `vp check` type-checks only the files passed, not the whole
  project: a type error in an unstaged file does not fail the hook. That is
  fine here — §4 Verify runs a full `pnpm run check` before the commit, so the
  hook is a second gate, not the only one.

## Do not install the hooks

The skill ships the config (`lefthook.yml`) and leaves installation to the
user. Do not run `pnpm exec lefthook install`, and do not add anything that
runs it for you (`prepare`, `allowBuilds: { lefthook: true }`, a dry run
without `--no-auto-install`). §4 Verify checks that nothing got installed.

The user turns the hook on once, from the project root:

```bash
pnpm exec lefthook install
```

Say this in the final report, and put it in the project README's setup
section.

## Check the config

```bash
git config core.hooksPath           # must print nothing
```

If it prints a value, find where it comes from with
`git config --show-origin core.hooksPath`. `.vite-hooks` in the repo's own
config means Vite+'s hook setup ran — unset it with
`git config --unset core.hooksPath`. If it points somewhere the user set up
deliberately (a global hooks directory), leave it and mention that lefthook
will not take over until they change it.

Dry-run the job. `--no-auto-install` matters: without it, `lefthook run`
installs the hooks whenever `lefthook.yml` is newer than its last sync — which
it always is at this point:

```bash
git add -A && pnpm exec lefthook run pre-commit --no-auto-install
```

The `check` job must run, not report "skipped". A skip means the `glob` matched
no staged files — fix the glob rather than shipping a hook that never fires.
