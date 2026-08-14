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

## What it does after

Generates with the framework's own CLI, wires the chosen pieces together in
dependency order, writes a stack-specific README, then verifies:
`install → typecheck → lint → test → build → dev server`. A scaffold that does
not run is not done. Ends with one `git init` + initial commit; never pushes.

## Install

Symlink or copy into your skills directory:

```bash
# user-wide
ln -s "$PWD" ~/.claude/skills/frontend-startup

# or per-project
mkdir -p /path/to/project/.claude/skills
ln -s "$PWD" /path/to/project/.claude/skills/frontend-startup
```

Then invoke with `/frontend-startup`, or just say "scaffold a new frontend
project".

## Layout

```
SKILL.md              interview flow + build order
references/
  node-setup.md       version managers, .node-version, package manager choice
  nextjs.md           create-next-app flags, server/client boundary
  spa-vite.md         Vite template, path alias, static-hosting caveat
  astro.md            content collections, island hydration
  css.md              Tailwind v4 @theme, CSS Modules, vanilla-extract
  routing.md          TanStack Router, React Router hash vs browser
  ui-theme.md         shadcn, Base UI, Radix, semantic tokens, dark mode
  quality.md          Biome, ESLint+Prettier, Vitest, Playwright
```

`references/` files are read on demand — only the ones the answers select.
