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
_recent 3,338 repos  2026-11-16..2026-11-30  stars>=40 · baseline 4,421 repos  2026-09-17..2026-11-15  stars>=150 · generated 2026-11-30 19:18 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **desktop-application** (+windows-application) | 9 | 9 | 8.4k | 4.0k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▁█▄▃ | 2026-11-26 | [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) |
| 2 | **scripting** | 11 | 11 | 3.4k | 2.6k/d | 645/d | ▁▁▁▁▁▁▁▁▁▁▁▂▃█ | 2026-11-25 | [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) |
| 3 | **game-tools** | 6 | 6 | 3.2k | 2.6k/d | 643/d | ▁▁▁▁▁▁▁▁▁▁▁▃▃█ | 2026-11-27 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) |
| 4 | **c-plus-plus** | 5 | 5 | 3.7k | 2.5k/d | 863/d | ▁▁▁▁▁▁▁▁▁▁▁▇▅█ | 2026-11-27 | [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) |
| 5 | **holdem** (+poker, texas, texas-holdem) | 5 | 5 | 1.3k | 935/d | 177/d | ▁▁▁▁▁▁▂▂▂▁▂▂▂█ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 6 | **shape** (+modder) | 19 | 19 | 3.5k | 897/d | 863/d | ▁▁▁▂▁▁▁▁▁▁▁█▇▁ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 7 | **inspect** | 8 | 5 | 1.6k | 652/d | 179/d | ▁▁▁▃▅▃▃▃▄▃▆▅▄█ | 2026-11-18 | [hoangsvit/google-ai](https://github.com/hoangsvit/google-ai) |
| 8 | **riemann** (+alp, hypothesis) | 10 | 10 | 4.6k | 621/d | 299/d | ▁▁▁▁▆▄▄▃▃█▆▅▃▂ | 2026-11-20 | [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) |
| 9 | **streamlined** | 11 | 11 | 1.8k | 475/d | 495/d | ▁▁▁▂▁▁▁▁▁▁▁██▁ | 2026-11-17 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 10 | **macro** (+loot-filter) | 10 | 10 | 1.6k | 443/d | 391/d | ▁▁▁▁▁▁▁▁▁▁▁██▁ | 2026-11-18 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **roblox-script** (+autofarm, pastebin, script-gui, roblox-scripts, keyless, 21 more) | 326 | 326 | 74.4k | 73.7k/d | 24.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | near-duplicate, same-day, flat-stars |
| 2 | **activator** (+crack, x64, portable, patch, setup, 31 more) | 331 | 331 | 76.0k | 71.7k/d | 22.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [oatraven/pro-tools-audio-x64](https://github.com/oatraven/pro-tools-audio-x64) | same-day, flat-stars |
| 3 | **mod-menu** (+aimbot, external-cheat, wallhack, trainer, cheats, 18 more) | 205 | 205 | 44.4k | 41.4k/d | 14.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [tantivyassembly/american-truck-simulator-companion-x64](https://github.com/tantivyassembly/american-truck-simulator-companion-x64) | flat-stars |
| 4 | **windows-x64** (+fp8, webui, installer, cuda, stable-diffusion) | 70 | 70 | 17.3k | 17.3k/d | 5.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-29 | [Graysons504/liveportrait-webui](https://github.com/Graysons504/liveportrait-webui) | near-duplicate, same-day, flat-stars |
| 5 | **mev** (+crypto-bot, copy-trading, mev-bot, sniper-bot, sniper, 13 more) | 53 | 53 | 13.3k | 12.2k/d | 4.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [egretprairie62787/solana-bot-cli](https://github.com/egretprairie62787/solana-bot-cli) | same-day, flat-stars |
| 6 | **game-mods** (+mod-manager, modding, cplusplus, mods, game-development, 2 more) | 14 | 14 | 7.7k | 6.3k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▂▁▁▃▂█ | 2026-11-23 | [peak85-sketch/stardew-valley-mod-manager](https://github.com/peak85-sketch/stardew-valley-mod-manager) | same-day |
| 7 | **utility** (+desktop-utility, serum, desktop-package, keyshot, hyper, 23 more) | 86 | 86 | 17.5k | 5.0k/d | 3.9k/d | ▁▁▁▁▁▁▁▁▄▁▁██▅ | 2026-11-17 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) | flat-stars |
| 8 | **software-engineering** (+utilities, windows-10, windows-app, windows-11, compressor, 12 more) | 66 | 66 | 10.1k | 2.1k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▄█ | 2026-11-18 | [Buggo404/RID-Uninstaller](https://github.com/Buggo404/RID-Uninstaller) | same-day, flat-stars |
| 9 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 18 more) | 115 | 100 | 10.1k | 1.4k/d | 944/d | ▁▁▁▃▃▁▂▆▅█▇▆▅▄ | 2026-11-16 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |
| 10 | **community-driven** | 24 | 24 | 4.9k | 1.3k/d | 1.6k/d | ▁▁▁▁▁▁▁▁▁▁▁██▁ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>desktop-application</b>: 9 repos, 8.4k stars</summary>

- [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) 1.8k★ Fast, free Windows image viewer with photo browsing, editing, folder management…
- [nocta1554/windows-video-downloader-gui](https://github.com/nocta1554/windows-video-downloader-gui) 1.6k★ Free open-source Windows video downloader GUI for YouTube and 1,000+ websites, …
- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.5k★ Free open-source Windows laptop fan control software with custom cooling profil…
- [Ash793318/windows-hardware-monitor](https://github.com/Ash793318/windows-hardware-monitor) 1.4k★ Free open-source Windows hardware monitoring app for CPU, GPU, RAM, SSD tempera…
- [zephyr-85/windows-dlss-fsr-xess-manager](https://github.com/zephyr-85/windows-dlss-fsr-xess-manager) 481★ Free Windows GUI to download, manage, and swap NVIDIA DLSS, AMD FSR, and Intel …

</details>

<details><summary><b>scripting</b>: 11 repos, 3.4k stars</summary>

- [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) 495★ Free open-source DOOM engine port for Windows with OpenGL, Vulkan rendering, ad…
- [Wispbyte8777/unreal-engine-lua-modding-toolkit](https://github.com/Wispbyte8777/unreal-engine-lua-modding-toolkit) 488★ Free Windows Unreal Engine 4/5 mod loader, Lua scripting framework, SDK generat…
- [Ivory-73/cyberpunk-2077-modding-framework](https://github.com/Ivory-73/cyberpunk-2077-modding-framework) 471★ Free Cyberpunk 2077 modding framework for Windows with Lua scripting, developer…
- [ghost075364/luau-windows-runtime](https://github.com/ghost075364/luau-windows-runtime) 469★ Free standalone Luau runtime for Windows with async APIs, scripting tools, file…
- [Dev0518-eng/bee-swarm-macro-windows](https://github.com/Dev0518-eng/bee-swarm-macro-windows) 456★ Free open-source Bee Swarm Simulator macro for Windows with automated farming, …

</details>

<details><summary><b>game-tools</b>: 6 repos, 3.2k stars</summary>

- [dazacode/vilauncher](https://github.com/dazacode/vilauncher) 867★ VILauncher by the VIPortLive team: install, update and play community game proj…
- [loop474/league-of-legends-client-toolkit](https://github.com/loop474/league-of-legends-client-toolkit) 476★ Free open-source League of Legends client manager, LCU API toolkit, automation …
- [Ivory153/path-of-exile-build-planner](https://github.com/Ivory153/path-of-exile-build-planner) 469★ Free offline Path of Exile build planner for skill trees, character stats, DPS …
- [pixel-1396/oldschool-runescape-client](https://github.com/pixel-1396/oldschool-runescape-client) 465★ Free open-source Old School RuneScape client for Windows with plugins, game enh…
- [willow58-lab/path-of-exile-price-checker](https://github.com/willow58-lab/path-of-exile-price-checker) 465★ Free open-source Path of Exile trade tool for instant item price checking, mark…

</details>

<details><summary><b>c-plus-plus</b>: 5 repos, 3.7k stars</summary>

- [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) 1.8k★ Free open-source KVM software to share one keyboard and mouse across multiple W…
- [elkar84/openxcom-windows-strategy-game](https://github.com/elkar84/openxcom-windows-strategy-game) 511★ Free open-source X-COM UFO Defense and Terror from the Deep remake with turn-ba…
- [Moth34342/openjk-star-wars-jedi-engine](https://github.com/Moth34342/openjk-star-wars-jedi-engine) 480★ Open-source Star Wars Jedi Academy and Jedi Outcast game engine for Windows, Li…
- [pixel273594/dungeon-keeper-open-source-rts](https://github.com/pixel273594/dungeon-keeper-open-source-rts) 469★ Free open-source Dungeon Keeper remake and fan expansion with enhanced gameplay…
- [Dusk4906/heroes3-open-source-game-engine](https://github.com/Dusk4906/heroes3-open-source-game-engine) 454★ Free open-source Heroes of Might and Magic III game engine for Windows, Linux, …

</details>

<details><summary><b>holdem</b>: 5 repos, 1.3k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 320★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 273★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 266★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 247★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 233★ AI poker coach that reads your hand histories: why you lose from the small blin…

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
