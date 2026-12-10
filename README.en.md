# cross-device-html-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Albert73277/cross-device-html-skills?color=blue)](https://github.com/Albert73277/cross-device-html-skills/releases)

English | [简体中文](README.md)

> **Choose Your Edition / Branch:**
> | Branch | Target Platform | Author | Direct Download |
> |---|---|---|---|
> | **[`main`](https://github.com/Albert73277/cross-device-html-skills/tree/main)** *(current)* | **Claude Code** (`.claude-plugin/` marketplace & plugin) | Albert73277 | [Download Claude Code ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/main.zip) |
> | **[`antigravity`](https://github.com/Albert73277/cross-device-html-skills/tree/antigravity)** | **Google Antigravity** (root `plugin.json`, native tools & `browser` subagent) | Albert73277 | [Download Antigravity ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/antigravity.zip) |

Two battle-tested **Claude Code / Agent Skills** packages for one of the hardest delivery combinations: **long documents + single-file offline HTML that must work across devices**.

| Skill | What it fixes |
|---|---|
| [`building-cross-device-html`](skills/building-cross-device-html/SKILL.md) | Compatibility traps in standalone offline HTML across iPadOS Safari, iPadOS Quick Look (JavaScript disabled), iOS, Android Chrome (360–412px), and A4 print: dead `#top` links, `backdrop-filter`-clipped dropdowns, stalled SVG glows, Quick Look controls that do nothing, photos that don't zoom when tapped on iPad, lightboxes clipped by safe areas, and mobile horizontal overflow. |
| [`resilient-chunked-delivery`](skills/resilient-chunked-delivery/SKILL.md) | Long single-file tasks that get wasted by server timeouts, dropped streams, session interruptions, or context compaction: serial chunked writes, a checkpoint contract, asset freezing, deterministic assembly, and automated verification. |

The two skills complement each other: `building-cross-device-html` requires `resilient-chunked-delivery` when a deliverable exceeds ~300 lines or embeds Base64 images, so a giant one-shot write can't take the whole task down with it.

> Derived from real delivery post-mortems and iteration. No client data, images, credentials, or personal information are included.

## Install

### Option 1: Claude Code plugin marketplace (recommended)

```text
/plugin marketplace add Albert73277/cross-device-html-skills
/plugin install cross-device-html-skills@cross-device-html-skills
```

### Option 2: Manual copy (any agent that supports `SKILL.md`)

```bash
git clone https://github.com/Albert73277/cross-device-html-skills.git
```

macOS / Linux:

```bash
cp -r cross-device-html-skills/skills/* ~/.claude/skills/
```

Windows PowerShell:

```powershell
Copy-Item -Recurse .\cross-device-html-skills\skills\* "$HOME\.claude\skills\"
```

For a single project, copy the folders under `skills/` into `<project>/.claude/skills/` instead.

Codex CLI, Gemini CLI, and Copilot CLI also recognize `~/.agents/skills/` as a cross-runtime alias.

## Usage

No manual invocation needed — the agent matches the skills automatically. You can also ask explicitly:

- "Build an offline single-file HTML itinerary that opens via AirDrop on iPad and prints cleanly to A4."
- "Tapping photos does nothing on iPad and the table of contents is clipped — fix it."
- "This report will be long; write it in chunks and save a checkpoint first."

## Layout

```text
cross-device-html-skills/
├── .claude-plugin/
│   ├── marketplace.json      # Marketplace manifest
│   └── plugin.json           # Plugin metadata
├── skills/
│   ├── building-cross-device-html/
│   │   └── SKILL.md
│   └── resilient-chunked-delivery/
│       └── SKILL.md
├── LICENSE
├── README.md                 # 简体中文
└── README.en.md              # This file
```

## Compatibility

- **Primary runtime**: Claude Code.
- **HTML targets**: desktop browsers, iPadOS Safari, iPadOS Quick Look (Files / AirDrop preview), iOS Safari, Android Chrome at 360–412px, and A4 print.
- **Format**: follows the `SKILL.md` + YAML frontmatter convention, so it can be reused by other runtimes that support Agent Skills.

## Contributing

Issues and PRs are welcome — especially new device/browser reproductions with minimal fixes. Please run the relevant verification checklist in `SKILL.md` before submitting.

## License

[MIT](LICENSE) © 2026 Albert73277
