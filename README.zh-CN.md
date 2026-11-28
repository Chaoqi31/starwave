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
_recent 2,895 repos  2026-11-14..2026-11-28  stars>=40 · baseline 4,707 repos  2026-09-15..2026-11-13  stars>=150 · generated 2026-11-28 15:35 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **desktop-application** | 7 | 7 | 8.2k | 7.0k/d | 1.8k/d | ▁▁▁▁▁▁▁▁▁▁▂▁▁█ | 2026-11-23 | [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) |
| 2 | **utility** (+customizer, organizer, pubg) | 49 | 49 | 11.2k | 5.1k/d | 1.4k/d | ▁▁▁▁▁▂▁▁▁▁▅▁▁█ | 2026-11-15 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) |
| 3 | **streamlined** | 14 | 14 | 2.4k | 1.6k/d | 390/d | ▁▁▁▁▁▂▁▁▁▁▁▁▁█ | 2026-11-17 | [ahmed-bd-noor/monerooceanminer-utility](https://github.com/ahmed-bd-noor/monerooceanminer-utility) |
| 4 | **gta6** (+gta, gta-vi, leonida, gta-6, gtavi, 2 more) | 23 | 22 | 4.5k | 1.1k/d | 730/d | ▁▁▁▁▂▂▂▂▃▅▆▅█▆ | 2026-11-14 | [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) |
| 5 | **video-converter** | 5 | 5 | 3.9k | 938/d | 436/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▅ | 2026-11-23 | [umbradev315/ffmpeg-video-audio-converter](https://github.com/umbradev315/ffmpeg-video-audio-converter) |
| 6 | **community-built** | 6 | 6 | 1.3k | 841/d | 209/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) |
| 7 | **riemann** (+alp, hypothesis) | 10 | 10 | 4.3k | 835/d | 679/d | ▁▁▁▁▁▁▆▄▄▃▃█▆▅ | 2026-11-20 | [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) |
| 8 | **macro** | 8 | 8 | 1.6k | 755/d | 246/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-14 | [gwlf81/dragonwilds-build-blueprints-mod](https://github.com/gwlf81/dragonwilds-build-blueprints-mod) |
| 9 | **modders** | 5 | 5 | 1.1k | 630/d | 175/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [avijieetturjo/bhop-browser-game](https://github.com/avijieetturjo/bhop-browser-game) |
| 10 | **cat** | 7 | 6 | 3.5k | 607/d | 638/d | ▁▁▁▁▁▁▁▁▄▅▆▇█▅ | 2026-11-21 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **patcher** (+windows-10, portable, setup, windows-11, suite, 10 more) | 237 | 234 | 47.8k | 47.6k/d | 15.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [lindawu10389/stable-cascade-stage-a-pro-patcher-installer](https://github.com/lindawu10389/stable-cascade-stage-a-pro-patcher-installer) | same-day, flat-stars |
| 2 | **cheats** (+trainer, cheat, menu, mod, rob, 5 more) | 164 | 162 | 33.3k | 32.3k/d | 10.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-23 | [gigarectorpulse/Universal-Gaming-Hub](https://github.com/gigarectorpulse/Universal-Gaming-Hub) | same-day, flat-stars |
| 3 | **roblox-script** (+farm, roblox, scr, auto, scri, 4 more) | 149 | 143 | 29.8k | 29.8k/d | 9.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-27 | [tylerk9406/forsaken-roblox-script](https://github.com/tylerk9406/forsaken-roblox-script) | near-duplicate, same-day, flat-stars |
| 4 | **roblox-executor** (+executor, luau, roblox) | 30 | 30 | 5.9k | 5.9k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-27 | [ewabennett38892/xeno-luau-ide](https://github.com/ewabennett38892/xeno-luau-ide) | near-duplicate, same-day |
| 5 | **community-driven** | 27 | 27 | 5.7k | 3.4k/d | 948/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [shravanxx/signal-ai-chatbot](https://github.com/shravanxx/signal-ai-chatbot) | same-day, flat-stars |
| 6 | **enhancement** (+frame-generation, dlss5) | 16 | 16 | 6.4k | 2.8k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▂▂▂█ | 2026-11-15 | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | same-day |
| 7 | **hack** | 16 | 16 | 3.2k | 1.9k/d | 542/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-25 | [sinra77/among-us-offline-source-code](https://github.com/sinra77/among-us-offline-source-code) | same-day |
| 8 | **shape** | 17 | 17 | 3.1k | 1.6k/d | 522/d | ▁▁▁▁▁▂▁▁▁▁▁▁▁█ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | same-day |
| 9 | **modular** | 13 | 13 | 2.3k | 1.3k/d | 376/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-15 | [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) | same-day |
| 10 | **coregold** (+vcc, usdt, applepay, visa, avs, 17 more) | 96 | 88 | 8.5k | 1.3k/d | 1.3k/d | ▁▁▂▁▂▃▃▁▂▆▅█▆▅ | 2026-11-14 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>desktop-application</b>: 7 repos, 8.2k stars</summary>

- [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) 1.4k★ Fast, free Windows image viewer with photo browsing, editing, folder management…
- [quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor) 1.4k★ Free open-source Windows PDF editor to merge, split, rotate, crop, reorder and …
- [peak85-sketch/stardew-valley-mod-manager](https://github.com/peak85-sketch/stardew-valley-mod-manager) 1.4k★ Free open-source Stardew Valley mod manager for Windows with SMAPI support, mod…
- [nocta1554/windows-video-downloader-gui](https://github.com/nocta1554/windows-video-downloader-gui) 1.3k★ Free open-source Windows video downloader GUI for YouTube and 1,000+ websites, …
- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.3k★ Free open-source Windows laptop fan control software with custom cooling profil…

</details>

<details><summary><b>utility</b>: 49 repos, 11.2k stars</summary>

- [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) 1.3k★ Free open-source Windows clipboard manager with searchable history, image previ…
- [solv4626/steam-achievement-manager-windows](https://github.com/solv4626/steam-achievement-manager-windows) 1.2k★ Free open-source Steam Achievement Manager for Windows to manage game achieveme…
- [umbra0688/windows-clipboard-manager-sync](https://github.com/umbra0688/windows-clipboard-manager-sync) 214★ Free open-source Windows clipboard manager with searchable history, smart colle…
- [sumitganiger757-web/genesis-miner](https://github.com/sumitganiger757-web/genesis-miner) 212★ Genesis Miner: Pre-Configured Secure Desktop Utility Deployment Environment
- [Bola123456/fortnite-skin-changer](https://github.com/Bola123456/fortnite-skin-changer) 211★ Fortnite Skin Changer: Customize and Preview Rare Skins Locally

</details>

<details><summary><b>streamlined</b>: 14 repos, 2.4k stars</summary>

- [ahmed-bd-noor/monerooceanminer-utility](https://github.com/ahmed-bd-noor/monerooceanminer-utility) 212★ MoneroOceanMiner Utility: Streamlined Node Configuration Performance Tuning
- [RYukiii/appointease-appointment-system](https://github.com/RYukiii/appointease-appointment-system) 211★ Appointease Appointment System: Streamlined Booking Platform with Admin Dashboa…
- [mmrdaveloper-ui/aion-2-prompt-engineering](https://github.com/mmrdaveloper-ui/aion-2-prompt-engineering) 211★ Aion 2 Prompt Engineering automation script for streamlined setup and prompt wo…
- [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) 211★ Community-friendly TikTok Reporting Bot for streamlined appeals and violation r…
- [i40396379-dotcom/whalefeed-utility](https://github.com/i40396379-dotcom/whalefeed-utility) 210★ Whalefeed Utility: Cross-Platform Desktop Toolkit for Streamlined Workflow Auto…

</details>

<details><summary><b>gta6</b>: 23 repos, 4.5k stars</summary>

- [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) 858★ Curated list of open-source GTA VI (GTA 6) reverse engineering tools, RAGE 9 / …
- [LooperSalty/AnyXboxX](https://github.com/LooperSalty/AnyXboxX) 550★ AnyXboxX — prototype d'émulateur Xbox Series X (HLE du GDK sur Unicorn)
- [HSgod/ps5-fpsunlocker-gta6](https://github.com/HSgod/ps5-fpsunlocker-gta6) 513★ Unlock FPS on Grand Theft Auto VI for jailbroken PS5 [.elf]
- [vuyp/gta6-pc-race](https://github.com/vuyp/gta6-pc-race) 392★ Automatically maintained tracking site for PC ports of the GTA VI Xbox Build. T…
- [pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS) 336★ Attempting to run GTA VI on macOS.

</details>

<details><summary><b>video-converter</b>: 5 repos, 3.9k stars</summary>

- [umbradev315/ffmpeg-video-audio-converter](https://github.com/umbradev315/ffmpeg-video-audio-converter) 1.3k★ Free open-source FFmpeg GUI for Windows to convert video and audio, batch proce…
- [kai415-debug/ffmpeg-video-audio-converter](https://github.com/kai415-debug/ffmpeg-video-audio-converter) 1.1k★ Free Windows FFmpeg GUI for video and audio conversion, batch transcoding, and …
- [Nebula4207/av1-video-encoder-gui](https://github.com/Nebula4207/av1-video-encoder-gui) 1.1k★ Free Windows AV1 video encoder GUI for aomenc, rav1e, SVT-AV1, NVENC, Quick Syn…
- [ArcheonX/youtube-downloader](https://github.com/ArcheonX/youtube-downloader) 207★ YouTube Downloader: Visual Media Workflow for Creators
- [Ehopatoo/capcut-pro-banorin-video-editor](https://github.com/Ehopatoo/capcut-pro-banorin-video-editor) 81★ Capcut Pro Banorin Video Editor provides a video editing workspace for timeline…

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
