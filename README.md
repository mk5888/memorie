# 記憶404 · 那年今天，被记住的人与事（memorie）

> 1963–2026 年中国大陆历史公共事件的按日档案：**747 条记录**（事件 728、人物 19），五类归档，逐条附来源；「那年今天」每天自动更新。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Static Site](https://img.shields.io/badge/site-static%20HTML%2BJSON-informational)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-mk5888.github.io%2Fmemorie-2ea44f)

| 项目 | 网址 |
| --- | --- |
| 线上主站（canonical） | https://memorie.eu.cc/ |
| GitHub Pages 镜像 | https://mk5888.github.io/memorie/ |
| 源代码仓库 | https://github.com/mk5888/memorie |

## 项目定位

「記憶404」是一份按「月-日」编排的公共记忆档案：把历史上发生过、被公开报道过的事件与人物留在对应日期上，打开当天就能看到「那年今天」。内容分为五类：

- **灾难灾害**（地震、洪水、矿难、火灾、爆炸、坍塌、事故、疫情等）
- **公共关注**（舆论焦点、冤案平反、公民记者、维权人士等）
- **反抗示威**（示威、抗议、游行、请愿、静坐、维权冲突）
- **劳工事件**（罢工、欠薪、工伤、尘肺、下岗等）
- **校园事件**（校园失踪、学生坠亡、欺凌、导师问题等）

站点为纯静态（`index.html` + JSON），无后端、无追踪脚本。GitHub Pages 版本由洛杉矶 VPS 自动同步，HTML 内的资源路径已改为相对路径，于 `/memorie/` 子路径下可完整运行。

## 核心功能

- **那年今天**：按今天的月-日列出历年发生的条目；支持任意日期。
- **全部记录**：按年份由近到远排列，可按五类分类筛选（含「全部」）、全文搜索。
- **独立分享链接**：每条记录有 `#ev-<uid>` 深链接与「复制链接」按钮。
- **静态预渲染**：首屏统计、分类统计与最新 72 条卡片在构建时写入 HTML，不开 JS 也能被搜索引擎读到；并输出 `Dataset` JSON-LD。
- **最新动态**：自动抓取的实时新闻（已标注「自动抓取・未经逐条人工核实」）。
- **数据下载**：JSON、CSV、RSS 订阅、Sitemap。
- **分享封面**：`og-cover.png`（1200×630）与站点图标。

## 数据概况（快照：2026-12-27 UTC）

| 指标 | 数值 |
| --- | --- |
| 记录总数（`events.json` → `events`） | **747** 条 |
| 事件 / 人物 | 728 / 19 |
| 年份跨度 | 1963 — 2026 |
| 灾难灾害 | 245 |
| 公共关注 | 217 |
| 反抗示威 | 163 |
| 劳工事件 | 73 |
| 校园事件 | 49 |
| 最新动态（`news.json`） | 465 条，更新于 2026-12-27 11:49 UTC |
| 新闻分类 | 灾难灾害 248、公共关注 110、劳工事件 47、反抗示威 44、校园事件 16 |
| 最近同步 | 2026-12-27 12:56 UTC |

## 数据文件与字段

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `index.html` | 前端页面（含静态预渲染、JSON-LD、统计与 72 条卡片） | ~111 KB |
| `events.json` | 主数据：747 条事件与人物记录 | ~583 KB |
| `memorie-events.csv` | 主数据 CSV 版本 | ~499 KB |
| `news.json` | 自动抓取的最新动态 | ~191 KB |
| `rss.xml` | RSS 2.0 订阅（按记录，指向主站锚点） | ~106 KB |
| `sitemap.xml`、`robots.txt` | SEO | — |
| `og-cover.png`、`apple-touch-icon.png`、`favicon.ico`、`icon-512.png`、`logo.svg` | 分享图与图标 | — |

### `events.json`

```json
{
  "updated": "2026-12-27 12:56 UTC",
  "source": "https://calendar.google.com/calendar/ical/…/public/basic.ics",
  "events": [
    { "md": "01-01", "year": 2007, "title": "广东教师静坐事件", "desc": "…",
      "cat": "反抗示威", "kind": "事件", "uid": "…" }
  ]
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `md` | string | 月-日（`MM-DD`），用于「那年今天」 |
| `year` | int | 事件年份 |
| `title` | string | 标题 |
| `desc` | string | 经过与背景描述 |
| `cat` | string | 分类：灾难灾害／公共关注／反抗示威／劳工事件／校园事件 |
| `kind` | string | 类型：`事件` 或 `人物` |
| `uid` | string | 唯一标识（用于 `#ev-<uid>` 深链接） |

### `news.json`

```json
{ "updated": "2026-12-27 11:49 UTC",
  "items": [ { "date": "2026-12-27", "title": "…", "source": "红歌会网", "link": "https://…", "cat": "灾难灾害" } ] }
```

## 数据来源与口径

- **公开日历**：2012 年前后的条目来自公开日历「我們+的日曆」（Google Calendar 公开 ICS），每日自动同步；旧日历条目的年份与类别由文字自动归类，可能有误。
- **人工补录**：2013 年后条目由本站按公开报道补录，逐条附来源。
- **最新动态**：由 Google News RSS 按关键词与排除规则自动抓取，不是人工核实过的事件库。
- **分类说明**：灾难灾害、反抗示威、劳工事件、公共关注、校园事件为四字分类，供浏览筛选，不代表官方认定。

引用与标注建议：记录来自公开媒体报道与公开日历，年份与分类为整理结果，请以原始报道为准。

## 自动更新机制

| 工作 | 排程（服务器时区 America/New_York） | 说明 |
| --- | --- | --- |
| 主数据同步与重建 | `10 0,6,12,18 * * *`（每 6 小时） | `/opt/memorie/sync.py`：同步公开日历 + 重建 `events.json`、`memorie-events.csv`、`index.html`（预渲染）、`rss.xml`、`sitemap.xml` |
| 新闻抓取 | `47 6,18 * * *` | `/opt/memorie/news.py` → `news.json` |
| GitHub 镜像同步 | 每 2 小时 | 自动同步任务从公开主站抓取最新静态档（剥除 Cloudflare beacon、改相对路径），有变更才 commit & push 到 `main` |

- 数据唯一来源是洛杉矶 VPS 上的原始站；本仓库为其**镜像快照**，请勿直接提交自动生成的数据档，变更会在下次同步时被覆盖。
- 同步脚本只提交公开静态文件（排除 `*.bak*` 备份），并把 HTML 内以 `/` 开头的资源路径改写为相对路径，以兼容 GitHub Pages 子路径。
- GitHub Pages 每次 push 后自动重建（通常数十秒至一两分钟）。
- 发现错漏或想补充记录，欢迎在 [Issues](https://github.com/mk5888/memorie/issues) 提供来源链接。

## 免责声明

本站条目摘自公开媒体报道与公开日历，仅作历史记录与公共讨论之用，不构成事实认定或法律意见，不保证唯一准确性，请读者自行查证。如有错漏，欢迎指正。

## 授权

- 本站的数据整理、编纂与前端代码以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权释出，欢迎注明出处后引用、转载与研究使用。
- 原始报道与日历内容的著作权归原作者与媒体所有，本站仅收录链接与摘要性整理。

## 404 系列

| 站点 | 主站 | GitHub Pages |
| --- | --- | --- |
| 記憶404（本专案） | https://memorie.eu.cc/ | https://mk5888.github.io/memorie/ |
| 大撒币 | https://live404.eu.cc/ | https://mk5888.github.io/live404/ |
| 拉清单 | https://404live.eu.cc/ | https://mk5888.github.io/404live/ |
| 食安404 | https://food404.eu.cc/ | https://mk5888.github.io/food404/ |

---

## English Overview

**memorie — Memory 404: "On This Day" archive of public memory in China.** A static archive of 747 dated records (728 events, 19 people; 1963–2026) across five categories — disasters, public concern, protests, labour and campus incidents — each with description and source links, plus deep links (`#ev-<uid>`) for sharing. Core cards and statistics are pre-rendered into the HTML for search engines, and a separate Google News feed (labelled unverified) is refreshed twice a day. The GitHub Pages copy is auto-synced from the origin VPS every two hours. Data compilation and site code are licensed CC BY 4.0; source articles remain © their publishers.
