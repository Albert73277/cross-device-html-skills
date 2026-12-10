# cross-device-html-skills (Antigravity Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Albert73277/cross-device-html-skills?color=blue)](https://github.com/Albert73277/cross-device-html-skills/releases)

[English](README.en.md) | 简体中文

> **版本与分支导航（请按你的客户端选择对应分支）：**
> | 分支 | 适用平台 | 署名 | 快速下载 / 安装 |
> |---|---|---|---|
> | **[`main`](https://github.com/Albert73277/cross-device-html-skills/tree/main)** | **Claude Code**（含 `.claude-plugin/`） | Albert73277 | [下载 Claude Code 版 ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/main.zip) |
> | **[`antigravity`](https://github.com/Albert73277/cross-device-html-skills/tree/antigravity)** *(当前分支)* | **Google Antigravity**（含 `plugin.json`、原生工具与 `browser` subagent 适配） | Albert73277 | [下载 Antigravity 版 ZIP](https://github.com/Albert73277/cross-device-html-skills/archive/refs/heads/antigravity.zip) |

两个面向 **Google Antigravity** 的实战技能包，专门解决「长文档 + 跨设备离线 HTML」交付中最高频的两类失败：

| Skill | 解决的问题 |
|---|---|
| [`building-cross-device-html`](skills/building-cross-device-html/SKILL.md) | 单文件离线 HTML 在 iPadOS Safari、iPadOS Quick Look（无 JS）、iOS、Android Chrome（360–412px）和 A4 打印下的兼容性陷阱：`#top` 跳转失效、`backdrop-filter` 裁切下拉菜单、SVG 发光卡顿、Quick Look 控件失灵、图片点击不放大、灯箱被安全区裁切、移动端横向溢出等。 |
| [`resilient-chunked-delivery`](skills/resilient-chunked-delivery/SKILL.md) | 超长单文件任务因服务端超时、断流、会话中断或上下文压缩而返工：强制分块串行写入（`write_file`/`edit_file`）、检查点契约、资产固化、确定性脚本拼装与 `browser` subagent 自动核验清理。 |

两个技能互补：当 HTML 交付物超过 300 行或包含 Base64 图片时，`building-cross-device-html` 会要求同时启用 `resilient-chunked-delivery`，避免一次性巨型写入导致中断。

> 内容来自真实长任务交付的复盘与迭代，不包含任何客户项目、图片、密钥或个人信息。

## 安装（Antigravity）

### 方式一：作为 Antigravity 插件全局安装（推荐）

可直接作为单个 Plugin 一键启用或停用：

**macOS / Linux：**

```bash
git clone -b antigravity https://github.com/Albert73277/cross-device-html-skills.git ~/.gemini/config/plugins/cross-device-html-skills
```

**Windows PowerShell：**

```powershell
git clone -b antigravity https://github.com/Albert73277/cross-device-html-skills.git "$env:USERPROFILE\.gemini\config\plugins\cross-device-html-skills"
```

安装后可在 Antigravity 的 Customizations 页面中查看并开关 `cross-device-html-skills`。

### 方式二：仅安装为独立 Skill

- **全局 Skill**：将 `skills/*` 复制到 `~/.gemini/config/skills/`
- **单项目 Skill**：将 `skills/*` 复制到 `<project>/.agents/skills/`

## 使用

安装后无需手动调用，Agent 会根据任务自动匹配。也可以显式要求：

- 「做一个离线单文件 HTML 路书，要能在 iPad 上隔空投送后直接看，能打印成 A4。」
- 「这个页面在 iPad 上点图片不放大，顶部目录也被裁掉了，修一下。」
- 「这次报告很长，用分块方式写，先落检查点。」

## 目录结构

```text
cross-device-html-skills/ (branch: antigravity)
├── plugin.json               # Antigravity 插件清单
├── skills/
│   ├── building-cross-device-html/
│   │   └── SKILL.md
│   └── resilient-chunked-delivery/
│       └── SKILL.md
├── LICENSE
├── README.md                 # 本文件（简体中文）
└── README.en.md              # English
```

## 兼容性

- **主要目标运行时**：Google Antigravity（适配 `write_file` / `edit_file` / `read_file` / `run_command` 与内置 `browser` subagent）。如需 Claude Code 原生版，请切换至 [`main`](https://github.com/Albert73277/cross-device-html-skills/tree/main) 分支。
- **HTML 适配目标**：桌面浏览器、iPadOS Safari、iPadOS Quick Look（Files / 隔空投送预览）、iOS Safari、Android Chrome 360–412px、A4 打印。

## 贡献

欢迎提 Issue 或 PR，尤其是新的设备/浏览器复现案例与最小修复。提交前请跑一遍对应 `SKILL.md` 里的验证清单。

## 许可证

[MIT](LICENSE) © 2026 Albert73277
