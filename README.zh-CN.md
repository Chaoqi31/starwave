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
_recent 3,936 repos  2026-12-17..2026-12-31  stars>=40 · baseline 5,395 repos  2026-10-18..2026-12-16  stars>=150 · generated 2026-12-31 14:36 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **blood** (+blood-lang, lang, blood-language) | 88 | 79 | 28.8k | 6.2k/d | 4.5k/d | ▁▁▁▁▁▁▂▂▅█▆▆▇▇ | 2026-12-19 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 2 | **developers** | 67 | 65 | 29.6k | 4.0k/d | 3.2k/d | ▁▁▁▁▂▄▇█▄▇▃▅▅▇ | 2026-12-17 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 3 | **rattle** | 16 | 13 | 44.6k | 3.3k/d | 650/d | ▁█▇▅▃▂▂▂▁▁▁▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **mitnc** | 5 | 5 | 26.9k | 2.3k/d | 321/d | ▁▁▄█▄▂▂▁▁▁▁▁▁▁ | 2026-12-19 | [the-shop/mitnc](https://github.com/the-shop/mitnc) |
| 5 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-pc-port-windows, gta6-version-pc, gta-vi-for-pc, 1 more) | 10 | 10 | 2.2k | 696/d | 305/d | ▁▁▁▂▂▁▁▁▁█▁▁▃▅ | 2026-12-18 | [knottyapartme/gta6-pc-port-launcher](https://github.com/knottyapartme/gta6-pc-port-launcher) |
| 6 | **scans** | 12 | 12 | 3.2k | 647/d | 530/d | ▁▁▁▁▁▁▂▂█▃▄█▆▅ | 2026-12-18 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 7 | **how-to-install-rx** (+stem, izotope-windows, stem-separation, izotope-rx-pc, izotope-desktop, 7 more) | 8 | 8 | 4.6k | 516/d | 367/d | ▁▁▁▁▁▁▆█▄▇▂▃▃▄ | 2026-12-22 | [joaquinbrown4440/izotope-cascadia](https://github.com/joaquinbrown4440/izotope-cascadia) |
| 8 | **applies** (+fps-booster, ease, stutters) | 14 | 14 | 3.6k | 468/d | 277/d | ▁▁▁▁▁▂▇▆▆█▂▃▃▄ | 2026-12-17 | [justinc3193/universal-audio-ssl-g-bus-compressor](https://github.com/justinc3193/universal-audio-ssl-g-bus-compressor) |
| 9 | **ehancements** | 8 | 8 | 1.2k | 296/d | 370/d | ▁▁▁▁▁▁▁▁▁▁▂▇▆█ | 2026-12-27 | [Songalberto/simpleocr-pro](https://github.com/Songalberto/simpleocr-pro) |
| 10 | **mark** | 8 | 8 | 1.7k | 286/d | 158/d | ▁▂▁▁▁▁▁▁▂█▁▃▃▁ | 2026-12-18 | [abedelez/assemblium](https://github.com/abedelez/assemblium) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, cons, pros, universal-recipe, 49 more) | 146 | 146 | 59.4k | 7.8k/d | 6.7k/d | ▁▁▁▁▁▁▇█▄▇▂▄▄▆ | 2026-12-22 | [LinhNet1992/runpod-cli](https://github.com/LinhNet1992/runpod-cli) | same-day, flat-stars |
| 2 | **system-utility** (+partition, restores, disk-management, desktop-app, partitions, 22 more) | 83 | 83 | 12.0k | 2.9k/d | 3.6k/d | ▁▁▁▁▁▁▁▁▂▁▂▆▆█ | 2026-12-25 | [coolcraftowl/passmark-wirelessmon-pro-5](https://github.com/coolcraftowl/passmark-wirelessmon-pro-5) | same-day, flat-stars |
| 3 | **users** (+apowersoft, protecting) | 72 | 72 | 10.8k | 2.5k/d | 3.0k/d | ▁▁▁▁▁▁▂▁▁▁▂▆▆█ | 2026-12-17 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 4 | **decentralized-applications** (+smart-contracts, wuthering-waves, epaper, cryptography, wuthering, 13 more) | 36 | 36 | 20.8k | 2.3k/d | 1.6k/d | ▁▁▁▁▁▁▇█▄▇▂▃▃▄ | 2026-12-22 | [choprashashank05/waves-tune](https://github.com/choprashashank05/waves-tune) | same-day, flat-stars |
| 5 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, arturia-pigments-windows-installation, 14 more) | 31 | 31 | 17.9k | 2.0k/d | 1.4k/d | ▁▁▁▁▁▁▇█▄█▂▃▃▄ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 6 | **keyless** (+luau-executor, december, executor, luau, keyless-script, 18 more) | 62 | 62 | 4.4k | 1.8k/d | 549/d | ▁▁▁▁▁█▂▂▁▃▅▁▃▇ | 2026-12-19 | [tazobettas/dress-to-impress-script](https://github.com/tazobettas/dress-to-impress-script) | flat-stars |
| 7 | **autofarm** (+pastebin, scripthub, automates, roblox, auto-farm, 37 more) | 159 | 159 | 11.3k | 1.6k/d | 64/d | ▁▂▁▁▁█▁▁▁▅▁▁▁▁ | 2026-12-18 | [shoulburn-jpg/illegal-soccer-script](https://github.com/shoulburn-jpg/illegal-soccer-script) | same-day, flat-stars |
| 8 | **networking** | 23 | 23 | 4.3k | 1.2k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▂▅▆▅█ | 2026-12-20 | [devzeroo/PacketTriage](https://github.com/devzeroo/PacketTriage) | same-day |
| 9 | **graphic-design** (+corel, graphic, photo-editing, image-editing, photographers) | 32 | 32 | 4.7k | 1.2k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▁▂▆▆█ | 2026-12-27 | [Artemlabs976/enscape-4-full](https://github.com/Artemlabs976/enscape-4-full) | same-day, flat-stars |
| 10 | **weiss** (+softube-weiss-maximizer, maximizer, setup-softube-complete, softube-plugins, eq1, 12 more) | 16 | 16 | 9.3k | 1.0k/d | 732/d | ▁▁▁▁▁▁▇█▄▇▂▃▃▄ | 2026-12-22 | [Marie4403/softube-tape-echoes](https://github.com/Marie4403/softube-tape-echoes) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>blood</b>: 88 repos, 28.8k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 8.2k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 5.8k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) 1.0k★ A native keyboard launcher for macOS, Windows, and Linux, written in Blood.
- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) 714★ Ultra-fast, memory-safe AnyDesk/RustDesk reimagined in Blood: 1.2 MB single bin…
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 702★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…

</details>

<details><summary><b>developers</b>: 67 repos, 29.6k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 6.8k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 590★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Catherineparker9921/huggingface-autotrain](https://github.com/Catherineparker9921/huggingface-autotrain) 588★ Huggingface Autotrain; no-code model training CLI for the Windows desktop; data…
- [Loric56/relab-lx480-complete](https://github.com/Loric56/relab-lx480-complete) 588★ Relab Lx480 Complete is a reverb plugin that emulates the Lexicon 480L hardware…
- [Andrea-ellis1991/llamaindex](https://github.com/Andrea-ellis1991/llamaindex) 587★ Llamaindex; data framework for LLM applications; document indexing, retrieval p…

</details>

<details><summary><b>rattle</b>: 16 repos, 44.6k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.7k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 5.4k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 601★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 404★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>mitnc</b>: 5 repos, 26.9k stars</summary>

- [the-shop/mitnc](https://github.com/the-shop/mitnc) 26.6k★ MIT + No Capture License (MITNC-1.1): MIT-style permissive license excluding Co…
- [wangshihao0726-lang/bmw-cic-sport-data](https://github.com/wangshihao0726-lang/bmw-cic-sport-data) 110★ Universal for BMW E & F-Series CIC (E/F底盘通用) — Strictly read-only native live t…
- [aigogogo123/opd2515-ipados27-flasher](https://github.com/aigogogo123/opd2515-ipados27-flasher) 83★ OPPO Pad Mini (OPD2515) 无损双系统刷 iPadOS 27 刷机工具与 Agent Skill（支持 Android 16 ↔ iPad…
- [CodingLikeCoking/MIT-No-Proprietary-AI](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI) 80★ MIT + NO PROPRIETARY AI License (MIT-NPAI-1.0). MIT-style terms that exclude Cl…
- [manuelpaulo/awesome-mitnc](https://github.com/manuelpaulo/awesome-mitnc) 67★ 2,750 projects adopting MITNC (MIT + No Capture 1.1 + original 1.0) — 83 confir…

</details>

<details><summary><b>gta6-install</b>: 10 repos, 2.2k stars</summary>

- [knottyapartme/gta6-pc-port-launcher](https://github.com/knottyapartme/gta6-pc-port-launcher) 299★ GTA 6 Launcher & GTA 6 PC Port Launcher (VI Launcher) — Rust-powered Windows 10…
- [Destroyerterbarn/PClabs](https://github.com/Destroyerterbarn/PClabs) 292★ 
- [assaleyannjerede-eng/sre-intel-github](https://github.com/assaleyannjerede-eng/sre-intel-github) 284★ Map PE imports, TLS, and virtual files — trace D3D12 and DirectStorage calls
- [jm9924861-jpg/projectshades](https://github.com/jm9924861-jpg/projectshades) 282★ ProjectShades launches GTA VI, verifies mods and saves, and films spawned scene…
- [mrspade85/portwatch](https://github.com/mrspade85/portwatch) 282★ PortWatch tracks community GTA VI PC porting progress, build notes, and blocker…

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
