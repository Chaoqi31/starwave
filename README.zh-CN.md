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
_recent 3,815 repos  2026-12-14..2026-12-28  stars>=40 · baseline 5,576 repos  2026-10-15..2026-12-13  stars>=150 · generated 2026-12-28 16:45 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, desktop-agent, freefall, 2 more) | 27 | 27 | 67.5k | 5.7k/d | 2.0k/d | ▁▇█▅▅▃▃▃▃▃▂▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang, systems-programming) | 52 | 49 | 15.8k | 5.1k/d | 4.1k/d | ▁▁▁▁▁▁▁▁▁▂▃▅█▇ | 2026-12-19 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 3 | **rattle** | 14 | 11 | 42.8k | 4.0k/d | 681/d | ▁▁▁▁█▇▅▃▂▂▂▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **dchai** (+dchai.in, uncensored-ai-chat, uncensored-ai-image-video-generator, ai-futa-generator, futa, 2 more) | 7 | 7 | 12.9k | 2.1k/d | 885/d | ▁▁▁▁▁▁▂█▁▁▃▁▃▂ | 2026-12-14 | [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) |
| 5 | **lossless** (+lossless-scaling-git-version) | 14 | 14 | 3.3k | 1.3k/d | 365/d | ▁▁▁▅▃▂▃▃▃▄▅▆█▅ | 2026-12-14 | [Lavenderbytreat/Lossless-Scaling-Desktop](https://github.com/Lavenderbytreat/Lossless-Scaling-Desktop) |
| 6 | **modeled** (+obsession) | 17 | 17 | 7.9k | 918/d | 917/d | ▂▃▃▃▃▂▁▁▁▇█▄█▃ | 2026-12-14 | [Star-sand-bear/fuse-audio-labs-flywheel](https://github.com/Star-sand-bear/fuse-audio-labs-flywheel) |
| 7 | **adding** | 16 | 16 | 8.5k | 917/d | 1.0k/d | ▃▃▃▂▂▂▁▁▁▇█▄█▃ | 2026-12-14 | [merge-online/sql-prompt-11](https://github.com/merge-online/sql-prompt-11) |
| 8 | **chaos** (+vray, chaos-vray-6-for-maya-tutorial, chaos-vray, nuke, v-ray) | 19 | 19 | 8.3k | 713/d | 798/d | ▄▄▅▇▇▄▁▁▁▆▇▆█▅ | 2026-12-14 | [PriyaJiang/chaos-scatter](https://github.com/PriyaJiang/chaos-scatter) |
| 9 | **enemies** | 16 | 16 | 3.3k | 671/d | 752/d | ▁▁▁▁▄▁▁▁▁▁▁▁█▁ | 2026-12-18 | [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) |
| 10 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-console-emulator, gta-vi-for-pc) | 9 | 9 | 2.1k | 647/d | 589/d | ▁▁▁▁▁▁▁▂▁▁▁▁█▂ | 2026-12-20 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **composers** (+virtual-instrument, orchestral, strings, percussion, brass, 258 more) | 223 | 223 | 115.4k | 9.2k/d | 9.6k/d | ▄▄▅█▇▅▁▁▁▆▇▄█▅ | 2026-12-14 | [seagitbyte1990/steinberg-spectralayers-pro-11](https://github.com/seagitbyte1990/steinberg-spectralayers-pro-11) | near-duplicate, same-day, flat-stars |
| 2 | **wuthering** (+wuthering-waves, sound-waves, decentralized-applications, smart-contracts, waveshare, 58 more) | 113 | 113 | 53.2k | 7.7k/d | 6.7k/d | ▁▁▂▂▂▂▁▁▁▇█▄█▂ | 2026-12-14 | [ruby-gomes/waves-greg-wells-pianocentric](https://github.com/ruby-gomes/waves-greg-wells-pianocentric) | same-day, flat-stars |
| 3 | **arturia** (+dx7, arturia-keylab, keylab, pigments, setup-arturia-v-collection, 34 more) | 73 | 73 | 34.8k | 4.7k/d | 4.0k/d | ▂▂▂▃▃▂▁▁▁▇█▄█▂ | 2026-12-14 | [Redbuildstone21/razorsql-10](https://github.com/Redbuildstone21/razorsql-10) | same-day, flat-stars |
| 4 | **modulation** (+electra, tone2, daw-plugin, fabfilter-pro-bundle, tone2-electra-3-synthesizer-windows, 45 more) | 67 | 67 | 35.4k | 4.2k/d | 4.5k/d | ▂▂▂▂▁▁▁▁▁▇█▄█▃ | 2026-12-14 | [Loricetin07/baby-audio-pitch-drift](https://github.com/Loricetin07/baby-audio-pitch-drift) | flat-stars |
| 5 | **developers** (+server-side-rendering) | 57 | 57 | 23.9k | 3.7k/d | 3.0k/d | ▁▁▁▂▂▂▁▁▁▇█▄█▂ | 2026-12-14 | [opendev50/devart-dbforge-studio-sql-server-7](https://github.com/opendev50/devart-dbforge-studio-sql-server-7) | same-day, flat-stars |
| 6 | **producers** (+mastering-digital-image-alchemy, native-instruments-komplete, baby-audio, audio-driven-talking-face, toontrack, 1 more) | 67 | 67 | 35.0k | 3.5k/d | 3.6k/d | ▃▃▃▄▄▃▁▁▁▆█▄█▄ | 2026-12-14 | [santiagorastogi2008/audiothing-vinyl-strip](https://github.com/santiagorastogi2008/audiothing-vinyl-strip) | flat-stars |
| 7 | **vintage** (+verb, audiothing-speakers-tutorial, vintage-style, directions, routing-engine, 6 more) | 50 | 50 | 24.6k | 3.1k/d | 3.0k/d | ▂▂▂▂▂▂▁▁▁▇█▄█▃ | 2026-12-14 | [Nasserv1999/softube-tube-tech-smps-2b](https://github.com/Nasserv1999/softube-tube-tech-smps-2b) | flat-stars |
| 8 | **langchain** (+indexes, autogen, pydantic, llmops, pydantic-v2, 1 more) | 33 | 33 | 15.1k | 2.5k/d | 2.1k/d | ▁▁▁▁▁▁▁▁▁▇█▄▇▂ | 2026-12-22 | [l0ud-fox03/mastra-ai](https://github.com/l0ud-fox03/mastra-ai) | same-day, flat-stars |
| 9 | **softube** (+softube-plugins, mkii, softube-bundle-install-setup-windows-2026, setup-softube-complete, softube-collection-2026, 21 more) | 30 | 30 | 14.9k | 2.1k/d | 2.0k/d | ▂▂▂▁▁▁▁▁▁▇█▄█▂ | 2026-12-14 | [shengbrooks/softube-vintage-amp-room](https://github.com/shengbrooks/softube-vintage-amp-room) | near-duplicate, same-day, flat-stars |
| 10 | **oscillators** (+beginners, dual, dsp56300, control-systems) | 29 | 29 | 14.0k | 2.1k/d | 1.9k/d | ▁▁▁▁▁▁▁▁▁▇█▄█▂ | 2026-12-14 | [StudioFast5/steinberg-retrologue-2](https://github.com/StudioFast5/steinberg-retrologue-2) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 27 repos, 67.5k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 46.1k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.8k★ Native Rust alternative to OpenAI Skydive (<= 25 MiB) for Linux, macOS & Window…
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.2k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.3k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>blood</b>: 52 repos, 15.8k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 5.5k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 4.0k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 487★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 481★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 435★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…

</details>

<details><summary><b>rattle</b>: 14 repos, 42.8k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.0k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.6k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 602★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 400★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>dchai</b>: 7 repos, 12.9k stars</summary>

- [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) 3.0k★ Uncensored AI image & video generator for adults (18+). Design a realistic or a…
- [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) 3.0k★ AI girlfriend photo & video generator: create your own AI girlfriend or boyfrie…
- [User-fpj/-NSFW-AI-Image-Video-Generator](https://github.com/User-fpj/-NSFW-AI-Image-Video-Generator) 2.6k★ 2026 reviews and comparisons of AI companions, NSFW chat, and AI image and AI v…
- [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) 1.9k★ Anime AI image & video generator: create anime characters, chat with them and g…
- [erlansandi76/AI-Futa-Manhwa-Generator](https://github.com/erlansandi76/AI-Futa-Manhwa-Generator) 950★ Uncensored AI futa & manhwa character generator: trans and futa-style adult cha…

</details>

<details><summary><b>lossless</b>: 14 repos, 3.3k stars</summary>

- [Lavenderbytreat/Lossless-Scaling-Desktop](https://github.com/Lavenderbytreat/Lossless-Scaling-Desktop) 699★ Lossless Scaling is a versatile application for resizing images and videos with…
- [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) 504★ WenFeng v1.20.0: Zero-dep Pure Rust + Blackwell sm_121a direct HF Safetensors e…
- [doristeam/lossless-scaling](https://github.com/doristeam/lossless-scaling) 458★ Upscales and frame-generates games and videos in real time on Windows with Loss…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 364★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [knapcio/ds41-fast](https://github.com/knapcio/ds41-fast) 342★ Lossless DeepSeek-V4.1-Flash inference engine for 1 to 4 NVIDIA DGX Sparks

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
