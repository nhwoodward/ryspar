<div align="center">
  <img src="./.github/readme/ryspar.svg" width="76" alt="">
  <h1>Ryspar</h1>
  <p><strong>A desktop workspace for your coding agents.</strong><br>
  Start a thread, review the diff and run tests in the same window.</p>
  <p>
    <a href="#a-search-for-yosemite">Walkthrough</a>
    &nbsp;·&nbsp;
    <a href="#supported-agents">Agents</a>
    &nbsp;·&nbsp;
    <a href="#download">Download</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/nhwoodward/ryspar/issues">Feedback</a>
  </p>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/readme/new-dark.png">
  <img src="./.github/readme/new-light.png" width="1220" alt="A new Ryspar thread in the Summit project, with the project’s other threads in the sidebar and the branch and agent selectors in the composer.">
</picture>

## A search for Yosemite

In Summit, a sample hiking app, typing `Mist` finds Mist Trail. Typing `Yosemite` finds nothing, even though the trail is in Yosemite National Park.

Open the project in Ryspar, choose an agent and start a thread.

> Let hikers search by park name as well as trail name.

Click **Review** on the reply. The diff opens beside the conversation, so you can see exactly what changed. The new line checks the park name and keeps the original trail match.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/readme/diff-dark.png">
  <img src="./.github/readme/diff-light.png" width="1540" alt="Ryspar showing two turns of the search conversation beside the Git diff for search.ts and two tests in search.test.ts.">
</picture>

_The Ryspar desktop app with a scripted conversation and a real Git diff._

Ask for a test in the same thread or hand it off to another agent. Run the tests in the terminal and try both searches. Now `yosemite` finds the trail and `Mist` still works.

## Supported agents

Choose a provider and model for each thread. Ryspar connects to the agents you’ve set up on your computer or SSH host.

<p align="center">
  <code>Claude&nbsp;Code</code> <code>Codex</code> <code>Cursor</code> <code>Devin</code> <code>Factory&nbsp;Droid</code>
  <code>Antigravity</code> <code>Grok&nbsp;Build</code> <code>Oh&nbsp;My&nbsp;Pi</code> <code>OpenCode</code> <code>Pi</code>
</p>

You don’t need a Ryspar account or subscription. Each provider sets its own model access, usage limits and pricing.

## Working in parallel

| Tool              | What you can do                                                                       |
| ----------------- | ------------------------------------------------------------------------------------- |
| **Git worktrees** | Fix a bug in a separate checkout while another agent works on a feature.              |
| **Activity**      | See which threads need an approval or an answer, then jump straight to them.          |
| **Mates** (Beta)  | Ask the Coordinator to delegate a task to a specialist, then review the result.       |
| **SSH**           | Connect to a Linux host or Mac. Your files, terminal and agents stay on that machine. |

## Download

Ryspar 2 is available for Macs with Apple silicon, Windows (x64) and Linux (x64). Download it from [ryspar.dev](https://ryspar.dev/download) or from [GitHub Releases](https://github.com/nhwoodward/ryspar/releases/latest), where you’ll also find the release notes.

The Windows installer isn’t signed, so Windows may show a warning before it runs. The source code isn’t public.

Have a workflow you’d like Ryspar to support? [Open an issue](https://github.com/nhwoodward/ryspar/issues/new) and tell us which agents you use and where you get stuck.

## Credits and license

- [Noah Woodward](https://github.com/nhwoodward) develops and maintains Ryspar.
- Ryspar is a fork of [Synara](https://github.com/Emanuele-web04/synara) by [Emanuele Di Pietro](https://github.com/Emanuele-web04).
- The [MIT license](LICENSE) carries the copyright notices of T3 Tools Inc., Emanuele Di Pietro and Noah Woodward.
- Third-party assets retain their own terms.
