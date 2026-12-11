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
_recent 2,836 repos  2026-11-27..2026-12-11  stars>=40 · baseline 4,932 repos  2026-09-28..2026-11-26  stars>=150 · generated 2026-12-11 23:36 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+windows-x64, remappable, hotkeys, module-loader, portable-app) | 64 | 63 | 12.3k | 3.3k/d | 1.7k/d | ▂▂▃▄▃▇▅▂▂▂▂█▆▆ | 2026-11-27 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **larp** (+rdna) | 12 | 11 | 18.2k | 3.2k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▇█▇▆▆▄ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 3 | **pure-rust** | 7 | 4 | 19.1k | 2.2k/d | 1.6k/d | ▁▁▁▁▁▅█▅▅▄▄▃▅▄ | 2026-12-02 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 4 | **presets** (+stutter-fix, saved, config-optimizer, tweaker, entries, 2 more) | 32 | 32 | 3.6k | 1.2k/d | 680/d | ▃▂▂▄▁▂▃▂▁▂▁▅█▅ | 2026-11-27 | [Archmorattle/ExplorerPatcher-Enhanced](https://github.com/Archmorattle/ExplorerPatcher-Enhanced) |
| 5 | **blender-extension** (+game-ready) | 6 | 5 | 2.6k | 686/d | 518/d | ▁▁▁▁▁▁▁▁▁▁█▇▅▁ | 2026-12-07 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) |
| 6 | **cve-2026-142748** (+nemesiis, asp, asp.net, iis) | 6 | 6 | 980 | 479/d | 295/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 7 | **victory** (+mod-menu) | 26 | 26 | 5.7k | 452/d | 142/d | ▄▄▄▄█▆▄▃▂▂▂▂▂▂ | 2026-11-27 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 8 | **designing** | 8 | 3 | 626 | 298/d | 158/d | ▁▁▁▁▁▂▃▂▁▂▂█▇█ | 2026-12-02 | [Justin-sky/experience-engine-skill](https://github.com/Justin-sky/experience-engine-skill) |
| 9 | **unreal-engine-5** (+marvel-rivals, interactive-map) | 7 | 7 | 888 | 297/d | 182/d | ▂▂▁▃▁▁▁▁▁▁▁▁█▁ | 2026-11-27 | [jojojotb/marvel-rivals-ue5-external-bounding-box-lenomir](https://github.com/jojojotb/marvel-rivals-ue5-external-bounding-box-lenomir) |
| 10 | **conversion** | 14 | 12 | 1.8k | 258/d | 158/d | ▁▁▁▅▂▂▃█▂▂▅▄▆▃ | 2026-11-28 | [sarwarner/dark-social-attribution](https://github.com/sarwarner/dark-social-attribution) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-10, windows-app, windows-11, utilities, activated, 4 more) | 132 | 128 | 15.4k | 1.9k/d | 399/d | ▁▁▁▁▁▁▁█▁▁▁▁▁▁ | 2026-11-27 | [Gostox/pioneer-dj-rekordbox-nobaron](https://github.com/Gostox/pioneer-dj-rekordbox-nobaron) | near-duplicate, same-day, flat-stars |
| 2 | **coregold** (+vcc, usdt, visa, applepay, ustd, 40 more) | 158 | 115 | 12.1k | 1.8k/d | 1.2k/d | ▂▂▃▄▆▆▇▃▁▂▅▅▇█ | 2026-11-27 | [AlbertusPecori930129/coregold-usdt-vcc-shopify-independent-store-plugins-billing](https://github.com/AlbertusPecori930129/coregold-usdt-vcc-shopify-independent-store-plugins-billing) | near-duplicate, flat-stars |
| 3 | **performance-tuning** (+directx-11, win32-api, cmake, directx-12, multithreading, 17 more) | 47 | 47 | 6.4k | 1.6k/d | 903/d | ▁▁▁█▁▁▁▁▁▁▁▁▆▁ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, flat-stars |
| 4 | **game-tool** (+overlay, game-overlay, timers, game-companion, dota-2, 1 more) | 21 | 21 | 3.4k | 1.4k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▂ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 5 | **values** (+restore, save, save-editor, profiles, unlocks, 5 more) | 33 | 33 | 2.1k | 1.0k/d | 703/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-08 | [jay1523joshi/microsoft-excel-raderen](https://github.com/jay1523joshi/microsoft-excel-raderen) | same-day, flat-stars |
| 6 | **autofarm** (+scripthub, on-screen, info, pastebin, roblox, 2 more) | 25 | 25 | 1.9k | 641/d | 11/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day, flat-stars |
| 7 | **setup** (+travelers, maintain, one-command, desktop-utility) | 38 | 37 | 3.8k | 617/d | 386/d | ▇█▁▃▁▁▁█▁▁▂▆▅▃ | 2026-11-27 | [nurkhairfitron-eng/fl-studio-installer-dedaven](https://github.com/nurkhairfitron-eng/fl-studio-installer-dedaven) | flat-stars |
| 8 | **comprehensive** (+focused) | 10 | 2 | 679 | 436/d | 192/d | ▁▁▁▁▁▁▁▁▁▁▃▄▄█ | 2026-12-07 | [PhoenixYin13/awesome-quant-econophysics](https://github.com/PhoenixYin13/awesome-quant-econophysics) | same-day, few-owners |
| 9 | **digital-art** (+image-manipulation, photo-management, color-grading, graphic-design, image-analysis, 1 more) | 10 | 10 | 1.3k | 371/d | 215/d | ▁▁▁█▁▁▁▁▁▁▁▁█▁ | 2026-11-27 | [Leandrojps7/illustrator-kalin-vector-design](https://github.com/Leandrojps7/illustrator-kalin-vector-design) | near-duplicate, same-day |
| 10 | **rob** (+configuration-management, rob-run, mod-menu, desktop-software, desktop-tools, 11 more) | 12 | 12 | 878 | 271/d | 261/d | ▁▁▁▁▁▂▁▁▁▁▁█▁▁ | 2026-12-02 | [BeastStorekeeperPlan/ROB-RUN-Aim-WH-Cheats](https://github.com/BeastStorekeeperPlan/ROB-RUN-Aim-WH-Cheats) | near-duplicate, same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 64 repos, 12.3k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.8k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [ampdonortrolley/antimicrox-Enhanced](https://github.com/ampdonortrolley/antimicrox-Enhanced) 477★ Unofficial enhanced fork of AntiMicroX 3.4.1 (GPL-3.0). Per-game auto profiles,…
- [ActivistHide/BorderlessGaming-Enhanced](https://github.com/ActivistHide/BorderlessGaming-Enhanced) 475★ Unofficial enhanced fork of Borderless Gaming 9.5.9 (GPL-2.0). Rule engine, pro…
- [AlchemistModify/Sparrow-Wallet-Enhanced](https://github.com/AlchemistModify/Sparrow-Wallet-Enhanced) 466★ Unofficial enhanced fork of Sparrow Wallet 2.3.0 (Apache-2.0). Portable vault, …
- [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) 223★ Portable Windows exe for chatting with local GGUF models - just run it, pick a …

</details>

<details><summary><b>larp</b>: 12 repos, 18.2k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 16.1k★ LarpCity main repository. Read-only mirror: git.larpcity.xyz/larpcity/larp
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 409★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 396★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 356★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs
- [VGLALALA/ReVictory-RDNA3](https://github.com/VGLALALA/ReVictory-RDNA3) 350★ Run the Xbox Series version of the game on Windows from your own copy, tuned fo…

</details>

<details><summary><b>pure-rust</b>: 7 repos, 19.1k stars</summary>

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 18.4k★ A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative…
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) 206★ Pure-Rust/WASM zero-dependency headless 3D renderer with opt-in Apple Metal 3 H…
- [sungkue/FormFrame](https://github.com/sungkue/FormFrame) 152★ Zero-dependency pure-Rust 37-op headless 3D CLI (CPU 0% GPU default + optional …
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) 98★ Pure-Rust (Native + WASM) headless rigging, kinematics & procedural animation e…
- [raspy135/Tsuki](https://github.com/raspy135/Tsuki) 86★ Pure-Rust O(1)-VRAM continual RL & self-distillation engine for SmallTide (Qwen…

</details>

<details><summary><b>presets</b>: 32 repos, 3.6k stars</summary>

- [Archmorattle/ExplorerPatcher-Enhanced](https://github.com/Archmorattle/ExplorerPatcher-Enhanced) 476★ Unofficial enhanced fork of ExplorerPatcher 26100.6 (GPL-2.0). Settings GUI ove…
- [LuckyHead11/ViceLauncher](https://github.com/LuckyHead11/ViceLauncher) 304★ Launcher for GTA VI PC port projects tracked at buildwatch.online. Installs, bu…
- [Eizovoid/gta-vi-ps5-patches](https://github.com/Eizovoid/gta-vi-ps5-patches) 301★ GTA VI XML patches for PS5 and PS5 Pro (PPSA38500). Includes 47 entries for 01.…
- [Spymcconnector/hyperframes-studio-plus](https://github.com/Spymcconnector/hyperframes-studio-plus) 204★ Community fork of HyperFrames — the open-source AI video editor where you write…
- [joeseesun/qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) 186★ 乔木 UI 学习 Antigravity 插件：13,500+ 真实设计图库、62 个交互组件词典、44 种视觉风格与 Vibe Coding 复刻工作台 \|…

</details>

<details><summary><b>blender-extension</b>: 6 repos, 2.6k stars</summary>

- [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) 1.4k★ AI assistant and MCP bridge for Blender: chat with a local or cloud model that …
- [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) 715★ Free AI for Blender that edits only what you select: draw a region, pick faces …
- [skalolfira1981/unfoldry-uv](https://github.com/skalolfira1981/unfoldry-uv) 124★ UV toolkit for Blender: smart seams, one-click UV unwrap, checker maps, texel d…
- [ciotamarno1971/sinewly-rig](https://github.com/ciotamarno1971/sinewly-rig) 111★ Auto-rig add-on for Blender: one-click humanoid and quadruped rigs, bone placem…
- [ciotamarno1971/plinthwise-print](https://github.com/ciotamarno1971/plinthwise-print) 110★ Plinthwise print: a 3D printing add-on for Blender. Check manifold, overhangs a…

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
