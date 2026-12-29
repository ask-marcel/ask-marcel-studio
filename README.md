# Ask Marcel Studio

A personal desktop AI studio: add models, add skills, and talk to one agent that always has
your Microsoft 365 in reach. A radically simplified Cherry Studio, stripped to three surfaces.

Electron + React, MIT licensed. Built to the atelier engineering standard.

> **Status: M10 complete — the app an office employee can actually live in.** Add a provider in
> settings and you get a working agent conversation: replies as markdown, tool calls labelled in
> plain words ("Reading your last 5 emails") rather than by tool name, delegated helpers showing
> their steps, a transcript that survives switching away mid-answer, and a Stop button. The sidebar
> marks which conversations are thinking and which have a reply you have not read. Attach files with
> the + button or by dropping them anywhere on the conversation; type `/` to invoke a skill by name;
> pick a different model per conversation when you have more than one, and a new conversation
> opens on the last model you picked.
>
> Settings is where the rest lives: models (an API key, an OpenAI-compatible endpoint, or your Claude
> plan), skills (editable, including the built-in ones, with the
> original a click away), the helpers the agent delegates to, your email signature and writing voice,
> what the app remembers about your own vocabulary, and Microsoft 365, where you can switch off whole
> areas the agent may not touch. A dot beside Settings says whether your sign-in is actually working.
>
> The agent's shell is guarded: it cannot delete outside the conversation's own folder, touch the
> machine, or sign in to Microsoft 365 on your behalf. Only packaging (M6) is not built yet. See
> `docs/PLAN.md` for the milestone plan and `.claude/PLAN.md` for the current run.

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

## OpenAI-compatible providers

An `openai` provider does not talk to the model directly. The main process runs a loopback
gateway that speaks Anthropic's wire protocol to the agent and translates to the OpenAI API:

```
agent subprocess ──Anthropic wire──▶ gateway (127.0.0.1, OS-assigned port)
                                       └──OpenAI wire──▶ your endpoint
```

The agent never sees your provider's key — it authenticates to the gateway with a per-run key,
and the real credentials stay in the main process. The gateway starts on the first turn that
needs it, so an Anthropic-only setup never opens a socket.

### Google Gemini

Gemini has no Anthropic-compatible endpoint, so it is added as an `openai` provider pointed at
Google's OpenAI compatibility layer:

| Field | Value |
|:---|:---|
| Kind | OpenAI compatible |
| Base URL | `https://generativelanguage.googleapis.com/v1beta/openai` |
| API key | a Google AI Studio key |
| Models | bare ids, no `models/` prefix: `gemini-3.6-flash`, `gemini-2.5-pro` |

`v1beta` is not optional: `/v1/openai/chat/completions` is a 404.

Two things about that endpoint are handled for you, and both are worth knowing if you point
this app at another Google-backed address. Google omits the `index` field on streamed tool
calls that the stock OpenAI provider requires, which is why the gateway is built on
`@ai-sdk/openai-compatible`; and Gemini rejects JSON Schema keywords the agent's own tools
use (`$schema`, `additionalProperties`, and four more), which is why every tool schema is
trimmed on the way past by `src/shared/gateway/sanitise-tool-schema.ts`.

A third thing is handled the same way. Gemini 3 refuses a turn that replays a tool call
without the thought signature it minted with it, and the Anthropic wire format the gateway
speaks internally has nowhere to carry one. The gateway remembers each signature by tool call
id and puts it back on the way out (`src/shared/gateway/thought-signatures.ts`); a call it
never saw signed, after a restart or a resumed conversation, goes out with the dummy Google
documents for exactly that case.

## Trying it without an API key

Two stand-in endpoints let the whole thing be exercised with no credentials. Everything except
the model is real: real SDK, real agent subprocess, real tool execution, real IPC.

```bash
# an Anthropic stand-in, for the agent path
node scripts/fake-anthropic.mjs   # prints FAKE_PORT <port>
# an OpenAI-compatible stand-in, for the gateway path
node scripts/fake-openai.mjs      # prints FAKE_OPENAI_PORT <port>

bun run dev   # add a provider with baseUrl http://127.0.0.1:<port> and any key
```

Both answer the first turn with text plus a `Bash` tool call, and the second (once they see the
tool result) with a closing line — so a full tool round trip runs end to end.

## How a setting reaches disk

Worth knowing before changing the stores, because the split is deliberate:

```
settings screen → draftsToSettings (lib) → IPC → settings-store (shell)
                                                   ├── validateSettings   (pure, src/shared)
                                                   ├── seal via safeStorage  ← the ONLY place
                                                   └── writeJsonFileAtomic   keys are encrypted
```

The pure core never sees a plaintext key and never imports electron, which is what keeps it in
the 100% coverage tier. On disk an API key is `{"enc":"…"}`, never the key itself.

## Testing

`bun test` covers **pure modules only**. The Bun test runner has no Electron runtime, so a test
importing `electron` crashes it. Logic that deserves a test therefore lives in `src/shared/**`
or in a named pure module that never imports electron.

`bun run test` runs them in random order (`bun test --randomize`, atelier rule 36), as do the hook,
CI and Stryker. A red run prints its seed, and `bun test --randomize --seed=<n>` replays it. A
test that only passes after another one is a defect, not a flake.

Lint also holds the tiers apart (atelier rule 37): `src/shared` imports no other tier and no
electron, `main` and `preload` see `shared` only, the renderer never imports `main` or `preload`,
and no production file imports `src/test-helpers`. Inside the design system, atoms never import
molecules or organisms, and molecules never import organisms.

Design-system components under `src/renderer/src/components/**` are deliberately not unit-tested:
they are prop-in/JSX-out by construction (atelier rule 21) and are verified by lint and review.

## Contributing

This repo follows the [atelier](.claude/skills/atelier) standard. Before changing anything:

- `.claude/PLAN.md` — the current plan; resume from its first unchecked step.
- `.claude/LESSONS.md` — append-only memory. Several non-obvious traps are recorded there
  (the vite/plugin-react peer triangle, the `.mjs` preload path, Stryker's incremental cache).
- Commits are Conventional Commits, enforced by a hook. Run `git config core.hooksPath .githooks`
  once per clone.
- Every push runs the hook's gates again on GitHub (`.github/workflows/ci.yml`), on a fresh
  frozen-lockfile install and as a user that is not root: identity, package.json, gitleaks over
  every commit, tests, strict lint, typecheck and coverage. Each commit the push added is checked
  for size, a Conventional message and not being a merge commit, so `--no-verify` skips nothing
  for long. Mutation runs only in the hook, since it takes minutes a file.
- `main` stays linear (atelier rule 38): a branch lands by rebase or fast-forward, never a merge
  commit, and the same day it was cut. The size cap is at most 10 files and 300 lines a commit;
  test lines don't count toward the 300, and `bun.lock` and `.agents/skills/**` don't count at
  all, so a dependency or skill refresh lands without a bypass.
- Every Monday, `.github/workflows/audit.yml` runs `bun audit --audit-level=high` on the
  lockfile, so an advisory against a package nobody touched still turns up. Run `bun audit`
  locally for the moderate and low ones too.
