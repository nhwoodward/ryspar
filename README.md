<div align="center">
  <h1><img src="./.github/readme/ryspar.png" width="92" alt=""><br>Ryspar</h1>
  <p><strong>Switch coding agents. Keep the thread.</strong><br>
  A local-first workspace for your Git projects.</p>
  <p>
    <a href="#one-bug-two-agents">Workflow</a>
    &nbsp;·&nbsp;
    <a href="#supported-agents">Agents</a>
    &nbsp;·&nbsp;
    <a href="#release-status">Releases</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/nhwoodward/ryspar/issues">Feedback</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./.github/readme/workspace-mobile.svg">
    <img src="./.github/readme/workspace.svg" width="1200" alt="Illustrated Ryspar thread. Claude Code reproduces a mute bug, Codex fixes it, and the diff and two passing tests appear beside the conversation.">
  </picture>
</p>

## One bug, two agents

> I muted the player. When I refreshed the page, the music came back at half volume.

Imagine a listener opens this GitHub issue. In Ryspar, choose **Code review → Send to agent**. The issue opens in a draft thread, ready for your instructions.

1. **Reproduce it with Claude Code.** Ask for a failing test. The player saves `0` correctly, but reads it back as if the setting were missing.
2. **Hand the thread to Codex.** Ryspar passes along the task context and keeps the same checkout. Codex can run the failing test and change `saved || 0.5` to `saved ?? 0.5`.
3. **Check it yourself.** Read the diff, run both tests in the terminal and refresh the player in the browser. A new listener starts at 50%. A muted player stays silent.

The conversation, tools and changes stay together whether you use one agent or switch halfway through.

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

## Release status

**Ryspar is in development.** The source and desktop installers for macOS, Windows and Linux aren’t public yet.

Select **Watch → Custom → Releases** at the top of this repository to get notified when the first build is available. Installers and release notes will appear on [GitHub Releases](https://github.com/nhwoodward/ryspar/releases).

Have a workflow you’d like Ryspar to support? [Open an issue](https://github.com/nhwoodward/ryspar/issues/new) and tell us which agents you use and where you get stuck.

## Credits and license

- [Noah Woodward](https://github.com/nhwoodward) develops and maintains Ryspar.
- Ryspar is a fork of [Synara](https://github.com/Emanuele-web04/synara) by [Emanuele Di Pietro](https://github.com/Emanuele-web04).
- The [MIT license](LICENSE) carries the copyright notices of T3 Tools Inc., Emanuele Di Pietro and Noah Woodward.
- Third-party assets retain their own terms.
