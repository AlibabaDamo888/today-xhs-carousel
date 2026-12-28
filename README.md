# today-xhs-carousel

```yaml
skill: xhs-carousel
repo: https://github.com/AlibabaDamo888/today-xhs-carousel
for: Today (todayai.cn) local skill
category: design
what: "把文章、笔记或想法拆成 5–9 页小红书 3:4 卡片：先出分镜表，再用 HTML/CSS 母版排版，输出每页的 PNG。"
use_when:
  - "要做小红书 3:4 轮播图"
  - "有内容要拆成多页卡片"
  - "要那套锌灰+橙的界面风排版"
not_for:
  - "写小红书标题与正文（用 jrtt-title 之类）"
  - "做视频"
triggers:
  - "做成小红书轮播"
  - "排几页小红书图"
  - "把这篇做成图"
  - "XHS carousel"
  - "3:4 图文"
skill_path: ~/.today/skills/user/xhs-carousel/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-xhs-carousel.git ~/.today/skills/user/xhs-carousel
commands:
  - "按 references/layouts.md 出分镜表"
  - "用 assets/ 的 xhs.css/xhs.js 母版排 HTML"
input: "文章、案例、素材或想法"
output: "分镜表 + 每页 1080×1440 的 HTML 卡片（截图得 PNG）"
runtime: "纯提示词 + HTML 母版（上游 render.py 需 playwright，未装）"
upstream: https://github.com/helloianneo/ian-xhs-carousel
upstream_stars: "378"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [helloianneo/ian-xhs-carousel](https://github.com/helloianneo/ian-xhs-carousel)（2026-12-28：378 ★ · MIT）。

上游 `scripts/render.py` 依赖 playwright（本沙箱未装），所以本仓库以「分镜表 + HTML 母版」为交付层：HTML 可用浏览器按 1080×1440 打开截图。参考与母版齐全。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-xhs-carousel.git ~/.today/skills/user/xhs-carousel
```

装好后说「把这篇拆成 7 页小红书轮播」，会先给分镜表（每页标题 + 卡片要点），确认后出 HTML。

## 实测（2026-12-28，Today Linux 沙箱）

`python3 scripts/render.py` 在本沙箱报 ModuleNotFoundError: playwright（未装）；改用浏览器打开 assets 模板按 1080×1440 截图的路线。references 与 assets 已随仓。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
assets/
  figure-kit.js
  starter.html
  templates.html
  xhs.css
  xhs.js
  版式总览-深色.png
  版式总览.png
references/
  checklist.md
  design-system.md
  figures.md
  layouts.md
  upstream-skill.md
scripts/
  render.py
```

## 致谢

- 上游：[helloianneo/ian-xhs-carousel](https://github.com/helloianneo/ian-xhs-carousel)

## 许可证

MIT，见 `LICENSE`。
