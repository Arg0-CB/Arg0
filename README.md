<h1 align="center">
  Arg0
</h1>

<p align="center">
  <strong>Own Your Agent, Own Your Workflow.</strong>
</p>

<p align="center">
  <a href="https://github.com/Arg0-CB/Arg0"><img src="https://img.shields.io/github/stars/Arg0-CB/Arg0?style=flat&amp;label=%E2%98%85&amp;color=08C" alt="GitHub stars" /></a>
  <a href="https://www.arg0.app"><img src="https://img.shields.io/badge/website-arg0.app-08C?style=flat" alt="arg0.app" /></a>
  <a href="https://github.com/AkiraCheeckbox/arg0_releases/releases"><img src="https://img.shields.io/badge/download-latest-08C?style=flat" alt="Download the latest release" /></a>
  <a href="https://x.com/arg0_dev"><img src="https://img.shields.io/badge/X-000000?logo=x&amp;logoColor=white" alt="Follow Arg0 on X" /></a>
  <img src="https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux-4493F8?style=flat-square" alt="Supported platforms: macOS, Windows, and Linux" />
</p>

<h2 align="center">A shared workspace for humans and AI.</h2>

<p align="center">
  Arg0 is where humans and AI work on the <strong>same raw data</strong>: plain Markdown files.<br />
  No proprietary database, no lock-in to one agent. Write a task, hand it to any agent,<br />
  and keep the result as a file you own — forever readable, diffable, and yours.
</p>

<h3 align="center"><a href="https://www.arg0.app"><ins>Download Arg0</ins></a> &nbsp;·&nbsp; <a href="https://www.arg0.app/en/tasks-md"><ins>Read the docs →</ins></a></h3>

<!-- Hero image: drop a real screenshot at docs/assets/readme-hero.png and uncomment.
<p align="center">
  <img src="docs/assets/readme-hero.png" alt="Arg0 desktop app: a .tasks.md queue, an agent working on it, and the delivered result file" width="960" />
</p>
-->

## Why Arg0?

Most AI tools keep your work inside their own silo: their database, their agent, their history.
Arg0 takes the opposite bet.

- **The file is the source of truth.** Your tasks, workflows, and canvases are Markdown files on disk. Open them in any editor, version them with Git, take them anywhere.
- **Agents are interchangeable.** Arg0 talks to agents over ACP (Agent Client Protocol). Start a task with one agent, finish it with another. Switching models never means migrating your work.
- **Everything leaves a trace.** Every delivery is a file, linked from the task that asked for it. Months later, you can still follow *who did what, and what came out*.

## Features

- **`.tasks.md`** — a prompt queue that stays as a ledger. Check a box and the state changes; results come back as files, linked with `result:`. If an agent needs you, the task says **Needs You** instead of stalling.
- **`.workflow.md`** — automations, triggers, and schedules in plain Markdown, writing back into the same ledger.
- **Any agent, via ACP** — Claude Code, Codex, Devin, and more. Swap agents mid-task; the work stays.
- **Mobile approvals** — answer Needs You and review results from your phone.
- **Local-first** — everything runs on your own machine, offline, on files you own. No account required to start.

## Roadmap

Arg0 is in private beta and under active development. Coming next:

- [ ] **Arg0 Cloud namespaces** — the same workspace, reachable and running while your laptop is closed.
- [ ] **Canvas live rendering** — `.canvas.md` + `.appmap.md` rendering your real running app, not a mock.
- [ ] **Bots & Bot Teams** — a bot dedicated to one job, or a team of bots with a coordinator.
- [ ] **Integrations** — GitHub, Slack, Jira, and Stripe as adapters to the same workspace.

## The formats

Arg0's formats are open and specified in the [BridgeMD](https://github.com/Arg0-CB/BridgeMD) repository (MIT License).

| File | What it is |
| --- | --- |
| `.tasks.md` | Your task queue and ledger: checkboxes for state, `agent:` for who, `result:` for what came out, `needs:` for what's blocking. |
| `.workflow.md` | Automations: triggers, schedules, and agent calls, declared in Markdown. |
| `.canvas.md` | Canvas layout: nodes and positions over your real files and running apps. |
| `.appmap.md` | The map of your app: screens, routes, navigation, and element IDs that the canvas renders from. |

## Supported agents

Any agent that speaks **ACP** can work in Arg0, including:

- Claude Code
- Codex
- Devin
- …and other ACP-compatible agents

You bring your own agent accounts and keys. Arg0 never charges for the agent's work itself — only for the place: sync, history, mobile relay, and cloud namespaces.

## Install

### Desktop — macOS, Windows, Linux

Download from [arg0.app](https://www.arg0.app), or grab a build from the [releases repository](https://github.com/AkiraCheeckbox/arg0_releases/releases).

### Mobile — iOS, Android

The Arg0 mobile app pairs with your desktop workspace: approvals, results, and chat on the go.

> Arg0 is currently in **private beta**. Features and formats may evolve; the files you create remain plain Markdown throughout.

## Community & Support

- **Bugs & feature requests** — [GitHub Issues](https://github.com/Arg0-CB/Arg0/issues) (please use the templates)
- **Questions & discussion** — [GitHub Discussions](https://github.com/Arg0-CB/Arg0/discussions)
- **Updates** — [@arg0_dev on X](https://x.com/arg0_dev)
- **Security issues** — see [SECURITY.md](.github/SECURITY.md)

## Contributing

See [CONTRIBUTING.md](.github/CONTRIBUTING.md). Issues and pull requests are welcome — for pull requests, please link the issue they address.

## License

The BridgeMD format specifications are released under the [MIT License](https://github.com/Arg0-CB/BridgeMD/blob/main/LICENSE). The Arg0 applications are distributed under their own terms; see [arg0.app](https://www.arg0.app).
