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
