---
name: frontend-startup
description: Scaffold a new frontend project through a short interview — Node version manager, pure-SPA vs full-stack (Next.js), CSS approach, animation library, routing, plus lint/format, testing, and a component library with theming. Use when the user says "new frontend project", "scaffold a frontend", "start a React app", "/frontend-startup", or asks to set up a fresh web project from scratch.
---

# frontend-startup

Interview first, generate second. Never guess the stack — a scaffold you have to
undo costs more than the two minutes of questions.

## Flow

1. **Probe the environment** (no questions yet) — §1
2. **Run the interview** — §2, one `AskUserQuestion` batch, answers recorded
3. **Confirm the resolved stack** as a short table, then build — §3
4. **Verify** install → typecheck → lint → test → dev server — §4

Detail for each choice lives in `references/`. Read only the files the answers
select. Do not read all of them.

---

## 1. Probe the environment

Run before asking anything. Results become the *defaults* offered in the
interview, so the user is confirming reality rather than typing it in.

```bash
# version managers
command -v fnm nvm volta mise 2>/dev/null
# pinned versions, nearest first
cat .node-version .nvmrc 2>/dev/null
cat ~/.node-version ~/.nvmrc 2>/dev/null
node -v; npm -v
# package managers actually installed
command -v pnpm bun yarn 2>/dev/null
```

Rules:

- A `.node-version` / `.nvmrc` in the **target directory** wins.
- Otherwise fall back to `~/.node-version` — treat it as the user's house
  default and say so when offering it.
- `fnm` present → the generated project gets a `.node-version` file (fnm reads
  it natively) and the README documents `fnm use`.
- No manager at all → still write `.node-version` plus an `engines` field in
  `package.json`, and note that nothing enforces it locally.
- Package manager: prefer whatever is installed, in order `pnpm > bun > npm`.
  Ask only if two or more are present and the choice changes lockfile churn.

Details and edge cases: `references/node-setup.md`.

## 2. The interview

One `AskUserQuestion` call, batched. Fold the probe results into the option
descriptions ("detected fnm + Node 22.11.0"). Questions, in order:

| # | Question | Options |
|---|---|---|
| 1 | Node version + manager | detected pin (recommended) · latest LTS · pin manually |
| 2 | Pure frontend or full-stack? | Vite SPA · Next.js (App Router) · Astro (content-first) |
| 3 | CSS approach | Tailwind v4 · CSS Modules · vanilla-extract · plain CSS |
| 4 | Animation | Motion (ex-Framer Motion) · GSAP · none for now |
| 5 | Routing — **ask only if pure frontend** | TanStack Router · React Router hash · React Router browser · single page, no router |

Then a second batch (or extra questions in the same call, up to 4 per call) for
the always-on extras — these were requested as standard, so ask *which flavour*,
not *whether*:

| # | Question | Options |
|---|---|---|
| 6 | Lint + format | Biome (one tool, fast) · ESLint + Prettier (widest plugin support) |
| 7 | Testing | Vitest + Testing Library · add Playwright E2E on top · Vitest only, no DOM |
| 8 | Component library + theme | shadcn/ui + CSS-variable tokens · Base UI primitives · Radix primitives · headless, hand-rolled tokens |
| 9 | Styling convention — **ask only if Q8 was not shadcn** | CVA + `cn()` wrapper · tailwind-variants · plain `className` passthrough |

Skips that are correct, not lazy:

- Q5 is meaningless for Next.js and Astro — file-based routing is the answer.
- Q8's shadcn option requires Tailwind. If Q3 was not Tailwind, drop it from the
  option list rather than offering a combination that will not install.
- Q4 GSAP + React → `@gsap/react`'s `useGSAP` is mandatory, not optional. Note it
  in the confirmation table.
- If the user says "base ui" / "baseui" in free text, it is ambiguous — Base UI
  (`@base-ui-components/react`) and Uber's Base Web (`baseui`) are different
  libraries. Ask which before installing.
- Q9 is skipped for shadcn because its generated components already ship a CVA +
  `cn()` convention. For every other Q8 answer it is **required**, not optional:
  unstyled primitives with no agreed variant mechanism produce a different
  styling shape in every component. Scaffold one worked example of the chosen
  convention so the pattern is copyable rather than described.
- Q9's Tailwind-specific options only apply if Q3 was Tailwind. With CSS Modules
  or vanilla-extract, the equivalent question is answered by that library's own
  variant API (`styleVariants` for vanilla-extract) — pick it and say so instead
  of asking.

## 3. Build

Print the resolved stack as a table and start. Order matters — later steps
patch config the earlier ones write.

1. **Node pin** — write `.node-version`, add `engines` to `package.json`.
2. **Framework skeleton** — `references/nextjs.md`, `references/spa-vite.md`, or
   `references/astro.md`.
3. **CSS** — `references/css.md`.
4. **Routing** (SPA only) — `references/routing.md`.
5. **Component library + theme** — `references/ui-theme.md`. Includes the
   `cn()` helper, the token layer, and one worked component in the chosen
   styling convention.
6. **Animation** — `references/animation.md`.
7. **Lint / format / test** — `references/quality.md`.
8. **Project files** — `README.md` with the real commands for *this* stack,
   `.gitignore`, `.editorconfig`. Then `git init` + one initial commit.

Constraints while building:

- Use the framework's own generator (`create-next-app`, `create vite`,
  `create astro`) instead of hand-writing a skeleton. Pass flags to skip its
  prompts so nothing blocks.
- Pin nothing by hand that the generator pins for you.
- One commit at the end, message `chore: scaffold <stack>`. Do not push.
- Never overwrite an existing non-empty target directory without saying so and
  getting a yes.

## 4. Verify

A scaffold is done when it runs, not when the files exist.

```bash
<pm> install
<pm> run typecheck   # or: npx tsc --noEmit
<pm> run lint
<pm> run test        # non-watch: vitest run
<pm> run build
```

Then start the dev server in the background, hit it once, and report the real
status line. If any step fails, fix it before reporting — a broken scaffold is
the one thing this skill must never hand over. Report each command's outcome
plainly, including anything skipped and why.
