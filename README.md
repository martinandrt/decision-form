<p align="center">
  <img src=".claude-plugin/icon.png" width="88" alt="">
</p>

<h1 align="center">decision-form</h1>

<p align="center">
  <b>Stop answering seven questions buried in one chat message.</b><br>
  Your coding agent puts its open decisions into one page of tappable cards, on your laptop or your phone,
  and waits for your answers before it touches anything.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-plugin-1d6e77" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-1d6e77" alt="Agent Skill">
  <img src="https://img.shields.io/badge/dependencies-none-1d6e77" alt="No dependencies">
  <img src="https://img.shields.io/badge/license-MIT-1d6e77" alt="MIT license">
</p>

<p align="center">
  <img src="docs/demo.gif" width="340" alt="Filling a decision form on a phone: tap options, expand an explanation, type a custom answer, send">
</p>

## Install

```text
/plugin marketplace add martinandrt/decision-form
/plugin install decision-form@decision-form
```

Or copy `skills/decision-form` into `~/.claude/skills/`. Needs Python 3.10+ and a browser, nothing else.

## How it works

When the agent has three or more decisions for you, or is about to do something hard to undo, it builds a form
instead of a wall of text. You can also just say *"make me a decision form"*.

```mermaid
sequenceDiagram
    participant A as Agent
    participant F as Form page
    participant Y as You
    A->>A: write the questions as markdown, build one HTML page
    A->>F: start a tiny local server in the background
    A-->>Y: here is the link (laptop, or phone with --lan)
    Y->>F: tap through the cards, Send answers
    F->>A: answers.json saved, server exits
    A-->>Y: recap of what it will do, then does it
```

- Every card: the question, what is at stake (including the downside), the agent's recommendation, "Other".
- No server? Open the file, tap *Copy answers*, paste `1a 2c 3x: ask QA first` into the chat.
- One self-contained HTML file. No CDN, no tracking, nothing leaves your machine.
- Unanswered questions get asked about, never filled in with the agent's guess.

## Why not chat, or the built-in question tool?

|                            | Chat                | AskUserQuestion | decision-form |
| -------------------------- | ------------------- | --------------- | ------------- |
| Questions at once          | any, hard to track  | 1 to 4          | any, in waves from safe to irreversible |
| Recommendation + downside  | buried in prose     | short label     | on every card |
| Answer from your phone     | no                  | no              | yes |
| Record of what you decided | scrollback          | scrollback      | `.md` + `.answers.json` |

## Try it without an agent

```bash
git clone https://github.com/martinandrt/decision-form && cd decision-form
python3 skills/decision-form/scripts/serve_form.py examples/repo-cleanup.html --open
```

[`examples/new-cli-by-haiku.md`](examples/new-cli-by-haiku.md) is a form a fresh Claude Haiku wrote with nothing but
this skill. The card-writing rules and the Markdown format are in [`SKILL.md`](skills/decision-form/SKILL.md).

---

Built for my own work with Claude Code: about 130 forms since August 2026. MIT license.
