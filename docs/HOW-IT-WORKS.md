# How Ask Marcel Studio works

What the app does and why it is built this way. The front page is the [README](../README.md).

A personal desktop AI studio: add models, add skills, and talk to one agent that always has
your Microsoft 365 in reach. A radically simplified Cherry Studio, stripped to three surfaces.

Electron + React, MIT licensed. Built to the atelier engineering standard.

Add a provider in
settings and you get a working agent conversation: replies as markdown, tool calls labelled in
plain words ("Reading your last 5 emails") rather than by tool name, delegated helpers showing
their steps, a transcript that survives switching away mid-answer, and a Stop button. The sidebar
marks which conversations are thinking and which have a reply you have not read. Attach files with
the + button or by dropping them anywhere on the conversation; type `/` to invoke a skill by name;
pick a different model per conversation when you have more than one, and a new conversation
opens on the last model you picked.

Settings is where the rest lives: models (an API key, an OpenAI-compatible endpoint, or your Claude
plan), skills (editable, including the built-in ones, with the
original a click away), the helpers the agent delegates to, your email signature and writing voice,
what the app remembers about your own vocabulary, and Microsoft 365, where you can switch off whole
areas the agent may not touch. A dot beside Settings says whether your sign-in is actually working.

The agent's shell is guarded: the app refuses the usual delete commands outside the conversation's own
folder and the usual commands that change the machine, and the agent cannot sign in to Microsoft 365 on
your behalf. The guard has limits: see [Guardrails](#guardrails). The packages for the Mac are in
[DEVELOP.md](DEVELOP.md#packaging), and the first plan is in [PLAN.md](PLAN.md).

## Skills

Settings manages the agent's skills. A skill is a folder with a `SKILL.md` whose frontmatter
carries a `name` and a `description`; the whole folder is copied into
`<userData>/claude-config/skills/`, which is what the agent reads.

A skill you add applies from your **next message** — each turn spawns a fresh agent process, so
there is nothing to reload and no need to restart.

Microsoft 365 knowledge ships with the app as a built-in pack. A compact **core** loads into
every turn (what the read-only `ask-marcel-office` CLI is, how to route a question, and to send
you to Settings rather than trying to sign in itself), and two on-demand skills carry the deep
procedure: **answer-from-m365** (search, read mail, read documents, people) and
**draft-outlook-email** (prepare an unsent reply, forward, or new draft). A third piece, the
**m365-reader** subagent, reads one oversized artifact (a long deck, a many-sheet workbook, a
zip of scans) in full and hands back a summary, so the main conversation stays clear. The two
skills are re-seeded every launch (so they cannot be removed and an update ships the current
version); the earlier single `ask-marcel-office` skill is retired automatically on upgrade.

`node`, `npm`, and `npx` are on the agent's PATH too, with no Node install on the machine: the
app's own Electron binary runs as Node (`ELECTRON_RUN_AS_NODE`), and the bundled `npm` keeps its
global installs and cache inside the app's data folder. The shims are re-seeded every launch.

`python3` and `pip3` are there as well. The app bundles a standalone CPython (Astral's
python-build-standalone) and, on first launch, builds a private virtualenv under its data folder,
so the agent can crunch a CSV with nothing installed on the machine. Nothing is preinstalled into
it: naming a fixed set of libraries only implied a limit that does not exist, and the agent
installs whatever a task needs. The venv is rebuilt when the runtime version changes. Fetch the
runtime for local dev with `bun run fetch:python`.

Two things the panel does not show: the agent also gets the SDK's own bundled skills (code-review,
verify, run, and friends) via the `claude_code` preset, and your personal `~/.claude` skills are
deliberately **not** loaded — the app points the agent at its own config directory.

## What the app does on its own

Three things happen in the background, one at a time, and each skips itself when there is
nothing to do:

- **Your signature.** Fetched from your mailbox the first time you are signed in. Never
  overwritten once you have edited it.
- **Your writing voice.** Written once from your own sent mail, so a draft sounds like you.
- **What your words mean.** A conversation that has been quiet for five minutes is read for
  jargon, team members and people you deal with. Nothing is ever remembered without you
  confirming it: the app asks, one question at a time, when you are not mid-sentence.

All three are files in the agent's config folder, editable in Settings, and read back into every
turn.

## Guardrails

The agent has a real shell, which is what makes it useful and also what makes "tidy those files
up" a sentence worth thinking about. A hook checks every command before it runs and refuses the
few shapes that cannot be undone: deleting outside the conversation's own scratch folder, disk
and system tools, recursive permission changes, and anything computed inside a substitution that
mentions one of them. Deleting inside the workspace is the agent's own business.

**It does not stop everything.** It refuses the usual delete commands outside the folder. It does not
see a delete inside a script, for example a line of Python, and it does not see that `> file` empties a
file.

It also cannot sign you in to Microsoft 365: that browser window belongs to you, in Settings.

There is no approval dialog anywhere. A refusal has to be rare enough never to block ordinary
work, and the agent explains it to you in its own words and carries on.

## Running on your Claude plan

A provider of kind **Claude plan** runs the agent on your Claude subscription (Pro, Max, Team or
Enterprise) instead of an API key. It has no key and no address: pick the kind and press **Sign
in with Claude**.

The models fill themselves. Opened with no models while you are signed in, the provider asks
Claude Code for the list its own model picker offers (aliases like `opus`, `sonnet` and
`haiku`), through the SDK's `supportedModels()`, without sending a message; **Load models from
Claude Code** asks again. These are Claude Code's aliases, resolved by the bundled version to
the models it knows, so a newer model appears with an SDK upgrade; a full id typed by hand,
like `claude-sonnet-5`, stays in the list. Claude Code's `default` entry is left out: it only
means "no model set", and sent as a model it is refused.

The sign-in belongs to Claude Code, start to finish. The app launches the Claude Code binary the
agent SDK installs for this platform, the same one every turn runs, as `claude auth login
--claudeai`: Anthropic's own page opens in your browser, and Claude Code keeps what it gets in its
own keychain item. The app never reads, stores or relays the token. All it asks is `claude auth
status --json`, which names the account and the plan and carries no secret. That split is what
Anthropic's Claude Code terms ask of an app built on it: sign-in through Anthropic's own flow, and
no Claude credentials collected or intermediated by the app.

Three consequences worth knowing:

- Claude Code names its keychain item after `CLAUDE_CONFIG_DIR`, so the sign-in belongs to the
  account folder the app is open on, like the notes. It never touches the login your own terminal
  `claude` uses.
- A plan turn is built without `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`,
  `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_BASE_URL` or any `CLAUDE_CODE_USE_*` switch, whatever the
  app inherited, so a key exported in the shell that launched it cannot quietly take over the bill
  (`src/shared/session-env.ts`). On an alias it also leaves the `ANTHROPIC_DEFAULT_*_MODEL`
  variables to Claude Code: pinned to the alias, it would send the literal `"sonnet"`. A turn on a
  key or through the gateway drops them too, and gets back only the key and address it is meant
  to use.
- A plan model has no Test button: there is no key to try, and a real request would spend plan
  usage. A wrong model name shows up as an error on the first message instead.

Usage counts against your plan's limits, as `claude -p` does. Anthropic announced a separate
monthly Agent SDK credit for June 15, 2026 and paused it the same day; the
[Claude Help Center](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
says where that stands. If you ship this app to other people, running Claude Code inside a product
falls under Anthropic's Commercial Terms, see the
[Claude Code legal page](https://code.claude.com/docs/en/legal-and-compliance).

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
