<h1 align="center">Hi, I'm Engin 👋</h1>

<p align="center">
  📍 Malatya, Türkiye · part-time dev · vibecoder<br/>
  I build free, open-source tools for <b>streamers</b>, <b>AI coding agents</b> and <b>LLM apps</b>,<br/>
  in TypeScript, C#, C++, Python and plain HTML.<br/>
  <sub>Yayıncılar, yapay zeka ajanları ve LLM uygulamaları için ücretsiz açık kaynak araçlar.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/HTML%2FCSS-E34F26?logo=html5&logoColor=white" alt="HTML/CSS"/>
  <img src="https://img.shields.io/badge/all%20projects-MIT-brightgreen" alt="MIT"/>
</p>

---

## 🎥 For streamers

Free, no signup. Open the link, set it up, paste it into OBS.

| | What it does | Try it |
| --- | --- | --- |
| **[Overlay Wizard](https://github.com/z00mggwp/obs-overlay-wizard)** | Answer 5 questions, get a full matching stream pack: Starting Soon (with countdown), BRB, Ending, Gameplay and Just Chatting. One-click import into OBS. | [**Open →**](https://z00mggwp.github.io/obs-overlay-wizard/) |
| **[nowplaying-overlay](https://github.com/z00mggwp/nowplaying-overlay)** | Shows the song you're playing (Spotify, Apple Music, YouTube, TIDAL…) on stream with cover art. No API keys. `C#` | [Download](https://github.com/z00mggwp/nowplaying-overlay/releases) |
| **[stream-chat-overlay](https://github.com/z00mggwp/stream-chat-overlay)** | Twitch chat on stream with 7TV, BTTV and FFZ emotes, five styles, bot and `!command` filters. | [**Open →**](https://z00mggwp.github.io/stream-chat-overlay/) |
| **[chess-stream-overlay](https://github.com/z00mggwp/chess-stream-overlay)** | Live Chess.com and Lichess rating, W/L/D and streak for chess streamers. | [**Open →**](https://z00mggwp.github.io/chess-stream-overlay/) |
| **[storyreel](https://github.com/z00mggwp/storyreel)** | Turns a story into ready-to-post vertical videos: AI voice, word-by-word captions, animated scenes, Part 1/2/3. `Python` | [Repo](https://github.com/z00mggwp/storyreel) |

## 🤖 For AI coding agents (Claude Code, Cursor, Copilot…)

| | What it does | |
| --- | --- | --- |
| **[mcp-skim](https://github.com/z00mggwp/mcp-skim)** | Local MCP server that cuts agent token usage: file outlines, symbol lookup, compact search, log compression. | [![npm](https://img.shields.io/npm/v/mcp-skim?label=npm)](https://www.npmjs.com/package/mcp-skim) |
| **[skillcheck](https://github.com/z00mggwp/skillcheck)** | Lints and security-checks Agent Skills before you install them: pipe-to-shell, secrets, prompt injection, broken refs. GitHub Action included. | [![npm](https://img.shields.io/npm/v/agent-skillcheck?label=npm)](https://www.npmjs.com/package/agent-skillcheck) |
| **[mcp-probe](https://github.com/z00mggwp/mcp-probe)** | Health-checks any MCP server (stdio or HTTP) and tells you how many tokens its tools cost. | |
| **[agentrules](https://github.com/z00mggwp/agentrules)** | One `.rules/` folder → AGENTS.md, CLAUDE.md, Cursor, Copilot, Windsurf, Cline and Gemini rules, kept in sync. | |
| **[agent-lessons](https://github.com/z00mggwp/agent-lessons)** | MCP server that lets agents remember lessons from past mistakes. | [![npm](https://img.shields.io/npm/v/agent-lessons-mcp?label=npm)](https://www.npmjs.com/package/agent-lessons-mcp) |

## 🧩 Libraries for LLM apps

| | What it does | |
| --- | --- | --- |
| **[json-salvage](https://github.com/z00mggwp/json-salvage)** | Repairs broken JSON from LLMs and validates it against a schema, fully typed. | [![npm](https://img.shields.io/npm/v/json-salvage?label=npm)](https://www.npmjs.com/package/json-salvage) |
| **[logcloak](https://github.com/z00mggwp/logcloak)** | Masks personal data and secrets in logs and prompts: emails, cards, IBAN, TCKN, API keys. | [![npm](https://img.shields.io/npm/v/logcloak?label=npm)](https://www.npmjs.com/package/logcloak) |
| **[strip-think](https://github.com/z00mggwp/strip-think)** | Removes `<think>` reasoning blocks from model output, streaming-safe. | [![npm](https://img.shields.io/npm/v/strip-think?label=npm)](https://www.npmjs.com/package/strip-think) |

## 🛠️ Command line

| | What it does | |
| --- | --- | --- |
| **[diskhog](https://github.com/z00mggwp/diskhog)** | Find what is eating your disk in seconds. Multi-threaded, Windows / Linux / macOS, single binary. `C++17` | [Releases](https://github.com/z00mggwp/diskhog/releases) |

```ts
import { parse, s } from 'json-salvage';
const user = parse(llmOutput, s.object({ name: s.string(), age: s.number() })); // typed & valid

import { mask } from 'logcloak';
mask('ali@example.com paid with 4111 1111 1111 1111'); // "[EMAIL] paid with [CARD]"
```

## 🤝 Contributing

Every project has **good first issues**: new themes, new languages, new platforms (Kick, YouTube), docs and translations. Pick one:
[search all of them →](https://github.com/search?q=user%3Az00mggwp+label%3A%22good+first+issue%22+state%3Aopen&type=issues)

Thanks to everyone who has already sent a pull request: [@Ayushsingh0002](https://github.com/Ayushsingh0002) and [@AAD0098](https://github.com/AAD0098) 💛

If one of these saves you time, a ⭐ helps other people find it.
