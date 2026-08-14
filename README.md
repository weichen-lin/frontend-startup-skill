# frontend-startup

A Claude Code skill that scaffolds a new frontend project through a short
interview instead of guessing the stack.

## What it asks

1. **Node version + manager** — probes for `fnm` / `nvm` / `volta` / `mise`, reads
   `.node-version` in the target dir and falls back to `~/.node-version`
2. **Pure frontend or full-stack** — Vite SPA · Next.js App Router · Astro
3. **CSS** — Tailwind v4 · CSS Modules · vanilla-extract · plain CSS
4. **Animation** — Motion (ex-Framer Motion) · GSAP · none
5. **Routing** (SPA only) — TanStack Router · React Router hash · React Router
   browser · no router

Then, always: lint/format flavour (Biome or ESLint + Prettier), testing (Vitest +
Testing Library, optionally Playwright), and component library + theme tokens
(shadcn/ui · Base UI · Radix · hand-rolled).

Picking anything other than shadcn adds one more question — the **styling
convention** for those unstyled primitives (CVA + `cn()` · tailwind-variants ·
plain `className` passthrough) — and scaffolds one worked component in it. shadcn
skips the question because its generated files already carry that convention.

## What it does after

Generates with the framework's own CLI, wires the chosen pieces together in
dependency order, writes a stack-specific README, then verifies:
`install → typecheck → lint → test → build → dev server`. A scaffold that does
not run is not done. Ends with one `git init` + initial commit; never pushes.

## Install

The `skills` CLI needs Node >= 22.20.0.

```bash
# into one project — lands in ./.claude/skills/frontend-startup
npx skills add weichen-lin/frontend-startup-skill -a claude-code

# user-wide — lands in ~/.claude/skills/frontend-startup
npx skills add weichen-lin/frontend-startup-skill -a claude-code -g

# see what's in the repo without installing
npx skills add weichen-lin/frontend-startup-skill --list
```

Then invoke with `/frontend-startup`, or just say "scaffold a new frontend
project". A new session is needed for Claude Code to pick it up.

Do **not** symlink `~/.claude/skills/frontend-startup` at the skill-directory
level — Claude Code does not follow it, and the skill silently fails to appear
with no error anywhere. Install a real copy.

## Layout

```
skills/frontend-startup/
  SKILL.md            interview flow + build order
  references/
    node-setup.md     version managers, .node-version, package manager choice
    nextjs.md         create-next-app flags, server/client boundary
    spa-vite.md       Vite template, path alias, static-hosting caveat
    astro.md          content collections, island hydration
    css.md            Tailwind v4 @theme, CSS Modules, vanilla-extract
    routing.md        TanStack Router, React Router hash vs browser
    ui-theme.md       shadcn, Base UI, Radix, styling conventions, tokens, dark mode
    quality.md        Biome, ESLint+Prettier, Vitest, Playwright
```

`references/` files are read on demand — only the ones the answers select.

The `skills/<name>/` nesting is deliberate: the CLI copies the directory holding
`SKILL.md`, so a root-level `SKILL.md` would drag this README and everything else
into the installer's skills directory.

## Developing

`npx skills add` accepts a local path, so the full install path can be tested
before anything is pushed:

```bash
npx skills add ~/Desktop/frontend-startup --list
npx skills add ~/Desktop/frontend-startup --skill frontend-startup -a claude-code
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
