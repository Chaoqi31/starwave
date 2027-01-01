<div align="center">

# starwave

**GitHub Trending 告诉你哪些仓库已经火了。<br>starwave 告诉你哪些浪潮正在形成。**

[![ci](https://github.com/Chaoqi31/starwave/actions/workflows/ci.yml/badge.svg)](https://github.com/Chaoqi31/starwave/actions/workflows/ci.yml)
[![daily snapshot](https://github.com/Chaoqi31/starwave/actions/workflows/daily.yml/badge.svg)](https://github.com/Chaoqi31/starwave/actions/workflows/daily.yml)
[![dependencies: 0](https://img.shields.io/badge/dependencies-0-2ea44f)](package.json)
[![node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933)](package.json)
[![license: MIT](https://img.shields.io/badge/license-MIT-0969da)](LICENSE)

[English](README.md) · 简体中文 · [在线看今日浪潮](https://chaoqi31.github.io/starwave/) · [今日 JSON](https://chaoqi31.github.io/starwave/latest.json)

<img src="assets/waves.svg" alt="starwave 终端输出：按每日新增 star 排序的今日浪潮，以及疑似协同的仓库簇" width="100%">

</div>

所谓浪潮，是一批新仓库在同一时间开始用同一个词。它可能围绕上周刚发布的模型，可能是大家都在写插件的某个 harness，也可能是一种突然流行的 demo 形式。starwave 读取 GitHub 上最近 14 天新建的全部仓库，找出和前 60 天相比用量突增的词，再把仓库按这些词聚成组。每组按每天新增 star 排序，由同一模板复制出来的仓库簇单独列出。

```bash
npx github:Chaoqi31/starwave
```

需要 Node 20 以上和一个 GitHub token。已登录的 `gh` 命令行可以直接用，设置 `GITHUB_TOKEN` 也行。

## 2026-09-30 这一天它发现了什么

以下数字来自当天 12:53 UTC 的抓取，也就是测试用的那份数据。顶部的图和下面的表每天更新。

- **jev：15 天 249 个仓库、14.5 万 star。** TypeSafe AI 在 9 月 15 日发布 Jev 决策模型。starwave 把 40 个词（`laya`、`typesafe`、`system-one`、`decision-model` 等）合并成这一个浪潮，这是任何单个关键词搜索都拼不出来的。单日最高是 9 月 21 日，新增 24,568 个 star。现在正在降温：这 14 天里平均每天新增 1.03 万，最近 3 天每天 5,100。
- **opus：21 个仓库，都是用 Claude Opus 5.5 做出来的东西，其中 13 个是写代码渲染的视频。** 最早的一个才 8 天，最近 3 天每天新增 1,100 个 star，而当天 GitHub Trending 的日榜和周榜上一个都没有。
- **有两个仓库簇疑似协同。** `apimart` 的 173 个仓库全部提到同一家 API 中转商，其中 146 个创建于 9 月 24 日。抓取 4 小时后，其中 105 个已经返回 404。`auto-raid-complete-script` 浪潮的 44 个仓库全是 Roblox 脚本注入器，全部创建于 9 月 18 日，最近 14 天的 star 有 98% 落在 9 月 27 日这一天。starwave 把它们放进"疑似协同"（Looks coordinated），不参与排名。

## 为什么不直接看 GitHub Trending？

| | GitHub Trending | starwave |
|---|---|---|
| 排的是什么 | 单个仓库 | 共享同一个突增词的一组新仓库 |
| 看哪些仓库 | 不限年龄 | 最近 14 天新建的 |
| 一次发布带出 249 个周边仓库 | 各自单列，前提是能挤进前 25 名 | 一个浪潮，列出每个仓库 |
| 几乎一模一样的仓库簇 | 没有这类视图 | 单独列出，每个标记都写明依据 |
| 势头 | 今日、本周或本月的 star | 最近 3 天的日均 star，外加 14 天走势图 |
| 输出 | 网页 | 终端表格、Markdown、JSON，以及 agent skill |

## 今日浪潮

GitHub Action 每天 06:17 UTC（北京时间 14:17）重写这张表。往日数据在 [`data/`](data)。

<!-- starwave:start -->
_recent 3,795 repos  2026-12-18..2027-01-01  stars>=40 · baseline 5,390 repos  2026-10-19..2026-12-17  stars>=150 · generated 2027-01-01 15:00 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **blood** (+blood-lang, lang, blood-language, firecracker) | 106 | 92 | 35.8k | 7.3k/d | 4.9k/d | ▁▁▁▁▁▂▂▅█▆▆▇▇█ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 2 | **developers** (+pipelines) | 67 | 65 | 33.4k | 3.9k/d | 3.0k/d | ▁▁▁▂▄▇█▄▇▃▅▅▆▄ | 2026-12-18 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 3 | **mitnc** | 5 | 5 | 27.1k | 2.1k/d | 292/d | ▁▄█▄▂▂▁▁▁▁▁▁▁▁ | 2026-12-19 | [the-shop/mitnc](https://github.com/the-shop/mitnc) |
| 4 | **scans** (+recovering, data-recovery-software, file-recovery-tool, recovering-data, file-recovery) | 15 | 15 | 4.0k | 758/d | 377/d | ▂▁▁▁▁▂▂█▃▄▇▅▄▃ | 2026-12-18 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 5 | **rattle** (+signup) | 13 | 10 | 9.5k | 707/d | 341/d | ▁█▇▄▃▃▃▃▂▂▂▂▂▂ | 2026-12-18 | [Bndrwe/bob](https://github.com/Bndrwe/bob) |
| 6 | **how-to-install-rx** (+stem, izotope-windows, stem-separation, izotope-rx-pc, izotope-desktop, 7 more) | 8 | 8 | 5.2k | 523/d | 366/d | ▁▁▁▁▁▆█▄▇▂▃▃▄▃ | 2026-12-22 | [obinna-studio93/izotope-nectar-3](https://github.com/obinna-studio93/izotope-nectar-3) |
| 7 | **extract** (+audio-extraction, audio-extractor, extract-audio-from-video, video-audio-extractor, extract-and-run, 23 more) | 36 | 26 | 3.2k | 483/d | 195/d | ▁▁▁▅▁▅█▄▁▁▃▃▃▂ | 2026-12-20 | [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) |
| 8 | **applies** (+fps-booster, ease, stutters) | 13 | 13 | 4.0k | 462/d | 287/d | ▁▁▁▁▂▇▆▆█▂▃▃▄▃ | 2026-12-22 | [patel-oksana-7/audio-ease-altiverb-7](https://github.com/patel-oksana-7/audio-ease-altiverb-7) |
| 9 | **plaidbox** | 5 | 4 | 789 | 402/d | 164/d | ▁▁▁▁▁▁▂▂▂▂▁▁▅█ | 2026-12-20 | [jiahao2333/PlaidBox](https://github.com/jiahao2333/PlaidBox) |
| 10 | **certificate** (+ssl, lexicon) | 8 | 8 | 2.6k | 368/d | 227/d | ▁▁▁▁▂▇█▄▇▂▄▃▆▃ | 2026-12-21 | [good-site97/lexicon-224](https://github.com/good-site97/lexicon-224) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, cons, pros, universal-recipe, 50 more) | 146 | 146 | 68.7k | 8.1k/d | 6.6k/d | ▁▁▁▁▁▇█▄▇▂▄▄▆▄ | 2026-12-22 | [mergeshellmoon/fabfilter-simplon](https://github.com/mergeshellmoon/fabfilter-simplon) | same-day, flat-stars |
| 2 | **system-utility** (+restores, partition, desktop-app, windows-11, data-recovery, 18 more) | 88 | 88 | 18.4k | 3.6k/d | 3.8k/d | ▁▁▁▁▁▁▁▂▁▂▆▆█▆ | 2026-12-25 | [richardnet49/pcmark-10-professional-edition](https://github.com/richardnet49/pcmark-10-professional-edition) | same-day, flat-stars |
| 3 | **users** (+apowersoft, protecting) | 73 | 73 | 15.3k | 3.0k/d | 3.0k/d | ▁▁▁▁▁▂▁▁▁▂▆▆█▆ | 2026-12-19 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 4 | **decentralized-applications** (+smart-contracts, wuthering-waves, epaper, cryptography, wuthering, 13 more) | 36 | 36 | 23.3k | 2.3k/d | 1.7k/d | ▁▁▁▁▁▇█▄▇▂▃▃▄▃ | 2026-12-22 | [choprashashank05/waves-tune](https://github.com/choprashashank05/waves-tune) | same-day, flat-stars |
| 5 | **january** (+keyless, roblox-executor, roblox-scripts, script-hub, executor, 23 more) | 65 | 65 | 4.9k | 2.1k/d | 724/d | ▁▁▁▁▁▁▁▁▂▅▁▄█▂ | 2026-12-20 | [windeconomicsouk/solara-executor](https://github.com/windeconomicsouk/solara-executor) | same-day, flat-stars |
| 6 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, arturia-pigments-windows-installation, 14 more) | 31 | 31 | 20.1k | 2.0k/d | 1.4k/d | ▁▁▁▁▁▇█▄█▂▃▃▄▃ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 7 | **graphic-design** (+corel, graphic, photo-editing, image-editing, photographers) | 32 | 32 | 6.9k | 1.4k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▂▆▆█▆ | 2026-12-27 | [Heathkum/tvpaint-animation-11-pro](https://github.com/Heathkum/tvpaint-animation-11-pro) | same-day, flat-stars |
| 8 | **audio-effects** (+loc, devil, soundtoys, alterboy, primaltap, 22 more) | 24 | 24 | 11.9k | 1.2k/d | 804/d | ▁▁▁▁▁▇█▆▇▂▃▃▄▃ | 2026-12-22 | [evwalker3/soundtoys-devil-loc](https://github.com/evwalker3/soundtoys-devil-loc) | same-day, flat-stars |
| 9 | **networking** | 23 | 23 | 5.3k | 1.2k/d | 939/d | ▁▁▁▁▁▁▁▁▂▅▆▅█▅ | 2026-12-20 | [devzeroo/PacketTriage](https://github.com/devzeroo/PacketTriage) | same-day |
| 10 | **converts** (+compresses, signs) | 28 | 28 | 5.7k | 1.1k/d | 1.1k/d | ▁▁▁▁▁▁▁▂▁▂▆▆█▆ | 2026-12-19 | [danielalab06/macpaw-gemini-2](https://github.com/danielalab06/macpaw-gemini-2) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>blood</b>: 106 repos, 35.8k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 8.8k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 6.2k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [anomalyco/bleed](https://github.com/anomalyco/bleed) 1.7k★ A design tool in your browser. Layout, photo editing, live shaders, and code on…
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) 1.3k★ A native keyboard launcher for macOS, Windows, and Linux, written in Blood.
- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) 984★ Ultra-fast, memory-safe AnyDesk/RustDesk reimagined in Blood: 1.2 MB single bin…

</details>

<details><summary><b>developers</b>: 67 repos, 33.4k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 7.0k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 664★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Moreiramarilyn/cursor-rules](https://github.com/Moreiramarilyn/cursor-rules) 656★ For developers using AI coding agents, Cursor Rules is the rules file collectio…
- [Loric56/relab-lx480-complete](https://github.com/Loric56/relab-lx480-complete) 655★ Relab Lx480 Complete is a reverb plugin that emulates the Lexicon 480L hardware…
- [obinnaalmeida/fly-machines](https://github.com/obinnaalmeida/fly-machines) 655★ For developers running app backends close to users, Fly Machines launches and s…

</details>

<details><summary><b>mitnc</b>: 5 repos, 27.1k stars</summary>

- [the-shop/mitnc](https://github.com/the-shop/mitnc) 26.8k★ MIT + No Capture License (MITNC-1.1): MIT-style permissive license excluding Co…
- [wangshihao0726-lang/bmw-cic-sport-data](https://github.com/wangshihao0726-lang/bmw-cic-sport-data) 114★ Universal for BMW E & F-Series CIC (E/F底盘通用) — Strictly read-only native live t…
- [CodingLikeCoking/MIT-No-Proprietary-AI](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI) 92★ MIT + NO PROPRIETARY AI License (MIT-NPAI-1.0). MIT-style terms that exclude Cl…
- [aigogogo123/opd2515-ipados27-flasher](https://github.com/aigogogo123/opd2515-ipados27-flasher) 87★ OPPO Pad Mini (OPD2515) 无损双系统刷 iPadOS 27 刷机工具与 Agent Skill（支持 Android 16 ↔ iPad…
- [manuelpaulo/awesome-mitnc](https://github.com/manuelpaulo/awesome-mitnc) 67★ 2,750 projects adopting MITNC (MIT + No Capture 1.1 + original 1.0) — 83 confir…

</details>

<details><summary><b>scans</b>: 15 repos, 4.0k stars</summary>

- [EddizEge/nobody](https://github.com/EddizEge/nobody) 1.3k★ A man who does not exist, drawn live in your browser. Pull his cheek, splash hi…
- [ChaoKapoor750/giskard-ai](https://github.com/ChaoKapoor750/giskard-ai) 644★ Giskard AI is a testing platform that scans machine learning models for bias, p…
- [resarytrew/bookworm](https://github.com/resarytrew/bookworm) 280★ Bookworm is a privacy-first, offline-first 3D reader for PDF/EPUB/FB2/TXT/CBZ w…
- [goelvictoria5002/vispel-duplicate-finder-pro](https://github.com/goelvictoria5002/vispel-duplicate-finder-pro) 212★ Vispel Duplicate Finder Pro; duplicate file detection utility for the Windows d…
- [Cachebignet8552/eset-nod32-antivirus-18](https://github.com/Cachebignet8552/eset-nod32-antivirus-18) 209★ Scans files, memory, and network traffic in real time with signature and behavi…

</details>

<details><summary><b>rattle</b>: 13 repos, 9.5k stars</summary>

- [Bndrwe/bob](https://github.com/Bndrwe/bob) 5.6k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.9k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 406★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [ShuaixinHuang/sculta-rattle](https://github.com/ShuaixinHuang/sculta-rattle) 368★ Sculta is an open-source 3D modeling engine built with Rattle. AI assistants us…
- [codejunkie99/rattlecraft](https://github.com/codejunkie99/rattlecraft) 337★ RattleCraft — layered photo editor with pure Anthropic Rattle core, AnTT formal…

</details>
<!-- starwave:end -->

## 用法

```bash
npx github:Chaoqi31/starwave                           # 最近 14 天的浪潮
npx github:Chaoqi31/starwave --show jev                # 某个浪潮的全部仓库，附 14 天 star 走势
npx github:Chaoqi31/starwave --days 7 --min-stars 100  # 更短的窗口，更高的门槛
npx github:Chaoqi31/starwave --json                    # 完整快照，给脚本和 agent 用
npx github:Chaoqi31/starwave --md                      # Markdown 表格，可以直接贴
```

第一次运行要 3 到 5 分钟，因为 GitHub 搜索 API 每分钟只允许 30 次请求。结果会在 `~/.cache/starwave` 缓存 6 小时，之后再跑是秒出。第一次执行 `npx github:` 还要下载并构建 starwave，实测网速快时 10 秒，网速慢时约 2 分钟。想长期保留 `starwave` 命令，运行 `npm install -g github:Chaoqi31/starwave`。

| 参数 | 默认值 | 含义 |
|---|---|---|
| `--days <n>` | 14 | 近期窗口的天数 |
| `--min-stars <n>` | 40 | 近期仓库的最低 star 数 |
| `--baseline-days <n>` | 60 | 近期窗口之前的基线天数 |
| `--baseline-min-stars <n>` | 150 | 基线仓库的最低 star 数 |
| `--top <n>` | 15 | 每个分区打印多少个浪潮 |
| `--show <id>` | | 列出某个浪潮的全部仓库 |
| `--json`、`--md` | | 输出 JSON 或 Markdown，而不是表格 |
| `--from <file>` | | 读取保存过的抓取结果或快照（`.json` 或 `.json.gz`），不请求 GitHub |
| `--save <file>` | | 保存原始抓取结果 |
| `--no-history` | | 跳过 star 历史（约 500 次请求） |
| `--no-cache`、`--no-color` | | 忽略缓存、纯文本输出 |

## 在 agent 里用

`skills/starwave/SKILL.md` 教 Claude Code、Codex 以及其他读取 `SKILL.md` 的 agent 运行 starwave 并总结结果。装好之后直接问："这周 GitHub 上什么在爆？"

在 Claude Code 里：

```text
/plugin marketplace add Chaoqi31/starwave
/plugin install starwave@starwave
```

用 skills 命令行，适用于任何 agent：

```bash
npx skills add Chaoqi31/starwave
```

## 原理

1. 抓取最近 14 天新建、star 不少于 40 的全部仓库，以及再往前 60 天、star 不少于 150 的仓库作为基线。搜索 API 每次查询最多返回 1,000 条，所以 starwave 按日期切片查询。
2. 把每个仓库变成一组词：名称和描述里的拉丁字母词、复合词拆出的部分（`hermes-jev-skills` 也会拆出 `jev`）、以及 topics，去掉停用词。
3. 先把模板化仓库挑出来。某个仓库的词和另一个 owner 的仓库 Jaccard 相似度达到 0.6，就算作复制品，复制品单独分组。
4. 按突增度给每个词打分：带这个词的近期仓库数，除以基线预测的数量。仓库集合重叠 40% 以上的词合并成一个浪潮。除了浪潮词以外互相毫无共同点的浪潮会被丢掉。
5. 抓取每个浪潮里每个仓库的 star 历史，每次并发 6 个。这样得到最近 3 天的日均 star 和 14 天走势，统计范围和生命周期日均完全一致。

阈值、取值理由以及锁定它们的测试都在 [DESIGN.md](DESIGN.md)（英文）。

## 不装任何东西也能拿到数据

- [chaoqi31.github.io/starwave](https://chaoqi31.github.io/starwave/) 展示今日浪潮。
- [`latest.json`](https://chaoqi31.github.io/starwave/latest.json) 是今日快照，结构见 [DESIGN.md](DESIGN.md#data-shapes-srctypests) 里的 `Snapshot`。
- [`data/YYYY-MM-DD.json.gz`](data) 每天一份快照，每份约 40 KB。

## 当库用

包导出 `detectWaves`、`renderMarkdown`、`renderTable` 和全部类型。库本身不发网络请求，你传入 `Repo[]` 数组即可，比如 `--save capture.json` 保存下来的数据。

```ts
import { readFileSync } from "node:fs";
import { detectWaves, renderMarkdown } from "starwave";

const { recentWindow, baselineWindow, recent, baseline } = JSON.parse(readFileSync("capture.json", "utf8"));
const waves = detectWaves(recent, baseline, { today: "2026-09-30" });
const snapshot = { generatedAt: new Date().toISOString(), recentWindow, baselineWindow, recentCount: recent.length, baselineCount: baseline.length, waves };
console.log(renderMarkdown(snapshot, { top: 10 }));
```

## 常见问题

**被标记的浪潮就是刷星吗？** starwave 不下这个结论。每个标记只说明测到了什么：`same-day` 是 60% 以上的仓库在同一天创建，`few-owners` 是 owner 数不到仓库数的一半，`flat-stars` 是没有任何一个仓库占到总 star 的 10%，`near-duplicate` 是这些仓库由同一个模板复制而来。用 `--show <id>` 自己看一眼那些仓库。

**为什么只看最近 14 天的仓库？** 成熟仓库 GitHub Trending 已经覆盖了。浪潮最先出现在互相借用词汇的新仓库里。

**能读中文、日文、韩文描述吗？** 暂时不能。中日韩文描述只贡献其中的拉丁字母词和 topics。不过很多中文仓库仍然能靠名称和 topics 进入浪潮。

**跑一次要花多少钱？** 只花 API 配额：用你自己的 token，大约 60 次搜索请求和 500 次 star 历史请求。

**阈值是怎么定的？** 在 2026-09-30 的一份抓取数据上调出来的，这份数据也是测试夹具。测试里点名了每个阈值必须保留或排除的仓库。

## Star 历史

[![Chaoqi31/starwave 的 star 历史](https://api.star-history.com/svg?repos=Chaoqi31/starwave&type=Date)](https://star-history.com/#Chaoqi31/starwave&Date)

如果 starwave 比你的信息流更早让你看到了某个浪潮，点个 star，能帮下一个人找到它。

MIT 许可证。
