# Develop Ask Marcel Studio

## Requirements

- [Bun](https://bun.sh) 1.3+ (package manager and unit-test runner)
- macOS. The plan targets a mac build; nothing here is Windows- or Linux-tested.
- Node on `PATH`, for `bun run mutate` only. Stryker cannot run under Bun's runtime; it works
  because `bun run` delegates to real node. Everything else is Bun-only.
- Optional: `gitleaks` for pre-commit gate 4 (`brew install gitleaks`). The hook warns and
  continues without it.

Running the app needs no separate Node install: Electron ships its own runtime. It has no
postinstall, so `bun install` is fast and the ~124MB binary downloads on the first `bun run dev`
instead (about two minutes, once).

## Install and run

```bash
bun install     # electron downloads its binary lazily on first `dev`
bun run dev     # opens the app with renderer HMR
```

## Scripts

| Script | What it does |
|---|---|
| `bun run dev` | electron-vite dev server + launches Electron, renderer HMR |
| `bun run build` | production build into `out/` |
| `bun run start` | launch Electron against the production build |
| `bun run dist` | build + package an ad-hoc signed Intel (x64) macOS DMG into `release/` (see Packaging) |
| `bun run dist:arm64` | the same for Apple Silicon (arm64); run it on an Apple Silicon Mac |
| `bun run dist:dir` | the Intel build as an unpacked `.app` (faster; for a quick launch test) |
| `bun run test` | unit tests in random order (pure modules only — see Testing) |
| `bun run lint` | fast ESLint, 0 warnings tolerated |
| `bun run lint:strict` | adds type-aware rules (~25s); what pre-commit gate 6 runs |
| `bun run typecheck` | `tsc --noEmit` across both tsconfig projects |
| `bun run typecheck:node` / `typecheck:web` | one project each (main+preload+shared / renderer) |
| `bun run coverage` | per-tier coverage gate |
| `bun run mutate` | Stryker mutation testing (break threshold 90; needs node on PATH) |
| `bun run mutate:changed` / `mutate:staged` | mutation on changed / staged files |

Delete `reports/stryker-incremental.json` before trusting a mutation score you just tried to
improve: the incremental cache reports stale survivors after a test change.

## Packaging

There are two DMGs, one per Mac architecture: Intel (x64) and Apple Silicon (arm64). Each is
built on a Mac of that architecture, because the embedded Python runtime and its wheels are
fetched for the machine doing the build. They ride into the bundle as `extraResources`, and
the build stops if they are missing:

```bash
bun run fetch:python   # the embedded CPython runtime, into vendor/python/<triple>
bun run fetch:wheels   # the seed wheels, into vendor/wheels
bun run dist           # Intel: electron-vite build, then electron-builder --mac --x64
bun run dist:arm64     # Apple Silicon: the same with --arm64
```

Releases are built by GitHub instead (`.github/workflows/release.yml`). Push a tag that
matches the version in `package.json`, such as `v0.2.0`, and two runners build the DMGs in
parallel, `macos-15-intel` and `macos-15`, then attach both to a **draft** release. Check it
and publish it by hand. Started from the Actions tab, the same workflow only builds and
keeps the DMGs as run artifacts for 14 days, which is how a packaging change is tried
without a release.

The builds are **ad-hoc signed**, not notarised (no Apple Developer certificate on this
project). Apple Silicon will not run an arm64 app with no signature at all, so ad-hoc is the
floor. Gatekeeper still gates the first launch: right-click the app and choose Open once,
and macOS remembers it. For the same reason there is no silent autoupdate. The app checks
GitHub's latest release once a day and, when a newer one exists, shows a banner linking the
DMG for the Mac's own architecture; installing it is manual.

`asar: false` on purpose: the agent SDK spawns its own CLI, which wants real files, not an
archive. Windows is not built yet: the app has never run there. The running version shows
under the settings nav.

## Layout

```
src/shared/       pure kernel, zero electron imports, 100% coverage tier
src/main/         electron main process
  index.ts        composition root: reads userData + clock once, injects downward
  ipc/            channel wiring; every handler returns a Result
  services/store/ IO shells around the pure document modules in src/shared
src/preload/      contextBridge typed api — the renderer's only door to main
src/renderer/     React + Tailwind v4
  src/components/ design system (atoms, molecules, organisms): all styling lives here
  src/lib/        renderer logic (pure, tested — the 100% coverage tier)
  src/hooks/      React hooks (impure wiring; skipped tier, like components)
  src/render/     markdown + shiki rendering (app-side, injected into the design system)
  src/page/       page shells: own all state, carry no class strings
  src/styles/globals.css                            design tokens (@theme)
src/test-helpers/ test-only helpers; never imported by production code
scripts/          atelier gate scripts
.githooks/        pre-commit (9 gates) + commit-msg (Conventional Commits)
.github/          workflows: ci.yml (the hook's gates and the commit checks on every push), audit.yml (weekly),
                  release.yml (the two macOS DMGs, on a v* tag or by hand)
docs/PLAN.md      the full 7-milestone plan
.claude/          PLAN.md (current run), LESSONS.md (append-only memory)
```
