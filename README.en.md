# cross-device-html-skills (Antigravity Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Albert73277/cross-device-html-skills?color=blue)](https://github.com/Albert73277/cross-device-html-skills/releases)

English | [简体中文](README.md)

> **Choose Your Edition / Branch:**
> | Branch | Target Platform | Author | Direct Download |
> |---|---|---|---|
> | **[`main`](https://github.com/Albert73277/cross-device-html-skills/tree/main)** | **Claude Code** (`.claude-plugin/` marketplace & plugin) | Albert73277 | [Download Claude Code ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/main.zip) |
> | **[`antigravity`](https://github.com/Albert73277/cross-device-html-skills/tree/antigravity)** *(current)* | **Google Antigravity** (root `plugin.json`, native tools & `browser` subagent) | Albert73277 | [Download Antigravity ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/antigravity.zip) |

Two battle-tested **Google Antigravity** skills for one of the hardest delivery combinations: **long documents + single-file offline HTML that must work across devices**.

| Skill | What it fixes |
|---|---|
| [`building-cross-device-html`](skills/building-cross-device-html/SKILL.md) | Compatibility traps in standalone offline HTML across iPadOS Safari, iPadOS Quick Look (JavaScript disabled), iOS, Android Chrome (360–412px), and A4 print: dead `#top` links, `backdrop-filter`-clipped dropdowns, stalled SVG glows, Quick Look controls that do nothing, photos that don't zoom when tapped on iPad, lightboxes clipped by safe areas, and mobile horizontal overflow. |
| [`resilient-chunked-delivery`](skills/resilient-chunked-delivery/SKILL.md) | Long single-file tasks that get wasted by server timeouts, dropped streams, session interruptions, or context compaction: serial chunked writes (`write_file`/`edit_file`), a checkpoint contract, asset freezing, deterministic assembly, and `browser` subagent verification. |

The two skills complement each other: `building-cross-device-html` requires `resilient-chunked-delivery` when a deliverable exceeds ~300 lines or embeds Base64 images, so a giant one-shot write can't take the whole task down with it.

> Derived from real delivery post-mortems and iteration. No client data, images, credentials, or personal information are included.

## Install (Antigravity)

### Option 1: Install as an Antigravity Plugin (recommended)

Allows enabling/disabling both skills together from the Antigravity Customizations UI:

**macOS / Linux:**

```bash
git clone -b antigravity https://github.com/Albert73277/cross-device-html-skills.git ~/.gemini/config/plugins/cross-device-html-skills
```

**Windows PowerShell:**

```powershell
git clone -b antigravity https://github.com/Albert73277/cross-device-html-skills.git "$env:USERPROFILE\.gemini\config\plugins\cross-device-html-skills"
```

### Option 2: Install as Standalone Skills

- **Global skills:** copy `skills/*` into `~/.gemini/config/skills/`
- **Project-scoped skills:** copy `skills/*` into `<project>/.agents/skills/`

## Usage

No manual invocation needed — the agent matches the skills automatically. You can also ask explicitly:

- "Build an offline single-file HTML itinerary that opens via AirDrop on iPad and prints cleanly to A4."
- "Tapping photos does nothing on iPad and the table of contents is clipped — fix it."
- "This report will be long; write it in chunks and save a checkpoint first."

## Layout

```text
cross-device-html-skills/ (branch: antigravity)
├── plugin.json               # Antigravity plugin manifest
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

- **Primary runtime**: Google Antigravity (`write_file`, `edit_file`, `read_file`, `run_command`, and built-in `browser` subagent). For Claude Code, switch to the [`main`](https://github.com/Albert73277/cross-device-html-skills/tree/main) branch.
- **HTML targets**: desktop browsers, iPadOS Safari, iPadOS Quick Look (Files / AirDrop preview), iOS Safari, Android Chrome at 360–412px, and A4 print.

## Contributing

Issues and PRs are welcome — especially new device/browser reproductions with minimal fixes. Please run the relevant verification checklist in `SKILL.md` before submitting.

## License

[MIT](LICENSE) © 2026 Albert73277
