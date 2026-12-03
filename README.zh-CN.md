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
_recent 3,270 repos  2026-11-19..2026-12-03  stars>=40 · baseline 4,435 repos  2026-09-20..2026-11-18  stars>=150 · generated 2026-12-03 07:29 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **gdk** (+xbox-series, d3d12, rdna2) | 11 | 11 | 15.6k | 1.6k/d | 1.4k/d | ▁▁▁▁█▆▂▃▂▂▂▄▃▃ | 2026-11-20 | [xcl-dev/xcl](https://github.com/xcl-dev/xcl) |
| 2 | **shape** (+save-editor) | 19 | 19 | 3.5k | 594/d | 450/d | ▁▁▁▁▁▁▁▁▇█▂█▃▂ | 2026-11-19 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 3 | **modular** | 13 | 13 | 2.2k | 504/d | 239/d | ▁▁▁▁▁▁▁▁▇█▃▄▂▄ | 2026-11-22 | [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) |
| 4 | **holdem** (+poker, texas, texas-holdem, poker-tools) | 8 | 8 | 1.9k | 384/d | 224/d | ▁▁▁▁▁▁▁▁▁▃█▆▁▁ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 5 | **rob** | 10 | 10 | 797 | 276/d | 176/d | ▁▁▄▁▅▁▂▁▁▁▁██▄ | 2026-11-21 | [Jaikrishna-2309/rob-run-aim](https://github.com/Jaikrishna-2309/rob-run-aim) |
| 6 | **cam** | 8 | 8 | 1.6k | 268/d | 393/d | ▁▁▁▁▁▁▁▁▁▂▃█▃▂ | 2026-11-22 | [simsek-linda/powermill-autodesk](https://github.com/simsek-linda/powermill-autodesk) |
| 7 | **executor** | 9 | 9 | 1.1k | 227/d | 100/d | ▁▁▁▁▁▁▁▁▃▅█▄▂▂ | 2026-11-24 | [Blackfrost-AI/Ablagent](https://github.com/Blackfrost-AI/Ablagent) |
| 8 | **acp** | 8 | 8 | 1.3k | 219/d | 79/d | ▁▁█▆▄▃▄▂▄▅▃▂▃▅ | 2026-11-19 | [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |
| 9 | **dsp** | 5 | 5 | 1.2k | 202/d | 217/d | ▁▁▁▁▁▁▁▁▃▆███▅ | 2026-11-24 | [rain-loud-1985/izotope-iris-2](https://github.com/rain-loud-1985/izotope-iris-2) |
| 10 | **macro** | 9 | 9 | 1.2k | 173/d | 77/d | ▁▁▁▁▁▁▁▁▇█▁▄▁▂ | 2026-11-20 | [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **activator** (+crack, setup, download, portable, x64, 50 more) | 331 | 329 | 50.5k | 11.9k/d | 8.8k/d | ▁▁▁▁▁▁▁▁▁▂█▆▄▃ | 2026-11-20 | [syncproxybyte/crystaldiskinfo-pro](https://github.com/syncproxybyte/crystaldiskinfo-pro) | flat-stars |
| 2 | **software-engineering** (+windows-app, windows-10, installer, utilities, windows-11, 24 more) | 140 | 139 | 44.7k | 7.9k/d | 9.8k/d | ▁▁▁▁▁▁▁▁▁▄▇██▅ | 2026-11-23 | [Buggo404/RID-Uninstaller](https://github.com/Buggo404/RID-Uninstaller) | near-duplicate, flat-stars |
| 3 | **aimbot** (+wallhack, hack, cheat, cheats, trainer, 25 more) | 198 | 198 | 17.1k | 4.6k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▂▂█▃▁▂ | 2026-11-20 | [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) | near-duplicate, flat-stars |
| 4 | **letting** (+mixes, shapes, producers, vocals, audiokit, 25 more) | 67 | 66 | 21.9k | 4.3k/d | 4.8k/d | ▁▁▁▁▁▁▁▁▁▄███▅ | 2026-11-25 | [rogersgalih80/plugin-boutique-carbon-electra](https://github.com/rogersgalih80/plugin-boutique-carbon-electra) | same-day, flat-stars |
| 5 | **autofarm** (+roblox-script, pastebin, roblox-scripts, keyless, scripthub, 9 more) | 124 | 124 | 9.4k | 3.0k/d | 74/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-11-20 | [Nishasree123/rbxsig-php-library](https://github.com/Nishasree123/rbxsig-php-library) | same-day, flat-stars |
| 6 | **rpocket** (+streamline, telegrambot, rpg, fling, boost, 1 more) | 124 | 124 | 5.2k | 2.5k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-20 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | near-duplicate, same-day, flat-stars |
| 7 | **utility** (+desktop-utility, desktop-package, windows-tools, deadlock, related, 1 more) | 67 | 67 | 9.0k | 2.0k/d | 736/d | ▁▁▁▁▁▁▁▁▇█▄▃▂▄ | 2026-11-19 | [WestNode99/pentax-digital-camera-utility-5](https://github.com/WestNode99/pentax-digital-camera-utility-5) | flat-stars |
| 8 | **performance-tuning** (+directx-11, multithreading, configuration, directx-12, cmake, 7 more) | 35 | 35 | 4.7k | 1.9k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▄ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, same-day, flat-stars |
| 9 | **coregold** (+vcc, usdt, applepay, november, googlepay, 15 more) | 112 | 104 | 10.9k | 1.3k/d | 1.1k/d | ▂▂▁▂▅▅█▇▇█▆█▇▆ | 2026-11-19 | [Henriettepedersen30/Stablecoin-Payment-Gateway](https://github.com/Henriettepedersen30/Stablecoin-Payment-Gateway) | near-duplicate, flat-stars |
| 10 | **desktop-ai** (+hyper, desktop-apps, serum, desktop-files, desktop-hyper, 13 more) | 20 | 20 | 6.3k | 1.1k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▄███▅ | 2026-11-25 | [script-lab-true-35/bruno-desktop-pro](https://github.com/script-lab-true-35/bruno-desktop-pro) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>gdk</b>: 11 repos, 15.6k stars</summary>

- [xcl-dev/xcl](https://github.com/xcl-dev/xcl) 9.1k★ Xbox Series compatibility layer for Windows - runs console game code natively, …
- [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) 3.3k★ A compatibility layer that runs Xbox Series (GDK) executables on Windows: conso…
- [zortos293/XSEmu](https://github.com/zortos293/XSEmu) 1.6k★ Experimental Xbox Series X\|S (GDK) title runner for Windows, built on the XCL t…
- [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) 861★ A modern Windows launcher that automatically sets up, updates, builds, and laun…
- [PlutonusDev/OpenEra](https://github.com/PlutonusDev/OpenEra) 235★ An open-source compatibility layer and runtime environment for running Xbox One…

</details>

<details><summary><b>shape</b>: 19 repos, 3.5k stars</summary>

- [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) 332★ An offline sound studio for coding agents. Shape a single keypress or layer a c…
- [Sazheng70/izotope-tonal-balance](https://github.com/Sazheng70/izotope-tonal-balance) 331★ Izotope Tonal Balance for Windows 10/11. Analyzes your mix against genre refere…
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) 225★ A local-first family portal and 1920x1080 kitchen wall dashboard you can run an…
- [Sleiman-Eid/ralor-dlss5-enhancer](https://github.com/Sleiman-Eid/ralor-dlss5-enhancer) 177★ Tune your visual pipeline, swap presets, and shape the look you want.
- [Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven](https://github.com/Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven) 177★ Shape Slay The Spire 2 runs with a modder-first loader console built by Faleven.

</details>

<details><summary><b>modular</b>: 13 repos, 2.2k stars</summary>

- [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) 319★ Native Instruments Reaktor 6 Blocks: modular synthesis rack environment for Win…
- [PrivateInverter/ComfyUI](https://github.com/PrivateInverter/ComfyUI) 215★ Node-based GUI, API and backend for diffusion models. Build image, video and au…
- [ryslavy/matcher](https://github.com/ryslavy/matcher) 211★ Liquid Glass Android TV / Google TV launcher, 8 localized modular add-ons, seas…
- [azzeddinemaadane3-eng/after-effects-nodemar-motion-design](https://github.com/azzeddinemaadane3-eng/after-effects-nodemar-motion-design) 175★ Build modular motion design workflows in After Effects with structured node-bas…
- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 168★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…

</details>

<details><summary><b>holdem</b>: 8 repos, 1.9k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 363★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 275★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 269★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 255★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 227★ AI poker coach that reads your hand histories: why you lose from the small blin…

</details>

<details><summary><b>rob</b>: 10 repos, 797 stars</summary>

- [Jaikrishna-2309/rob-run-aim](https://github.com/Jaikrishna-2309/rob-run-aim) 173★ In-game aim and run aids with clear on-screen cues.
- [terry-holmes71/devlabs](https://github.com/terry-holmes71/devlabs) 128★ 
- [basintypespot/rob-run-cheat](https://github.com/basintypespot/rob-run-cheat) 93★ rob run cheat 2026
- [basil2471/Rob-Run-Cheats](https://github.com/basil2471/Rob-Run-Cheats) 84★ Rob Run Cheats — Windows 10 / 11 (x64) standalone package and configuration wor…
- [codytony/Rob-Run-Cheat-2026-December](https://github.com/codytony/Rob-Run-Cheat-2026-December) 74★ The Latest Rob Run Cheat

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
| `--from <file>` | | 读取保存过的抓取结果或快照（`.json` 或 `.json.gz`），跳过仓库搜索；缺失的 star 历史仍可能通过 GitHub 获取 |
| `--save <file>` | | 保存原始抓取结果 |
| `--no-history` | | 跳过 star 历史（约 500 次请求） |
| `--no-cache`、`--no-color` | | 忽略缓存、纯文本输出 |

要在不使用 GitHub token、不请求 API 的情况下重放保存的数据，请同时使用 `--from` 和 `--no-history`：

```bash
npx github:Chaoqi31/starwave --from data/2026-09-30.json.gz --no-history --md
```

`--from` 会跳过仓库搜索。默认情况下，如果有可用的 token，starwave 仍会为没有 `daily` 数据的浪潮补抓 star 历史。`--no-history` 会跳过这一步，并保留快照中已有的历史数据。原始抓取结果不包含 star 历史，所以离线输出没有最近 3 天的日均增量和 14 天走势图。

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
