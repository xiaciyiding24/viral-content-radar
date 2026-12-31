# viral-content-radar

<a id="top"></a>

![封面：爆款内容 雷达 — Viral Content Radar](assets/cover.png)

> **中文** · 爆款内容雷达：13 个平台 × 7 个时间窗，热点扫描 → 去重聚类 → 爆点拆解 → 逆向复刻 → 效果回填
>
> **English** · Viral content radar: 13 platforms, 7 time windows — scan, dedupe and cluster, deconstruct hooks, reverse-engineer remakes, feed results back

**Start here / 从这里开始** · [⚡ Quickstart / 30 秒上手](#quickstart) · [English](#english) · [Download ZIP / 下载](https://github.com/xiaciyiding24/viral-content-radar/releases/latest/download/viral-content-radar.zip) · [All 30 Skills / 全部合集](https://github.com/xiaciyiding24/xiaciyiding24)

**中文** · [English](#english)

---

<!-- quickstart:start -->
## ⚡ 30 秒上手 · 30-second quickstart

**1. 让 Agent 自己装（推荐）**：把本仓库链接发给支持 `SKILL.md` 的 Agent（Claude Code / Codex / WorkBuddy 等），直接说：

> 帮我安装这个 Skill：https://github.com/xiaciyiding24/viral-content-radar。阅读 SKILL.md 后，用 viral-content-radar 扫描今天的热点，给我 3 个可直接开的选题。

**Let your Agent install it (English)**: send this repo URL to a `SKILL.md`-compatible Agent and say:

> Install this skill: https://github.com/xiaciyiding24/viral-content-radar. Read SKILL.md and help me with my first task.

**2. 下载 ZIP / Download ZIP**

[![Download ZIP](https://img.shields.io/badge/Download_ZIP-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/viral-content-radar/releases/latest/download/viral-content-radar.zip) [![All 30 Skills](https://img.shields.io/badge/All_30_Skills-0969da?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiaciyiding24/xiaciyiding24)

⭐ [喜欢就点个 Star / Star this repo](https://github.com/xiaciyiding24/viral-content-radar/stargazers) — 你的 Star 会帮助更多人发现这个 Skill。/ Your star helps more people discover it.

解压后，把仓库根目录（`SKILL.md` 所在处）放进 Agent 的 Skills 目录；也可以从命令行安装：

```bash
# 一条命令安装（推荐，自动识别 SKILL.md）/ one-command install via skills CLI
npx skills@latest add xiaciyiding24/viral-content-radar
# 或者 / or clone the repo
git clone https://github.com/xiaciyiding24/viral-content-radar.git
```

**English**: unzip the download and put the repository root (where `SKILL.md` lives) into your Agent’s skills directory, or run the git clone command above.

**环境 / Requires**：plain text & templates · zero dependencies · [完整说明 / Docs ↓](#english) · [回到顶部 / Top ↑](#top)
<!-- quickstart:end -->

---
全平台爆款内容监控雷达。把「全网什么在爆、为什么爆、我能不能跟」做成一条可复用流水线：

**环境探测 → 扫描 → 去重聚类 → 打分 → 拆解爆点与受众 → 复刻出品（文案/视频/图片）→ 落盘 → 长期监控 → 发布效果回填**

## 覆盖平台

B站、抖音、快手、微博、知乎、今日头条、西瓜视频、微信公众号、小红书、美篇、百家号、贴吧、微信视频号（共 13 个平台），支持昨天/一周/两周/一个月/三个月/半年/一年七个时间窗。

## 典型场景

- 热点监控与选题：选题荒、不知道拍什么写什么、蹭热点、行业风向
- 爆款拆解：这个为什么火、受众是谁、爆点结构是什么
- 逆向复刻：「照这个做一条」，输出文案/视频/图片方案
- 对标与追踪：竞品追踪、对标账号、作者追踪、涨粉参考
- 长期监控：盯号 + 发布效果回填

## 目录结构

```
SKILL.md      # 技能主文档(流水线与触发词)
references/   # 平台规则与拆解方法论
templates/    # 复刻出品模板
```

## 使用

将本目录放入 Claude/CodeBuddy 的 skills 目录，对话中提到爆款、热点监控、选题、对标账号等触发词即可激活。



## 使用边界 / Usage boundaries

- **中文**：请先阅读 `SKILL.md` 与仓库内的 `references/`；核验输入、来源、假设与输出，再用于实际决策。涉及外部发送、提交、付款、投资或隐私数据时，最终操作由用户确认。
- **English**: Read `SKILL.md` and the repository references first. Verify inputs, sources, assumptions and outputs before acting. For external messages, submissions, payments, investments or private data, the user should make the final decision.

## License

MIT License © 2026 xiaciyiding24 · 可自由使用、复制、修改、合并、发布、分发、再许可及销售，须保留版权与许可声明。见 [LICENSE](LICENSE)。
## English

**Viral-content radar across 13 platforms** (Bilibili, Douyin, Kuaishou, Weibo, Zhihu, Toutiao, WeChat, Xiaohongshu, Baijiahao, Tieba, Channels, Xigua, Meipian) with 7 time windows. Pipeline: environment probe → scan → dedupe & cluster → score → deconstruct hits & audiences → reverse-engineer remakes (copy/video/image) → persist → long-term monitoring → performance feedback loop.

<p align="right"><sub><a href="#top">↑ 中文 / Back to top</a></sub></p>
