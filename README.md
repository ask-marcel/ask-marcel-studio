# Ask Marcel Studio

![Ask Marcel Studio: a desktop app of his own for Marcel. Early work, not released yet.](docs/preview.png)

**Early work. Not released yet: there is nothing to download.**

Ask Marcel Studio will be a desktop app of its own for Marcel. You choose an AI model and write in
one conversation, and he can read your Microsoft 365 mail, calendar and files.

> **Do you want to use Marcel today?** Go to [www.ask-marcel.com](https://www.ask-marcel.com). You
> do not need this repository.

## Run it from the source

This is for developers. You need a Mac, [Git](https://git-scm.com) and [Bun](https://bun.sh) 1.3 or
newer. It is not tested on Windows or Linux.

```bash
git clone https://github.com/ask-marcel/ask-marcel-studio.git
cd ask-marcel-studio
bun install
bunx --bun install-electron
bun run dev
```

The fourth line downloads about 124 MB. When the window opens, add an AI model in Settings: with an
API key, or with your Claude plan.

**Be careful:** the agent in the app can run commands on your computer and does not ask first. The
app blocks some dangerous ones, but not all. [Read what it blocks](docs/HOW-IT-WORKS.md#guardrails).

## More

- [How it works](docs/HOW-IT-WORKS.md): models, skills, what runs by itself
- [Develop](docs/DEVELOP.md): scripts, layout, tests, packages for the Mac
- [The first plan](docs/PLAN.md)

## The Ask Marcel family

| Repository | For whom | What it is |
|:---|:---|:---|
| [ask-marcel](https://github.com/ask-marcel/ask-marcel) | Everybody: start here | The teammate who prepares your Microsoft 365 work |
| [ask-marcel-office-cli](https://github.com/ask-marcel/ask-marcel-office-cli) | Developers of AI agents | Microsoft 365 on the command line, for AI agents |
| [ask-marcel-office-sync](https://github.com/ask-marcel/ask-marcel-office-sync) | Developers, power users | Your Microsoft 365 as Markdown files, on your computer |
| [ask-marcel-landing-page](https://github.com/ask-marcel/ask-marcel-landing-page) | Contributors | The website [www.ask-marcel.com](https://www.ask-marcel.com) |

## Licence and security

[MIT](LICENSE). Did you find a security problem? [Report it in private](SECURITY.md).
