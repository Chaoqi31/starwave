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
_recent 2,640 repos  2026-11-15..2026-11-29  stars>=40 · baseline 4,375 repos  2026-09-16..2026-11-14  stars>=150 · generated 2026-11-29 15:36 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **utility** (+desktop-application, swapper, deadlock, clipboard-history) | 54 | 54 | 11.8k | 3.6k/d | 2.8k/d | ▁▁▁▁▂▁▁▁▁▅▁▁██ | 2026-11-15 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) |
| 2 | **enhancement** (+upscaler, dlss5) | 12 | 12 | 6.1k | 1.4k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▂▃▃█▆ | 2026-11-15 | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) |
| 3 | **serum** (+desktop-ai, desktop-apps, hyper, desktop-files, desktop-hyper, 17 more) | 24 | 24 | 1.8k | 972/d | 437/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-11-25 | [soulioskostantinos-cloud/xfer-serum-2-helper](https://github.com/soulioskostantinos-cloud/xfer-serum-2-helper) |
| 4 | **modular** | 14 | 14 | 2.4k | 834/d | 749/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-15 | [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) |
| 5 | **mono** (+exposed, clion, goland, ides, jetbrains, 13 more) | 8 | 8 | 1.7k | 748/d | 512/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-11-25 | [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) |
| 6 | **advanced** (+izotope, ozone, izotope-desktop, izotope-rx, izotope-ozone-advanced, 12 more) | 17 | 17 | 2.1k | 620/d | 575/d | ▁▁▁▁▁▁▂▁▁▁▁▁▆█ | 2026-11-16 | [Abdelrahman-H1/photo-imaging-studio](https://github.com/Abdelrahman-H1/photo-imaging-studio) |
| 7 | **streamlined** | 10 | 10 | 1.6k | 577/d | 497/d | ▁▁▁▁▂▁▁▁▁▁▁▁██ | 2026-11-17 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 8 | **agy** | 13 | 12 | 4.1k | 572/d | 585/d | ▁▁▁▁▁▃▂▅▃▆▅▄▆█ | 2026-11-18 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) |
| 9 | **radar** (+overlay, game-overlay, statistics, game-data, game-statistics, 4 more) | 16 | 16 | 1.6k | 503/d | 337/d | ▁▁▁▁▅▁▁▂▁▂▁▂▅█ | 2026-11-17 | [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar) |
| 10 | **macro** | 5 | 5 | 817 | 295/d | 249/d | ▁▁▁▂▁▁▁▁▁▁▁▂██ | 2026-11-18 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, windows-10, setup, download, utilities, 191 more) | 341 | 339 | 28.8k | 18.5k/d | 7.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▄█ | 2026-11-15 | [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | near-duplicate, same-day, flat-stars |
| 2 | **letting** (+drums, shapes, encrypts, audiokit, reverb, 17 more) | 65 | 64 | 3.8k | 3.8k/d | 739/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-28 | [watsonswati500/fig-terminal-pro](https://github.com/watsonswati500/fig-terminal-pro) | same-day, flat-stars |
| 3 | **community-driven** (+community) | 29 | 29 | 5.9k | 2.3k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |
| 4 | **hack** | 21 | 21 | 4.3k | 1.6k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-25 | [GameDEV-Developer/elden-ring-shadow-erdtree-trainer](https://github.com/GameDEV-Developer/elden-ring-shadow-erdtree-trainer) | same-day, flat-stars |
| 5 | **coregold** (+vcc, usdt, applepay, visa, avs, 18 more) | 96 | 88 | 8.2k | 1.1k/d | 967/d | ▁▁▁▁▃▃▁▂▆▅█▆▅▄ | 2026-11-16 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |
| 6 | **shape** | 18 | 18 | 3.2k | 1.1k/d | 1.0k/d | ▁▁▁▁▂▁▁▁▁▁▁▁██ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | same-day |
| 7 | **rbx** (+rbx-scripts, rbxdev, scripts, confident, aura, 1 more) | 12 | 12 | 2.5k | 878/d | 843/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-26 | [aliamor1899-maker/bike-for-egg-enhancer](https://github.com/aliamor1899-maker/bike-for-egg-enhancer) | same-day |
| 8 | **aichecker** (+config-checker, gemeni-checker, gemini-config-checker, lim, lim-seo, 11 more) | 21 | 21 | 5.3k | 380/d | 0/d | █▁▁▁▁▁▁▁▁▁▁▁▁▁ | 2026-11-15 | [YellowLaborerMarket/Gemini-Config-Checker-](https://github.com/YellowLaborerMarket/Gemini-Config-Checker-) | near-duplicate, same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>utility</b>: 54 repos, 11.8k stars</summary>

- [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) 1.3k★ Free open-source Windows clipboard manager with searchable history, image previ…
- [solv4626/steam-achievement-manager-windows](https://github.com/solv4626/steam-achievement-manager-windows) 1.2k★ Free open-source Steam Achievement Manager for Windows to manage game achieveme…
- [ghousiadairyfood-svg/warface-desktop-utility](https://github.com/ghousiadairyfood-svg/warface-desktop-utility) 214★ Warface Desktop Utility: Cross-Platform Windows and macOS Companion Tool
- [ibtsaamshahbaz777-art/grand-theft-auto-mod](https://github.com/ibtsaamshahbaz777-art/grand-theft-auto-mod) 214★ Grand Theft Auto Mod: Single-Player Vehicle, Character and Gameplay Toolkit
- [umbra0688/windows-clipboard-manager-sync](https://github.com/umbra0688/windows-clipboard-manager-sync) 214★ Free open-source Windows clipboard manager with searchable history, smart colle…

</details>

<details><summary><b>enhancement</b>: 12 repos, 6.1k stars</summary>

- [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) 2.7k★ Antigravity 2.0 原生界面增强插件：界面汉化、类 Codex 紧凑排版与阶段汇报、上下文与缓存监控、会话分支及本地用量面板
- [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows) 1.1k★ Free AI image upscaler and photo denoiser for Windows powered by Vulkan GPU acc…
- [alztrk/opentaskbar](https://github.com/alztrk/opentaskbar) 481★ Lightweight macOS-inspired floating dock and taskbar replacement for Windows 10…
- [Zero78413/lossless-scaling-fg](https://github.com/Zero78413/lossless-scaling-fg) 213★ Lossless Scaling FG: Adaptive Frame Generation and Sharpening Workflow
- [contactbenkabour-svg/bdo-enhancement-tool](https://github.com/contactbenkabour-svg/bdo-enhancement-tool) 213★ BDO Enhancement Tool: Plan Fail Stacks and Prioritize Your Black Desert Journey

</details>

<details><summary><b>serum</b>: 24 repos, 1.8k stars</summary>

- [soulioskostantinos-cloud/xfer-serum-2-helper](https://github.com/soulioskostantinos-cloud/xfer-serum-2-helper) 212★ Serum 2 Studio Flow: Preset, Sample and Album Helper for Creative Workflows
- [anfarboy/serum-desktop-utility](https://github.com/anfarboy/serum-desktop-utility) 211★ Serum Desktop Utility: Local Project Path, Cache, and Export Folder Manager
- [Md-Ayaz911/serum-vst](https://github.com/Md-Ayaz911/serum-vst) 210★ Serum VST: Professional Wavetable Synthesizer Desktop Plugin for Audio Producti…
- [Rstewart82/xfer-serum-2](https://github.com/Rstewart82/xfer-serum-2) 62★ Xfer Serum 2: wavetable synthesizer plugin for Windows 10/11, with dual wavetab…
- [NetHighSmall01/stackblitz-desktop](https://github.com/NetHighSmall01/stackblitz-desktop) 61★ Stackblitz Desktop for Windows 10/11. Builds and previews full-stack web apps i…

</details>

<details><summary><b>modular</b>: 14 repos, 2.4k stars</summary>

- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 215★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…
- [BoMaseko/youtube-like-bot](https://github.com/BoMaseko/youtube-like-bot) 214★ YouTube Like Bot: Modular Community Toolkit for Safe Like Testing and Growth
- [Abazerin/anka-switch-2-emulator](https://github.com/Abazerin/anka-switch-2-emulator) 213★ Anka: Windows-Based Switch 2 Emulation Engine with Modular Runtime Architecture
- [UtkarshTiwari21/modular-app-manager](https://github.com/UtkarshTiwari21/modular-app-manager) 213★ Modular App Manager: Selective App Installation with Live Builds for Windows
- [jivanjyoteayurved-arch/cat-love2d-engine](https://github.com/jivanjyoteayurved-arch/cat-love2d-engine) 212★ Cat Love2D Engine: Modular Love2D Framework with Three Architectural Tiers

</details>

<details><summary><b>mono</b>: 8 repos, 1.7k stars</summary>

- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.3k★ Free open-source Windows laptop fan control software with custom cooling profil…
- [ravimonteiro/unity-hub-6](https://github.com/ravimonteiro/unity-hub-6) 63★ Unity Hub 6: Unity project and editor management tool for Windows 10/11, with e…
- [snowgit4329/jetbrains-mps](https://github.com/snowgit4329/jetbrains-mps) 59★ Jetbrains Mps: language-oriented programming environment for Windows 10/11, wit…
- [OrtizNatal1a4/jetbrains-rustrover](https://github.com/OrtizNatal1a4/jetbrains-rustrover) 58★ Jetbrains Rustrover: Rust IDE for Windows 10/11, with borrow checker integratio…
- [scriptor-pro/luciole-mono](https://github.com/scriptor-pro/luciole-mono) 58★ Monospaced version of the Luciole typeface (for visually impaired readers), for…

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
