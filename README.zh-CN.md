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
_recent 3,268 repos  2026-11-21..2026-12-05  stars>=40 · baseline 4,504 repos  2026-09-22..2026-11-20  stars>=150 · generated 2026-12-05 15:40 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+keyless) | 36 | 36 | 7.7k | 2.8k/d | 1.4k/d | ▁▁▁▁▁▁▂▂▃▄▂▄█▂ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **victory** (+gta-vi, gta-6, rdna) | 37 | 35 | 7.2k | 1.4k/d | 785/d | ▁▁▁▂▂▃▆▆▄▄█▆▆▃ | 2026-11-23 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 3 | **hack** (+aimbot, respocket, valorant, hacks, tactical, 12 more) | 46 | 46 | 6.2k | 976/d | 471/d | ▁▁▁▁▁▁▇█▁▇▂▄▂▃ | 2026-11-21 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 4 | **shape** | 17 | 17 | 3.1k | 400/d | 85/d | ▁▁▁▁▁▁█▇▁█▂▁▁▂ | 2026-11-21 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 5 | **blockchain** | 8 | 8 | 2.0k | 346/d | 23/d | ▁▁▁▁▁▁▃▄▂█▃▁▁▁ | 2026-11-24 | [Wangdev0/ebti](https://github.com/Wangdev0/ebti) |
| 6 | **poker-tools** (+holdem, poker, texas, texas-holdem) | 7 | 7 | 1.6k | 244/d | 0/d | ▁▁▁▁▁▁▁▂█▆▁▁▁▁ | 2026-11-28 | [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) |
| 7 | **streamlined** | 9 | 9 | 1.3k | 182/d | 92/d | ▁▁▁▁▁▁▇█▁▁▁▁▁▄ | 2026-11-26 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 8 | **enhancer** | 9 | 9 | 1.3k | 182/d | 59/d | ▁▁▁▁▁▁▇█▁▃▁▂▁▃ | 2026-11-26 | [permanasyidikf-sys/gta-6-vice-city-ps5-remote-play-60fps-letalan](https://github.com/permanasyidikf-sys/gta-6-vice-city-ps5-remote-play-60fps-letalan) |
| 9 | **whatsapp-bot** | 6 | 6 | 747 | 182/d | 148/d | ▁▁▁▁▁▂▂▂▁▁▄█▃▂ | 2026-11-22 | [matheusmongarde/zapflow](https://github.com/matheusmongarde/zapflow) |
| 10 | **remover** | 6 | 6 | 1.3k | 138/d | 70/d | ▁▁▁▂▂██▅▅▄▄▃▁▄ | 2026-11-22 | [xuliang2024/video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, windows-10, setup, download, installer, 522 more) | 781 | 776 | 141.6k | 25.8k/d | 12.0k/d | ▁▁▁▁▁▁▁▄▇█▇▅▁▅ | 2026-11-21 | [wesmar/wsa-next](https://github.com/wesmar/wsa-next) | near-duplicate, flat-stars |
| 2 | **letting** (+alliance, audiokit, plugin-repo, audio-dsp, audiounit, 13 more) | 57 | 56 | 18.6k | 2.7k/d | 926/d | ▁▁▁▁▁▁▁▄███▅▁▁ | 2026-11-28 | [Sanchezcatherine/hola-vpn-plus](https://github.com/Sanchezcatherine/hola-vpn-plus) | same-day, flat-stars |
| 3 | **utility** (+desktop-utility, desktop-package, swapper, windows-tools, desktop-chatgpt, 9 more) | 81 | 81 | 11.0k | 1.5k/d | 637/d | ▁▁▁▁▁▁▇█▄▃▂▃▁▃ | 2026-11-21 | [serkang913/pnpm-desktop](https://github.com/serkang913/pnpm-desktop) | flat-stars |
| 4 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 19 more) | 131 | 110 | 11.7k | 1.5k/d | 1.1k/d | ▁▁▂▂▄▄▄▅▄▇█▆▆▃ | 2026-11-23 | [keyshadougherty70-dev/coregold-usdt-vcc-openai-evaluation-edge-ai-anti-linkage-guide](https://github.com/keyshadougherty70-dev/coregold-usdt-vcc-openai-evaluation-edge-ai-anti-linkage-guide) | near-duplicate, flat-stars |
| 5 | **roblox-executor** (+executor, windows-x64, script-executor, keyless, script-hub, 19 more) | 30 | 22 | 2.8k | 1.2k/d | 806/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▁ | 2026-11-27 | [funklean2023-byte/bloxstrap-roblox-fflags-2026](https://github.com/funklean2023-byte/bloxstrap-roblox-fflags-2026) | near-duplicate, same-day, flat-stars |
| 6 | **grand-theft-auto-6** (+graphics-optimization, gta6-download, gta6-leonida, gta6-pc, gta6-pc-port, 16 more) | 13 | 11 | 1.2k | 1.0k/d | 410/d | ▁▁▁▁▁▁▁▁▁▁▁▃▂█ | 2026-12-02 | [Centiwithincrucible/GTA6-Vice-City-PC-Port](https://github.com/Centiwithincrucible/GTA6-Vice-City-PC-Port) | near-duplicate, same-day |
| 7 | **rpocket** | 49 | 49 | 2.2k | 728/d | 728/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-02 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | near-duplicate, same-day, flat-stars |
| 8 | **mastering** (+waveshare-lcd, wavesplatform, wavesprotocol, loudness, wavesurfer-js, 8 more) | 23 | 23 | 3.8k | 659/d | 222/d | ▁▁▁▁▁▁▄▇▇██▅▁▄ | 2026-11-25 | [riverblack639/waves-cla-76](https://github.com/riverblack639/waves-cla-76) | flat-stars |
| 9 | **cheat** (+rob, fling, trainer, table, counter-strike) | 31 | 31 | 3.1k | 578/d | 260/d | ▂▁▁▁▁▁▇█▁▂▃▄▃▂ | 2026-11-21 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | flat-stars |
| 10 | **boost** (+booster, lag, optimizer, stutter, wardogs, 3 more) | 20 | 20 | 3.1k | 491/d | 134/d | ▁▁▁▁▁▁██▁▆▁▂▁▃ | 2026-11-26 | [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 36 repos, 7.7k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 2.5k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [paulaiyer/logseq-publish](https://github.com/paulaiyer/logseq-publish) 323★ Logseq Publish: static site publishing tool for Windows 10/11, with graph expor…
- [NinjaStation/phonebox-pro](https://github.com/NinjaStation/phonebox-pro) 214★ Community fork of phonebox — turn an old Android phone into a desk panel and to…
- [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) 213★ Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM p…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 213★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…

</details>

<details><summary><b>victory</b>: 37 repos, 7.2k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.2k★ 
- [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified) 504★ An enhanced fork of VIctory, combining performance optimizations, improved NVID…
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 477★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 476★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 343★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…

</details>

<details><summary><b>hack</b>: 46 repos, 6.2k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 852★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [ramarop/arc-raiders-cheat-vejalen](https://github.com/ramarop/arc-raiders-cheat-vejalen) 175★ Arc Raiders companion: live intel and combat aids in one focused tool.
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…

</details>

<details><summary><b>shape</b>: 17 repos, 3.1k stars</summary>

- [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) 350★ An offline sound studio for coding agents. Shape a single keypress or layer a c…
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) 283★ A local-first family portal and 1920x1080 kitchen wall dashboard you can run an…
- [Sleiman-Eid/ralor-dlss5-enhancer](https://github.com/Sleiman-Eid/ralor-dlss5-enhancer) 175★ Tune your visual pipeline, swap presets, and shape the look you want.
- [Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven](https://github.com/Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven) 175★ Shape Slay The Spire 2 runs with a modder-first loader console built by Faleven.
- [ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan](https://github.com/ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan) 175★ Explore, mod, and shape your journey with Hollow Knight Silksong Rosary Silk Cr…

</details>

<details><summary><b>blockchain</b>: 8 repos, 2.0k stars</summary>

- [Wangdev0/ebti](https://github.com/Wangdev0/ebti) 1.2k★ Open-source market event engine. Solana, Robinhood Chain, and file imports beco…
- [femboysforever001-svg/etncraft-electroneum-miner](https://github.com/femboysforever001-svg/etncraft-electroneum-miner) 164★ ETNCRAFT Electroneum Miner: CPU Mining Client for ETN Blockchain Contribution
- [apexwukong23-lgtm/blockrazor-docs](https://github.com/apexwukong23-lgtm/blockrazor-docs) 163★ BlockRazor Docs: English Guide to Solana, BNB Smart Chain, and Ethereum Transac…
- [mrakramamir/ethereum-anomaly-detection](https://github.com/mrakramamir/ethereum-anomaly-detection) 163★ Ethereum Anomaly Detection: Behavioral Analysis and Threat Identification
- [gayradam/math-tezos-smartpy-contract](https://github.com/gayradam/math-tezos-smartpy-contract) 162★ MATH Tezos SmartPy Contract: MATH token contract code for Tezos, - /-MATH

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
