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
_recent 3,662 repos  2026-11-18..2026-12-02  stars>=40 · baseline 4,419 repos  2026-09-19..2026-11-17  stars>=150 · generated 2026-12-02 02:40 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **victory** | 23 | 21 | 4.0k | 816/d | 630/d | ▁▁▁▁▁▁▁▃▃▇█▅▅█ | 2026-11-24 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 2 | **holdem** (+poker, texas, texas-holdem, poker-tools) | 8 | 8 | 1.9k | 495/d | 503/d | ▁▁▁▁▁▁▁▁▁▁▃█▆▁ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 3 | **modular** | 17 | 17 | 2.7k | 460/d | 273/d | ▁▁▁▁▁▁▁▁▁▇█▃▄▂ | 2026-11-22 | [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) |
| 4 | **macro** (+loot-filter) | 10 | 10 | 1.4k | 243/d | 128/d | ▁▁▁▁▁▁▁▁▂▇█▁▆▁ | 2026-11-18 | [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) |
| 5 | **streamlined** | 8 | 8 | 1.1k | 181/d | 0/d | ▁▂▁▁▁▁▁▁▁▇█▁▁▁ | 2026-11-18 | [siceloheaven-bit/mintmousse-console](https://github.com/siceloheaven-bit/mintmousse-console) |
| 6 | **modders** | 6 | 6 | 1.1k | 179/d | 78/d | ▁▁▁▁▁▁▁▁▁▇█▂▂▂ | 2026-11-25 | [patelnoor8615/unreal-editor-fortnite](https://github.com/patelnoor8615/unreal-editor-fortnite) |
| 7 | **tesla** | 7 | 7 | 812 | 108/d | 78/d | ▁▁▂▅▂█▆▄▃▃▄▃▇▄ | 2026-11-19 | [nbald/volta-forever](https://github.com/nbald/volta-forever) |
| 8 | **whatsapp-web** | 5 | 5 | 407 | 46/d | 16/d | ▁▂▂▅▂▂█▆▆▆▇▃▂▃ | 2026-11-19 | [Shirtep/WA-audio-stickers](https://github.com/Shirtep/WA-audio-stickers) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **portable** (+solana-trading-bot, x64, portable-app, sniper, windows-x64, 54 more) | 579 | 577 | 118.9k | 55.7k/d | 38.9k/d | ▁▁▁▁▁▁▁▁▁▁▁█▃▁ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) | near-duplicate, flat-stars, same-day |
| 2 | **roblox-script** (+roblox-scripts, autofarm, pastebin, scripthub, keyless, 21 more) | 297 | 297 | 57.4k | 27.8k/d | 19.0k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-11-26 | [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | same-day, flat-stars |
| 3 | **aimbot** (+wallhack, mod-menu, external-cheat, hack, cheats, 30 more) | 348 | 348 | 63.6k | 26.1k/d | 19.8k/d | ▁▁▁▁▁▁▁▁▁▁▁█▂▁ | 2026-11-18 | [tantivyassembly/american-truck-simulator-companion-x64](https://github.com/tantivyassembly/american-truck-simulator-companion-x64) | near-duplicate, same-day, flat-stars |
| 4 | **software-engineering** (+setup, download, windows-10, windows-app, installer, 113 more) | 305 | 304 | 77.3k | 17.4k/d | 22.1k/d | ▁▁▁▁▁▁▁▁▁▁▄▇█▆ | 2026-11-18 | [wesmar/wsa-next](https://github.com/wesmar/wsa-next) | near-duplicate, same-day, flat-stars |
| 5 | **luau-executor** (+roblox-executor, executor, script-executor, solara) | 53 | 53 | 10.8k | 5.2k/d | 3.6k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-11-29 | [rickhayashi296/codex-executor-luau](https://github.com/rickhayashi296/codex-executor-luau) | same-day, flat-stars |
| 6 | **letting** (+shapes, producers, audiokit, encrypts, alliance, 16 more) | 66 | 65 | 17.1k | 4.2k/d | 5.0k/d | ▁▁▁▁▁▁▁▁▁▁▄██▆ | 2026-11-25 | [raymondsantoso77/atlas-vpn-premium](https://github.com/raymondsantoso77/atlas-vpn-premium) | same-day, flat-stars |
| 7 | **utility** (+desktop-utility, desktop-package, lag, keyshot, desktop-etcher, 8 more) | 74 | 74 | 10.7k | 1.8k/d | 1.2k/d | ▁▂▁▁▁▁▁▁▁▇█▅▄▂ | 2026-11-18 | [sergio-fisher/tana-desktop](https://github.com/sergio-fisher/tana-desktop) | flat-stars |
| 8 | **coregold** (+vcc, usdt, applepay, googlepay, billing, 15 more) | 110 | 102 | 9.5k | 1.2k/d | 880/d | ▁▂▂▁▂▅▅█▇▇▆▅▇▄ | 2026-11-18 | [bensafifatima57-svg/coregold-usdt-vcc-okx-binance-fiat-crypto-guide](https://github.com/bensafifatima57-svg/coregold-usdt-vcc-okx-binance-fiat-crypto-guide) | near-duplicate, flat-stars |
| 9 | **community-driven** | 24 | 24 | 3.8k | 653/d | 15/d | ▁▁▁▁▁▁▁▁▁▇█▁▁▁ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |
| 10 | **shape** (+modder) | 21 | 21 | 3.3k | 552/d | 310/d | ▁▂▁▁▁▁▁▁▁██▁▇▁ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>victory</b>: 23 repos, 4.0k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 974★ 
- [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified) 498★ An enhanced fork of VIctory, combining performance optimizations, improved NVID…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 412★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 384★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [Slaktarn700/SlaktarnVI](https://github.com/Slaktarn700/SlaktarnVI) 283★ Linux + AMD Radeon only. Valhalla, by Slaktarn: an Xbox Series compatibility la…

</details>

<details><summary><b>holdem</b>: 8 repos, 1.9k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 349★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 277★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 271★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 257★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 229★ AI poker coach that reads your hand histories: why you lose from the small blin…

</details>

<details><summary><b>modular</b>: 17 repos, 2.7k stars</summary>

- [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) 263★ Arturia Synthi V: modular EMS synth emulation plugin for Windows 10/11, with pi…
- [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) 250★ Native Instruments Reaktor 6 Blocks: modular synthesis rack environment for Win…
- [ryslavy/matcher](https://github.com/ryslavy/matcher) 182★ Liquid Glass Android TV / Google TV launcher, 8 localized modular add-ons, seas…
- [azzeddinemaadane3-eng/after-effects-nodemar-motion-design](https://github.com/azzeddinemaadane3-eng/after-effects-nodemar-motion-design) 175★ Build modular motion design workflows in After Effects with structured node-bas…
- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 168★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…

</details>

<details><summary><b>macro</b>: 10 repos, 1.4k stars</summary>

- [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) 177★ Auto flask and dodge roll support for Path of Exile 2 combat.
- [kuangyu064-cmyk/path-of-exile-2-map-reveal-zoom-out-kadalor](https://github.com/kuangyu064-cmyk/path-of-exile-2-map-reveal-zoom-out-kadalor) 174★ Track reveals and zoom out further in Path Of Exile 2 with Kadalor.
- [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) 164★ FxDeck FiveM Controls - Your Pocket for FiveM and RedM
- [choclito007/omniclicker](https://github.com/choclito007/omniclicker) 164★ OmniClicker: X11 and Wayland autoclicker for Linux, native input synthesis
- [iharsh01/anime-adventures-helper](https://github.com/iharsh01/anime-adventures-helper) 163★ Anime Adventures Helper: Auto Farm, Banner Sniper, ESP and More for Windows

</details>

<details><summary><b>streamlined</b>: 8 repos, 1.1k stars</summary>

- [siceloheaven-bit/mintmousse-console](https://github.com/siceloheaven-bit/mintmousse-console) 165★ MintMousse Console: A polished web console for streamlined project contribution.
- [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) 164★ Community-friendly TikTok Reporting Bot for streamlined appeals and violation r…
- [starxz-commit/easywinget-web-gui](https://github.com/starxz-commit/easywinget-web-gui) 164★ EasyWinget Web GUI: Streamlined Software Management for Windows Package Manager
- [RYukiii/appointease-appointment-system](https://github.com/RYukiii/appointease-appointment-system) 162★ Appointease Appointment System: Streamlined Booking Platform with Admin Dashboa…
- [kamalnandana/viruagent-automation-cli](https://github.com/kamalnandana/viruagent-automation-cli) 162★ ViruAgent Automation CLI: AI agent-powered command-line system for streamlined …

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
