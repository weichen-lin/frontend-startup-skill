# frontend-startup

A Claude Code skill that scaffolds a new React + TypeScript SPA on one fixed
preset. Every project comes out the same shape, so there is almost nothing to
ask.

## The stack

| Layer | Choice |
|---|---|
| Toolchain | [Vite+](https://viteplus.dev) as the project-local `vite-plus` devDependency — Vite 8, Vitest, Oxlint, Oxfmt, type check; one `vite.config.ts` |
| Runtime | Node 26 LTS, pinned in `.node-version` + `engines` |
| Package manager | pnpm 11+ (`allowBuilds`, catalog + `overrides` for `vite` / `vitest`) |
| App | React + TypeScript, from create-vite's `react-ts` template |
| CSS | Tailwind CSS v4 via `@tailwindcss/vite` |
| Routing | TanStack Router, file-based (`src/routes/`) |
| Data | TanStack Query, `QueryClient` passed through router context |
| UI | shadcn/ui on Base UI, CSS-variable tokens, `.dark` class dark mode, lucide-react |
| Git hooks | lefthook pre-commit → `pnpm exec vp check --fix` on staged files (configured, not installed) |
| Dead code | knip — unused files, exports, dependencies (`pnpm run knip`) |
| Animation | Motion (`motion/react`) — optional |

## What it asks

**Add Motion?** Yes or no — the only design question. The project directory is
asked only if you did not name it when invoking the skill. Beyond that it stops
to confirm the location only when something there needs it: a non-empty target
directory, an enclosing pnpm workspace, or an enclosing git repo (the project
would become a nested repo).

## Requirements

Node 26 and pnpm 11+ — nothing else. No global `vp` CLI is needed: Vite+ is a
devDependency of the generated project and runs through pnpm scripts
(`pnpm run dev`, `pnpm run check`, and the rest) or `pnpm exec vp <cmd>`. If you already
have the global CLI (`curl -fsSL https://vite.plus | bash`), it is optional and
coexists: for `dev`, `build`, `test`, and `run` it delegates to the project's
installed `vite-plus`.

## What it does

Checks that Node is 26 and pnpm is 11+, and stops with a clear message if not
(it never installs or switches Node for you). Then it generates with
`pnpm create vite-plus` and `shadcn init`, wires each layer in dependency order,
and verifies: `pnpm install → pnpm run check → pnpm run test → pnpm run build →
pnpm run knip → dev server`. A scaffold that does not run is not done. Ends
with one commit; never pushes. The lefthook config is in place but the skill
does not install the hook (`.git/hooks` holds only git's samples) — run
`pnpm exec lefthook install` once to turn it on.

## Status

The skill always uses the latest Vite+. v2.1.0 was checked with full scaffold
runs (create through commit, including the dev-server check) on
`create-vite-plus` / `vite-plus` 1.8.0 (2026-11-24), Node 26.13, pnpm 12.16,
knip 6.48 and lefthook 2.2.4: the generator's output, the `vitest` catalog
override, the lint override, the lefthook config (json/css paths, list-form
`exclude`, flag order) and the uninstalled-hook state. Not exercised by those
runs: the create fallback, the non-empty-directory flow (checked on 1.7.0),
and pnpm 11. Where a
flag is source-derived rather than documented, the skill tells the agent to
check `--help` and adapt.

## Install

The `skills` CLI needs Node >= 22.20.0.

```bash
# into one project — lands in ./.claude/skills/frontend-startup
npx skills add weichen-lin/frontend-startup-skill -a claude-code

# user-wide — lands in ~/.claude/skills/frontend-startup
npx skills add weichen-lin/frontend-startup-skill -a claude-code -g

# see what's in the repo without installing
npx skills add weichen-lin/frontend-startup-skill --list

# pin a release instead of tracking main
npx skills add weichen-lin/frontend-startup-skill@v2.1.0 -a claude-code -g
```

Then invoke with `/frontend-startup`, or just say "scaffold a new frontend
project". A new session is needed for Claude Code to pick it up.

### Versions

Releases are semver git tags; `metadata.version` in `SKILL.md` mirrors the
latest one (informational only — no tool reads it). An unpinned install tracks
`main`; installs are copies, so rerun `npx skills add` (or `npx skills update`)
to pick up changes.

| Tag | What it is |
|---|---|
| `v2.1.0` | Tracks Vite+ 1.8: `vitest` override via the generator's pnpm catalog, `lazyPlugins`, `react/only-export-components` override always added (rule off for `ui/`, the theme provider, `routes/`), hooks configured but left for the user to install (`allowBuilds: { lefthook: false }`, no `prepare` script), knip added, scaffolding into a non-empty directory. |
| `v2.0.0` | Fixed Vite+ preset, one question. **Breaking:** Next.js, Astro and the multi-stack interview are gone. |
| `v1.0.0` | Interview-driven scaffold: Vite SPA / Next.js / Astro, CSS, routing, lint, test and component-library choices. |

To stay on the old interview flow:

```bash
npx skills add weichen-lin/frontend-startup-skill@v1.0.0 -a claude-code -g
```

Do **not** symlink `~/.claude/skills/frontend-startup` at the skill-directory
level — Claude Code does not follow it, and the skill silently fails to appear
with no error anywhere. Install a real copy.

## Layout

```
skills/frontend-startup/
  SKILL.md            probe, the Motion question + location checks, build order, verify + commit
  references/
    vite-plus.md      create flags, scripts, Node 26 pin, pnpm settings + overrides, @/ alias, final vite.config.ts
    tailwind.md       Tailwind v4 plugin, entry CSS, reduced-motion baseline
    router.md         TanStack Router file-based + Query via context, SPA hosting caveat
    ui-theme.md       shadcn on Base UI, tokens, ThemeProvider dark mode, mode toggle, smoke test
    animation.md      Motion, MotionConfig reduced motion (only if chosen)
    git-hooks.md      lefthook pre-commit (configured, not installed), keeping Vite+'s own hooks off
    knip.md           knip config, what its plugins cover, why each ignore
```

Each build step maps to one reference file, read when that step is reached.

The `skills/<name>/` nesting is deliberate: the CLI copies the directory holding
`SKILL.md`, so a root-level `SKILL.md` would drag this README and everything else
into the installer's skills directory.

## Developing

`npx skills add` accepts a local path, so the full install path can be tested
before anything is pushed:

```bash
npx skills add <path-to-clone> --list
npx skills add <path-to-clone> --skill frontend-startup -a claude-code
```

Run the second one inside a throwaway directory and inspect
`.claude/skills/frontend-startup/` — it should contain `SKILL.md` and
`references/`, nothing else.

Dogfooding this repo on itself is the fastest loop — install into the repo's own
`.claude/skills/` (gitignored) rather than user-wide, so the skill is live in the
session you are already editing in:

```bash
rsync -a --delete skills/frontend-startup/ .claude/skills/frontend-startup/
```

Because installs are copies, that resync plus a **new session** is needed before
any edit takes effect.

Two failure modes worth knowing when a skill does not show up:

- The skill directory is a symlink — Claude Code will not follow it.
- The `skills` CLI wrote to `.agents/skills/` and nothing mirrored it into
  `.claude/skills/`. Pass `-a claude-code` so it targets the right place.
