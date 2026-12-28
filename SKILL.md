---
name: xhs-carousel
description: "小红书 3:4 轮播图（1080×1440）：锌灰 + 一处橙的软件界面风，先出分镜表，再从 20 个母版排成 HTML 卡片页。用户说「做成小红书轮播 / 排几页图 / 把这篇做成图」时用。不负责标题、正文、话题标签。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# xhs-carousel（小红书 3:4 轮播 · Today 改造版）

版式、母版与色彩读 `references/`（`layouts.md`、`design-system.md`、`checklist.md`、`figures.md`），母版在 `assets/`。

## 何时用 / 何时不用

- **用**：把一篇内容拆成 5–9 张 3:4（1080×1440）卡片；要锌灰 + 一处橙的界面风。
- **不用**：写帖子标题/正文/话题标签；做视频。

## 流程

1. **消化内容**：一句话主旨 + 每页一个要点，页数 5–9（首图定题，末页收束）。
2. **出分镜表**：`页码 | 角色（封面/要点/对比/清单/结尾） | 标题 | 卡片要点`，用户确认后再排版。
3. **选母版**：从 `references/layouts.md` 的 20 个母版挑，按内容需要增删行，但保留配色、字号、阴影、卡片样式。
4. **写 HTML**：用 `assets/xhs.css`、`assets/xhs.js`，每页一个 HTML 文件，浅色深色两版可选。
5. **交付**：写到工作目录下的任务文件夹；能截图就出 PNG（1080×1440），否则交 HTML。

## 规则

- 页上文字归我管：标题 ≤ 14 字，卡片内每条 ≤ 18 字。
- 只改内容与必要的版式微调，不重做设计系统。
- 不替用户写标题正文，除非他另外要。
