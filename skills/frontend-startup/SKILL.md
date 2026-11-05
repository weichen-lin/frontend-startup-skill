---
name: frontend-startup
description: Scaffold a new React + TypeScript SPA on a fixed preset — Vite+ as a project-local devDependency (Vite, Vitest, Oxlint, Oxfmt; no global vp CLI needed), Node 26 LTS, pnpm, Tailwind CSS v4, TanStack Router (file-based) + TanStack Query, shadcn/ui on Base UI with dark mode, lefthook pre-commit, and optional Motion. Asks one question. Use when the user says "new frontend project", "scaffold a frontend", "start a React app", "/frontend-startup", or asks to set up a fresh web project from scratch.
metadata:
  version: "2.0.0"
---

# frontend-startup

The stack is decided. Do not offer alternatives, do not re-interview, do not
swap a tool because it seems a better fit — the value of a preset is that every
project comes out the same shape. The only open question is Motion.

## Flow

1. **Probe the toolchain** — §1, no questions yet, no target directory needed
2. **Ask, then check the target** — §2, one `AskUserQuestion`, then probe
   `<parent>/<name>`
3. **Print the stack table, then build** — §3, in order
4. **Verify, then commit** — §4

Each build step has one reference file; read it when you reach that step.
`<parent>` is the current directory unless the user named another; the
project is `<parent>/<name>`. `pnpm create vite-plus` runs from `<parent>`;
every command after it runs from `<parent>/<name>`.

No global `vp` CLI is required. Vite+ is the project's `vite-plus`
devDependency, run through pnpm: `pnpm run <script>`, or `pnpm exec vp <cmd>`
for one-offs. Never call a bare `vp` in a shell.

---

## 1. Probe the toolchain

```bash
node -v        # major must be 26
pnpm -v        # major must be >= 11 (pnpm-workspace.yaml uses allowBuilds)
```

- **Node is not 26** → tell the user to switch with their own version manager
  (the project's `.node-version` will say `26`), and stop. Do not install or
  switch Node yourself.
- **pnpm missing or older than 11** → tell the user to install or upgrade pnpm
  their usual way, and stop.
- A global `vp` is optional. If the user has one, it coexists: for `dev`,
  `build`, `test`, and `run` it delegates to the project's installed
  `vite-plus`. Do not ask them to install it.

## 2. Ask, then check the target

One `AskUserQuestion` call:

| Question | Options | Ask when |
|---|---|---|
| Project directory / name | `my-app` · Other | only if the user's message did not already name it |
| Add Motion for animation? | Yes — `motion` (`motion/react`) · No, CSS transitions only | always |

Nothing else is a question. A user who asks for Next.js, ESLint, Playwright, a
form library, or another router is asking for a different skill — say that this
preset does not cover it and stop, rather than half-bolting it on.

With `<name>` resolved, from `<parent>`:

```bash
ls -A <name> 2>/dev/null                       # missing or empty = fine
ls package.json pnpm-workspace.yaml 2>/dev/null   # in <parent>
```

- **`<name>` non-empty** → say what is in it and get an explicit yes before
  writing anything. Never overwrite silently.
- **A `package.json` / `pnpm-workspace.yaml` in `<parent>`** → create would
  join that workspace and inherit its package manager. Say so and confirm the
  location before creating.

## 3. Build

Print the resolved stack, then build:

| Layer | Choice |
|---|---|
| Toolchain | Vite+ (local `vite-plus`) — Vite 8, Vitest, Oxlint, Oxfmt, one `vite.config.ts` |
| Runtime / PM | Node 26 LTS (`.node-version`) · pnpm |
| App | React + TypeScript (create-vite `react-ts`) |
| CSS | Tailwind CSS v4 (`@tailwindcss/vite`) |
| Routing / data | TanStack Router file-based · TanStack Query via router context |
| UI | shadcn/ui on Base UI · CSS-variable tokens · `.dark` class · lucide-react |
| Animation | Motion — or none, per §2 |
| Git hooks | lefthook pre-commit → `pnpm exec vp check --fix` |

Order matters — later steps patch config that earlier ones wrote.

1. **Skeleton, scripts, Node pin, pnpm settings, `@/` alias, `git init`** —
   `references/vite-plus.md`
2. **Tailwind** — `references/tailwind.md`
3. **Router + Query** — `references/router.md`
4. **shadcn/ui, tokens, dark mode** — `references/ui-theme.md`
5. **Motion** (only if §2 said yes) — `references/animation.md`
6. **Git hooks** — `references/git-hooks.md`

Then replace the template's `README.md` with one for this project: the real
commands (`pnpm run dev`, `check`, `test`, `test:watch`, `build`, `preview`),
that no global CLI is needed, the Node 26 pin, and the SPA hosting snippets from
`references/router.md`. Snippets go in the README only — create a host file
only if the user named that host.

Constraints while building:

- Use the generators (`pnpm create vite-plus`, `shadcn init` / `add`) instead of
  hand-writing what they produce. Pass flags so nothing prompts.
- Pin nothing by hand that a generator pins for you, except the Node 26 pin
  (`.node-version` + `engines`) and the Vite+ `overrides` in vite-plus.md. Add
  dependencies with `pnpm add` / `pnpm add -D` and take the version it resolves.
- When a documented flag is rejected, run that tool's `--help`, adapt to the
  closest equivalent, and say what you changed. Do not guess a second time.
- Never run `vp config` or `vp hooks enable` (in any form) — lefthook owns the
  git hooks.

## 4. Verify, then commit

A scaffold is done when it runs, not when the files exist. From `<parent>/<name>`:

```bash
pnpm install
pnpm run check    # format + lint + type check; must pass with no --fix
pnpm run test     # single run, not watch
pnpm run build
```

Then start the dev server, request `/` once, report the status, and stop it by
port — `$!` may be a wrapper's PID rather than the server's:

```bash
pnpm exec vp dev --port 5173 --strictPort > "${TMPDIR:-/tmp}/vp-dev.log" 2>&1 &
for i in $(seq 1 30); do
  curl -fsS -o /dev/null -w '%{http_code}\n' http://localhost:5173/ && break
  sleep 0.5
done
lsof -ti:5173 | xargs kill; tail -n 20 "${TMPDIR:-/tmp}/vp-dev.log"
```

If `--port` / `--strictPort` is rejected, check `pnpm exec vp dev --help`; if
the server ends up on another port, use that port in both the `curl` and the
`lsof` kill.

If any step fails, fix it and rerun from that step before reporting — a broken
scaffold is the one thing this skill must never hand over.

Commit last, once everything above is green:

```bash
git config core.hooksPath          # must print nothing — see git-hooks.md
ls .git/hooks/pre-commit           # lefthook's hook must exist
git add -A
git commit -m "chore: scaffold <stack>"
```

`<stack>` is e.g. `vite-plus react tanstack shadcn`, plus `motion` if installed.
Exactly one commit; do not push. The commit runs through the lefthook
pre-commit (`pnpm exec vp check --fix` on every staged file) — that is why hooks
must be installed and `pnpm run check` clean first, or the hook blocks the commit or rewrites
files inside it. Confirm the hook output shows the `check` job ran, not
"skipped".

Report each command's outcome plainly, including anything skipped and why.
