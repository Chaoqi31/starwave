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
_recent 3,043 repos  2026-11-26..2026-12-10  stars>=40 · baseline 4,661 repos  2026-09-27..2026-11-25  stars>=150 · generated 2026-12-10 22:51 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **larp** (+rdna) | 9 | 8 | 17.0k | 3.6k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▇█▇▆▅ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 2 | **portable** (+windows-x64, remappable, module-loader, hotkeys, portable-app) | 59 | 59 | 9.9k | 2.2k/d | 1.2k/d | ▁▂▂▃▄▃▅▆▂▂▂▂█▅ | 2026-11-26 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 3 | **hack** (+aimbot, respocket, tactical, readouts, undetected, 10 more) | 62 | 62 | 8.4k | 1.5k/d | 619/d | ▁▇█▁▅▂▃▂▃▂▂▅▂▃ | 2026-11-26 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 4 | **cve-2026-142748** (+nemesiis) | 5 | 5 | 698 | 698/d | 185/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-09 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 5 | **victory** (+mod-menu) | 32 | 31 | 6.6k | 611/d | 270/d | ▂▄▄▄▄█▆▅▃▂▂▃▂▃ | 2026-11-26 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 6 | **tarkov** (+escape-from-tarkov, spt) | 7 | 7 | 554 | 430/d | 184/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-08 | [Centershocontact/tarkov-quest-guide](https://github.com/Centershocontact/tarkov-quest-guide) |
| 7 | **macro** | 10 | 10 | 1.4k | 413/d | 111/d | ▁▇█▁▁▁▃▁▁▁▁▁▁▆ | 2026-11-26 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |
| 8 | **sniper** (+jito, perp) | 10 | 9 | 981 | 342/d | 164/d | ▁▇█▁▁▁▁▁▁▁▁▃▇▇ | 2026-11-26 | [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) |
| 9 | **shape** | 19 | 19 | 3.1k | 320/d | 86/d | ▁▇█▁▅▂▁▁▂▁▂▁▂▂ | 2026-11-26 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) |
| 10 | **post-quantum** (+cryptography, pqc, quantum) | 9 | 9 | 1.5k | 310/d | 221/d | ▁▁▁▁▁▁▁▃▃█▇▇█▆ | 2026-12-03 | [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **directx-11** (+performance-tuning, configuration, win32-api, cmake, directx-12, 17 more) | 43 | 43 | 5.8k | 2.9k/d | 902/d | ▁▁▁▁█▁▁▁▁▁▁▁▁▇ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, same-day, flat-stars |
| 2 | **software-engineering** (+windows-10, windows-app, utilities, windows-11, activated, 7 more) | 132 | 131 | 15.8k | 2.5k/d | 370/d | ▁▁▁▁▁▁▁▁█▁▁▁▁▂ | 2026-11-26 | [EnesKeremAYDIN/SeniorMode](https://github.com/EnesKeremAYDIN/SeniorMode) | near-duplicate, same-day, flat-stars |
| 3 | **game-tool** (+overlay, game-overlay, timers, dota2, dota-2, 6 more) | 21 | 21 | 3.4k | 2.5k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 4 | **presets** (+apply, blender-extension, tweaker, saved, config-optimizer, 2 more) | 31 | 31 | 3.9k | 2.3k/d | 451/d | ▁▃▂▂▃▂▂▃▁▁▂▁▅█ | 2026-11-26 | [eltirera1986/tumblewick-sim](https://github.com/eltirera1986/tumblewick-sim) | flat-stars |
| 5 | **values** (+save-editor, restore, save, savegame, unlocks, 5 more) | 33 | 33 | 2.2k | 2.1k/d | 728/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-08 | [jay1523joshi/microsoft-excel-raderen](https://github.com/jay1523joshi/microsoft-excel-raderen) | same-day, flat-stars |
| 6 | **coregold** (+vcc, usdt, visa, applepay, ustd, 37 more) | 147 | 126 | 11.0k | 1.3k/d | 838/d | ▂▃▄▃▅▇▆█▄▁▃▅▄▅ | 2026-11-26 | [Henriettepedersen30/Stablecoin-Payment-Gateway](https://github.com/Henriettepedersen30/Stablecoin-Payment-Gateway) | near-duplicate, flat-stars |
| 7 | **cheat** (+trainer, rob, fling, table, robrun, 20 more) | 44 | 44 | 4.2k | 1.1k/d | 441/d | ▁▇█▁▂▂▄▂▂▁▁▁█▄ | 2026-11-26 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | near-duplicate, same-day, flat-stars |
| 8 | **utility** (+rely, loadout, maintain, protect) | 68 | 68 | 9.5k | 1.1k/d | 345/d | ▁▇█▁▃▁▂▁▂▁▂▂▂▂ | 2026-11-26 | [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) | flat-stars |
| 9 | **setup** (+travelers, failed, basic, otp, worldwide) | 40 | 40 | 4.9k | 795/d | 366/d | ▁▇█▁▂▁▁▁▂▁▁▂▃▂ | 2026-11-26 | [ichikuruma22-star/agent-hub](https://github.com/ichikuruma22-star/agent-hub) | flat-stars |
| 10 | **autofarm** (+pastebin, roblox, scripthub, on-screen, info) | 19 | 19 | 1.5k | 740/d | 493/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>larp</b>: 9 repos, 17.0k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 15.6k★ Mirror (read-only). LarpCity development moved to https://git.larpcity.xyz/larp…
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 358★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 353★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs
- [VGLALALA/ReVictory-RDNA3](https://github.com/VGLALALA/ReVictory-RDNA3) 348★ Run the Xbox Series version of the game on Windows from your own copy, tuned fo…
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 170★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…

</details>

<details><summary><b>portable</b>: 59 repos, 9.9k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.6k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) 209★ Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM p…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 202★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…
- [Tracktercharge/RustyFiles-X](https://github.com/Tracktercharge/RustyFiles-X) 202★ Community fork of RustyFiles — a fast file manager for Windows and macOS that n…
- [Yottaflatrack/ExplorerPatcher](https://github.com/Yottaflatrack/ExplorerPatcher) 199★ Restores the Windows 10 taskbar, Start menu, Alt+Tab and File Explorer ribbon o…

</details>

<details><summary><b>hack</b>: 62 repos, 8.4k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 1.4k★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…
- [jalaazakh-hash/apexleg-menu-vederin](https://github.com/jalaazakh-hash/apexleg-menu-vederin) 174★ In-game guidance on tap—Vederin menus surface match intel and controls.

</details>

<details><summary><b>cve-2026-142748</b>: 5 repos, 698 stars</summary>

- [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) 243★ NemesIIS-CVE-2026-142748-Exploit
- [dinosn/CVE-2026-142748](https://github.com/dinosn/CVE-2026-142748) 177★ PoC for CVE-2026-142748 (NemesIIS): unauthenticated RCE in IIS + ASP.NET Framew…
- [cssxn/CVE-2026-142748](https://github.com/cssxn/CVE-2026-142748) 107★ 
- [ynsmroztas/IISniper](https://github.com/ynsmroztas/IISniper) 97★ IISniper - NemesIIS (CVE-2026-142748) Pre-Auth RCE for IIS + ASP.NET Framework
- [bdziyi/CVE-2026-142748](https://github.com/bdziyi/CVE-2026-142748) 74★ CVE-2026-142748 (NemesIIS) 单文件利用工具：35 条 WinSxS 载体路径、检测/命令执行/反弹 shell，仅标准库

</details>

<details><summary><b>victory</b>: 32 repos, 6.6k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.3k★ 
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 656★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 478★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 351★ GTA VI Mod Menu / Trainer for VIctory, foxhound & darner
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 324★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…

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
