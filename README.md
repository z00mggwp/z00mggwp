<h1 align="center">Hi, I'm Engin Davut Berk 👋</h1>

<p align="center">
  📍 Malatya, Türkiye · Part-time dev · vibecoder<br/><br/>
  I build small, dependency-free open-source tools for <b>LLM apps</b> and <b>privacy-safe logging</b>.<br/>
  <sub>LLM uygulamaları ve KVKK/GDPR uyumlu loglama için küçük, bağımlılıksız açık kaynak araçlar geliştiriyorum.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white" alt="HTML"/>
  <img src="https://img.shields.io/badge/open%20source-MIT-brightgreen" alt="MIT"/>
</p>

---

## 🛠️ Open-source projects

| Project | What it does | |
| --- | --- | --- |
| **[json-salvage](https://github.com/z00mggwp/json-salvage)** | Repairs broken JSON from LLMs (markdown fences, prose, truncated output, bad quotes) and validates it against a schema with full TypeScript types. Works with zod / valibot via Standard Schema. | [![npm](https://img.shields.io/npm/v/json-salvage?label=npm)](https://www.npmjs.com/package/json-salvage) |
| **[logcloak](https://github.com/z00mggwp/logcloak)** | Masks personal data and secrets in logs and LLM prompts — emails, phones, cards (Luhn), IBAN, Turkish ID (TCKN), SSN, IPs, API keys. Drop-in for console, pino and winston. | [![npm](https://img.shields.io/npm/v/logcloak?label=npm)](https://www.npmjs.com/package/logcloak) |
| **[mcp-skim](https://github.com/z00mggwp/mcp-skim)** | Local MCP server that cuts token usage for Claude Code, Cursor and other AI coding agents — file outlines, symbol lookup, compact search, log compression (~88% fewer tokens in its benchmark). | [![npm](https://img.shields.io/npm/v/mcp-skim?label=npm)](https://www.npmjs.com/package/mcp-skim) |
| **[storyreel](https://github.com/z00mggwp/storyreel)** | Turns a story into ready-to-post vertical videos for TikTok, Reels and Shorts — free AI voices, word-by-word captions, **animated AI-picture scenes**, auto Part 1/2/3, SRT subtitles, music ducking. One command, no editor. | [![PyPI](https://img.shields.io/pypi/v/storyreel?label=pypi)](https://pypi.org/project/storyreel/) |

```ts
import { parse, s } from 'json-salvage';
const user = parse(llmOutput, s.object({ name: s.string(), age: s.number() })); // typed & valid

import { mask } from 'logcloak';
mask('ali@example.com paid with 4111 1111 1111 1111'); // "[EMAIL] paid with [CARD]"
```

## 🤝 Contributing

All projects have beginner-friendly issues — new languages, new country rules, test cases from real model outputs,
docs and translations are all welcome:

- [json-salvage · good first issues](https://github.com/z00mggwp/json-salvage/labels/good%20first%20issue)
- [logcloak · good first issues](https://github.com/z00mggwp/logcloak/labels/good%20first%20issue)
- [mcp-skim · good first issues](https://github.com/z00mggwp/mcp-skim/labels/good%20first%20issue)
- [storyreel · good first issues](https://github.com/z00mggwp/storyreel/labels/good%20first%20issue)

Thanks to everyone who has already sent a pull request: [@Ayushsingh0002](https://github.com/Ayushsingh0002) and [@AAD0098](https://github.com/AAD0098) 💛

If one of them saves you time, a ⭐ helps other people find it.

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=z00mggwp&show_icons=true&hide_border=true&theme=transparent" height="150" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=z00mggwp&layout=compact&hide_border=true&theme=transparent" height="150" alt="Top languages"/>
</p>
