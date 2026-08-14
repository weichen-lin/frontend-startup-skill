# Node version + package manager

## Reading the environment

```bash
command -v fnm nvm volta mise 2>/dev/null
cat .node-version .nvmrc 2>/dev/null      # target dir — highest priority
cat ~/.node-version ~/.nvmrc 2>/dev/null  # user's house default
node -v; npm -v
command -v pnpm bun yarn 2>/dev/null
```

Read `command -v`'s **stdout lines**, not its exit code — with several names it
exits non-zero if *any* one is missing, so `command -v pnpm bun yarn || echo none`
prints the found paths and then wrongly claims none.

Precedence for the version to offer as default:

1. `.node-version` or `.nvmrc` in the target directory
2. `~/.node-version` or `~/.nvmrc` — say "your home default" when offering it
3. Current `node -v`
4. Latest LTS, if nothing above resolves

## Which file to write

Always write `.node-version` in the new project. It is the widest-read format:
fnm, volta, mise, asdf, Netlify, and Vercel all honour it. `nvm` needs `.nvmrc`
— if `nvm` is the only manager found, write both files with the same content.

```
22.11.0
```

Plus an `engines` field, which npm/pnpm enforce on install:

```json
{
  "engines": { "node": ">=22.11.0" }
}
```

`packageManager` pins the package manager for Corepack — add it when the choice
was pnpm or yarn:

```json
{
  "packageManager": "pnpm@9.15.0"
}
```

## Per-manager notes

| Manager | Auto-switch on `cd` | Command to document in README |
|---|---|---|
| fnm | yes, with `--use-on-cd` in the shell hook | `fnm install && fnm use` |
| nvm | only via shell hook the user must add | `nvm install && nvm use` |
| volta | yes, always | `volta pin node@22` (writes to package.json, not .node-version) |
| mise | yes | `mise install` |
| none | — | note that `.node-version` is documentation only |

Volta is the exception worth catching: it stores the pin inside `package.json`
under `volta`, so if volta is the detected manager, run `volta pin node@<ver>`
and skip hand-writing `.node-version`.

The user's shell here is **fish**. fnm's fish hook is:

```fish
fnm env --use-on-cd --shell fish | source
```

Do not add this to their config unprompted — mention it only if `fnm` is
installed but not auto-switching.

## Package manager choice

Order of preference when installed: `pnpm` > `bun` > `npm`. Reasons worth one
line each if the user asks: pnpm is disk-efficient and strict about phantom
deps; bun is fastest but a minority of postinstall scripts still assume npm;
npm always works.

Ask only when two or more are present. Once chosen, use it consistently — a
mixed `package-lock.json` + `pnpm-lock.yaml` repo is a real bug source.

Generator invocation differs:

```bash
# npm
npx create-next-app@latest my-app
# pnpm
pnpm create next-app my-app
# bun
bun create next-app my-app
```
