---
name: frontend-startup
description: Scaffold a new React + TypeScript SPA on a fixed preset — Vite+ as a project-local devDependency (Vite, Vitest, Oxlint, Oxfmt; no global vp CLI needed), Node 26 LTS, pnpm, Tailwind CSS v4, TanStack Router (file-based) + TanStack Query, shadcn/ui on Base UI with dark mode, knip, lefthook pre-commit (configured, not installed), and optional Motion. Asks one design question (Motion); confirms the location only when needed. Use when the user says "new frontend project", "scaffold a frontend", "start a React app", "/frontend-startup", or asks to set up a fresh web project from scratch.
metadata:
  version: "2.1.0"
---

# frontend-startup

The stack is decided. Do not offer alternatives, do not re-interview, do not
swap a tool because it seems a better fit — the value of a preset is that every
project comes out the same shape. The only design question is Motion; the rest
of §2 only confirms where the project goes, and only when something there
needs it.

## Flow

1. **Probe the toolchain** — §1, no questions yet, no target directory needed
2. **Ask, then check the target** — §2, one `AskUserQuestion`, then probe
   `<parent>/<name>`
3. **Print the stack table, then build** — §3, in order
4. **Verify, then commit** — §4

Each build step has one reference file; read it when you reach that step.
`<parent>` is the current directory unless the user named another; the
project is `<parent>/<name>`. `pnpm create vite-plus` runs from `<parent>`
(or a temp dir, for a non-empty target); every command after it runs from
`<parent>/<name>`.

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
  their usual way, and stop. Any 11+ is enough: the generated `package.json`
  pins an exact pnpm in `devEngines` with `onFail: "download"`, so pnpm fetches
  that version itself inside the project.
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

