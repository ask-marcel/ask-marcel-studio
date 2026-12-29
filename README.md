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

