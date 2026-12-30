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
_recent 3,572 repos  2026-12-16..2026-12-30  stars>=40 · baseline 5,391 repos  2026-10-17..2026-12-15  stars>=150 · generated 2026-12-30 14:24 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **blood** (+blood-lang, systems-programming, lang) | 63 | 57 | 23.6k | 5.9k/d | 4.2k/d | ▁▁▁▁▁▁▁▂▃▅█▆▇▇ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 2 | **developers** (+suites) | 64 | 63 | 26.9k | 3.9k/d | 2.4k/d | ▁▁▁▁▁▂▄▇█▄▇▃▅▅ | 2026-12-17 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 3 | **rattle** | 16 | 13 | 44.1k | 3.5k/d | 639/d | ▁▁█▇▅▃▂▂▂▁▁▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **voice-control** | 21 | 21 | 11.4k | 1.2k/d | 971/d | ▁▂▃▃▂▄▄█▃▃▂▄▅▃ | 2026-12-16 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) |
| 5 | **detects** | 5 | 4 | 1.8k | 922/d | 573/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-27 | [farrashaykar/not-just-x](https://github.com/farrashaykar/not-just-x) |
| 6 | **scans** | 13 | 13 | 2.9k | 690/d | 462/d | ▁▁▃▁▁▁▁▂▂█▂▄▇▅ | 2026-12-18 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 7 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-pc-port-windows, gta6-console-emulator, gta6-version-pc, 2 more) | 11 | 11 | 2.4k | 614/d | 221/d | ▁▁▁▁▁▂▁▁▁▁█▂▂▃ | 2026-12-21 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |
| 8 | **enemies** (+walls, plots) | 17 | 17 | 3.6k | 512/d | 0/d | ▁▁▄▁▁▁▁▁▁▁█▁▁▁ | 2026-12-18 | [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) |
| 9 | **applies** (+ease, fps-booster) | 13 | 13 | 3.3k | 473/d | 169/d | ▁▁▁▁▁▁▂▇▆▆█▂▃▃ | 2026-12-17 | [justinc3193/universal-audio-ssl-g-bus-compressor](https://github.com/justinc3193/universal-audio-ssl-g-bus-compressor) |
| 10 | **individual** | 6 | 6 | 4.0k | 373/d | 169/d | ▁▁▂█▄▂▂▂▃▂▂▁▂▂ | 2026-12-16 | [emberian/swarmholler](https://github.com/emberian/swarmholler) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, universal-recipe, cons, pros, 52 more) | 145 | 145 | 52.9k | 8.0k/d | 4.4k/d | ▁▁▁▁▁▁▁▇█▄▇▂▅▄ | 2026-12-22 | [Code-smalL-red/universal-audio-emt-140-plate-reverb](https://github.com/Code-smalL-red/universal-audio-emt-140-plate-reverb) | flat-stars |
| 2 | **system-utility** (+partition, restores, desktop-app, partitions, disk-management, 25 more) | 82 | 82 | 9.0k | 2.9k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▇ | 2026-12-25 | [Aldo0704/aomei-partition-pro](https://github.com/Aldo0704/aomei-partition-pro) | same-day, flat-stars |
| 3 | **decentralized-applications** (+smart-contracts, wuthering-waves, epaper, cryptography, wuthering, 20 more) | 33 | 33 | 17.9k | 2.2k/d | 1.0k/d | ▁▁▁▁▁▁▁▇█▄▇▂▃▃ | 2026-12-22 | [farai64/waves-primary-source-expander](https://github.com/farai64/waves-primary-source-expander) | same-day, flat-stars |
| 4 | **users** (+apowersoft, permanent, regions) | 64 | 64 | 7.6k | 2.2k/d | 1.7k/d | ▁▁▁▁▁▁▁▂▂▁▂▂█▇ | 2026-12-16 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 5 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, setup-arturia-v-collection, 15 more) | 31 | 31 | 16.8k | 2.1k/d | 964/d | ▁▁▁▁▁▁▁▇█▄█▂▃▃ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 6 | **audio-effects** (+loc, devil, soundtoys, alterboy, primaltap, 22 more) | 24 | 24 | 10.2k | 1.3k/d | 530/d | ▁▁▁▁▁▁▁▇█▇▇▂▃▃ | 2026-12-22 | [RAQUELDESAI/soundtoys-5](https://github.com/RAQUELDESAI/soundtoys-5) | same-day, flat-stars |
| 7 | **graphic-design** (+graphic, corel, photo-editing, image-editing, photographers) | 32 | 32 | 3.5k | 1.2k/d | 953/d | ▁▁▁▁▁▁▁▁▁▁▁▂█▇ | 2026-12-27 | [Netsnow40/image-line-sytrus-full](https://github.com/Netsnow40/image-line-sytrus-full) | same-day, flat-stars |
| 8 | **cheats** (+spawn) | 28 | 28 | 7.0k | 1.2k/d | 20/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-12-18 | [getawte/phantom-blade-zero-resp-enhancement](https://github.com/getawte/phantom-blade-zero-resp-enhancement) | same-day, flat-stars |
| 9 | **weiss** (+softube-weiss-maximizer, maximizer, setup-softube-complete, reverb, softube-plugins, 14 more) | 17 | 17 | 9.2k | 1.2k/d | 557/d | ▁▁▁▁▁▁▁▇█▄▇▂▃▃ | 2026-12-22 | [Marie4403/softube-tape-echoes](https://github.com/Marie4403/softube-tape-echoes) | same-day |
| 10 | **converts** (+compresses, signs, merging) | 27 | 27 | 3.0k | 920/d | 719/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▇ | 2026-12-19 | [BAAI-Brain-Inspired-Group/braintoken](https://github.com/BAAI-Brain-Inspired-Group/braintoken) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>blood</b>: 63 repos, 23.6k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 7.4k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 5.3k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) 746★ A native keyboard launcher for macOS, Windows, and Linux, written in Blood.
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 636★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 492★ A deterministic rendering engine in Rust, with WebKit views and hardware media …

</details>

<details><summary><b>developers</b>: 64 repos, 26.9k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 6.5k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 556★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Moreiramarilyn/cursor-rules](https://github.com/Moreiramarilyn/cursor-rules) 555★ For developers using AI coding agents, Cursor Rules is the rules file collectio…
- [nowakandres/pieces-for-developers](https://github.com/nowakandres/pieces-for-developers) 552★ Pieces For Developers; AI productivity companion for the Windows desktop; on-de…
- [obinnaalmeida/fly-machines](https://github.com/obinnaalmeida/fly-machines) 552★ For developers running app backends close to users, Fly Machines launches and s…

</details>

<details><summary><b>rattle</b>: 16 repos, 44.1k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.5k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 5.1k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 601★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 402★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>voice-control</b>: 21 repos, 11.4k stars</summary>

- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.4k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.6k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.4k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [AliSharjeell/BUADive](https://github.com/AliSharjeell/BUADive) 1.2k★ Ultra Fast Computer Use Agent Built in Rust. Speak while it works. Change your …
- [sherwinvishesh/bungee](https://github.com/sherwinvishesh/bungee) 853★ The open-source desktop agent you can rewind. Say the job, watch it done in you…

</details>

<details><summary><b>detects</b>: 5 repos, 1.8k stars</summary>

- [farrashaykar/not-just-x](https://github.com/farrashaykar/not-just-x) 663★ Anti-slop and humanizer skill for every medium, in English, Indonesian and Mand…
- [elsyegvirre/Clipboard-crypto-guard](https://github.com/elsyegvirre/Clipboard-crypto-guard) 517★ Real-time Windows clipboard security monitor that detects and blocks crypto-cli…
- [elsyegvirre/Priv-esc-auditor](https://github.com/elsyegvirre/Priv-esc-auditor) 510★ Windows local privilege escalation (LPE) auditor and auto-remediator that detec…
- [karimrocha456/dr-web-katana](https://github.com/karimrocha456/dr-web-katana) 105★ Detects and blocks malicious files and URLs in real time on Windows endpoints u…
- [commonLuke/slop-detector](https://github.com/commonLuke/slop-detector) 42★ The code from my video where I try to build an AI that detects AI images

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