If the user wants the project in the current directory itself ("here", "this
folder"), `<parent>` is its parent and `<name>` its basename.

With `<name>` resolved, from `<parent>`:

```bash
ls -A <name> 2>/dev/null                    # missing or empty = plain create
ls package.json 2>/dev/null                 # in <parent>
d=$(pwd -P); while :; do                    # pnpm-workspace.yaml in <parent> or any ancestor
  ls "$d/pnpm-workspace.yaml" 2>/dev/null; [ "$d" = / ] && break; d=$(dirname "$d")
done
git rev-parse --show-toplevel 2>/dev/null   # prints a path = <parent> is inside a git repo
```

All confirmations happen here, in one go, before §3 prints anything:

- **`<name>` non-empty** → supported; §3 build step 1 builds into it without
  overwriting anything (`references/vite-plus.md`, "Create into a non-empty
  directory").
  - Only skill / editor / OS leftovers (`.agents/`, `.claude/`,
    `skills-lock.json`, `.vscode/`, `.idea/`, `.DS_Store`, `.git/`) → say what
    is there and that it stays, then continue without asking.
  - Anything else → list it and get an explicit yes before writing anything.
    That yes covers keeping those files. If one of them has the same name as a
    file the generator writes (e.g. `README.md`, `package.json`), the copy step
    asks about that one collision — the only later question.
- **A `package.json` in `<parent>`, or a `pnpm-workspace.yaml` in `<parent>` or
  any ancestor** → create would join that workspace and inherit its package
  manager. Say so and confirm the location before creating.
- **`git rev-parse` printed a path** (and `<name>/.git` does not already exist)
  → `<parent>/<name>` gets its own `git init`, so it becomes a nested repo
  inside that one (the outer repo sees `<name>/` as untracked unless it ignores
  it). Say so and ask: continue with the nested repo, or pick a different
  `<parent>`. This preset always makes the project its own repo — scaffolding
  into the outer repo without `git init` is not supported, because the hook
  config and the §4 commit would land in the outer repo.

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
| Git hooks | lefthook pre-commit → `pnpm exec vp check --fix` (configured; the user installs it) |
| Dead code | knip — unused files, exports, dependencies |

Order matters — later steps patch config that earlier ones wrote.

1. **Skeleton, scripts, Node pin, pnpm settings, `@/` alias, `git init`** —
   `references/vite-plus.md`
2. **Tailwind** — `references/tailwind.md`
3. **Router + Query** — `references/router.md`
4. **shadcn/ui, tokens, dark mode** — `references/ui-theme.md`
5. **Motion** (only if §2 said yes) — `references/animation.md`
6. **Git hooks** (configure, do not install) — `references/git-hooks.md`
7. **knip** — `references/knip.md`

Then replace the template's `README.md` (or, if the user kept their own, add a
section to it) with one for this project: the real
commands (`pnpm run dev`, `check`, `knip`, `test`, `test:watch`, `build`,
`preview`), that no global CLI is needed, the Node 26 pin,
`pnpm exec lefthook install` once to turn on the git hooks, and the SPA hosting
snippets from
`references/router.md`. Snippets go in the README only — create a host file
only if the user named that host.

Constraints while building:

- Use the generators (`pnpm create vite-plus`, `shadcn init` / `add`) instead of
  hand-writing what they produce. Pass flags so nothing prompts.
- Always the latest Vite+ — take whatever `pnpm create vite-plus` resolves.
- Pin nothing by hand that a generator pins for you, except the Node 26 pin
  (`.node-version` + `engines`) and the `vitest` catalog entry + overrides in
  vite-plus.md (copied from `vite-plus`'s own dependencies, never guessed). Add
  dependencies with `pnpm add` / `pnpm add -D` and take the version it resolves.
- When a documented flag is rejected, run that tool's `--help`, adapt to the
  closest equivalent, and say what you changed. Do not guess a second time.
- Snippets show the target code, not its exact bytes. `pnpm exec vp check --fix`
  reformats every file it touches (Oxfmt: double quotes, its own wrapping), so
  later edits to an already-formatted file are structural — locate the import,
  JSX element, or config key by meaning, not by literal find-and-replace of the
  snippet text.
- Never run `vp config` or `vp hooks enable` (in any form) — lefthook owns the
  git hooks.

## 4. Verify, then commit

A scaffold is done when it runs, not when the files exist. From `<parent>/<name>`:

```bash
pnpm install
pnpm run check    # format + lint + type check; must pass with no --fix
pnpm run test     # single run, not watch
pnpm run build
pnpm run knip     # no unused files, exports, or dependencies
```

Then start the dev server, request `/` once, report the result, and stop it.
The port must be free first — otherwise `--strictPort` makes our server exit
and the `curl` would get an answer from someone else's process. Stop only what
this snippet started: `$!` is the `pnpm` wrapper, so `stop_tree` signals its
descendants (the server) and then it. Never kill by port. Works in bash and
zsh:

```bash
port=5173 log="${TMPDIR:-/tmp}/vp-dev.log"
stop_tree() { for c in $(pgrep -P "$1"); do stop_tree "$c"; done; kill "$1" 2>/dev/null; }
if lsof -nP -iTCP:$port -sTCP:LISTEN >/dev/null 2>&1; then
  echo "FAIL: port $port already in use, not started"
else
  pnpm exec vp dev --port $port --strictPort > "$log" 2>&1 &
  pid=$!
  result=FAIL
  for i in $(seq 1 30); do
    code=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:$port/)
    [ "$code" = 200 ] && { result="PASS (HTTP $code)"; break; }
    kill -0 $pid 2>/dev/null || break   # our server exited
    sleep 0.5
  done
  stop_tree $pid; wait $pid 2>/dev/null
  echo "dev server: $result"; tail -n 20 "$log"
fi
```

It must print `dev server: PASS (HTTP 200)`. On `FAIL: port … already in use`,
leave that process alone — set `port` to a free one (e.g. 5174) and rerun. If
`--port` / `--strictPort` is rejected, check `pnpm exec vp dev --help` and
adapt.

If any step fails, fix it and rerun from that step before reporting — a broken
scaffold is the one thing this skill must never hand over.

Confirm no git hook got installed along the way — both lines must print
nothing:

```bash
git config core.hooksPath
find .git/hooks -type f ! -name '*.sample'
```

If either prints something the scaffold created, find the cause in
`references/git-hooks.md` (an `allowBuilds` entry that is not `false`, a
`prepare` script, a dry run without `--no-auto-install`), fix it, remove the
hook with `pnpm exec lefthook uninstall`, and rerun both lines. If `.git`
existed before the scaffold, hooks that were already in it are the user's —
leave them and mention them.

Commit last, once everything above is green:

```bash
git add -A
git commit -m "chore: scaffold <stack>"
```

`<stack>` is e.g. `vite-plus react tanstack shadcn`, plus `motion` if installed.
Exactly one commit; do not push. Do not install the git hooks — the user does
that (`references/git-hooks.md`).

Report each command's outcome plainly, including anything skipped and why, and
end with: hooks are configured but not installed — run
`pnpm exec lefthook install` once to turn them on.
