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
_recent 4,083 repos  2026-12-06..2026-12-20  stars>=40 · baseline 5,114 repos  2026-10-07..2026-12-05  stars>=150 · generated 2026-12-20 12:23 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, desktop-agent, openai-skydive, computer-use-agent) | 12 | 12 | 42.9k | 8.8k/d | 6.0k/d | ▁▁▁▁▁▁▁▁▁▇█▅▄▃ | 2026-12-06 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **engineers** (+scientists, siemens-nx) | 47 | 46 | 10.8k | 1.9k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▇█▇▄▄▃ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 3 | **sample** (+identity-verification, faceonlive, sample-code, liveness, biometrics, 6 more) | 34 | 29 | 4.7k | 928/d | 788/d | ▁▂▁▄▂▂▁▁▂▄▄▄█▄ | 2026-12-06 | [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) |
| 4 | **nano-banana-3** | 6 | 4 | 5.7k | 682/d | 276/d | ▁▁▁▆█▅▃▄▄▃▂▃▃▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 5 | **ensemble** (+symphonic-library, vienna-symphonic-library-vienna-imperial-2026) | 8 | 8 | 2.9k | 582/d | 842/d | ▁▁▁▁▁▁▁▁▁▁▃██▅ | 2026-12-14 | [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) |
| 6 | **gpt-6.3** | 7 | 7 | 3.1k | 526/d | 228/d | ▁▁▁▁▁▆█▆▄▃▅▃▃▄ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 7 | **enemies** (+distance, vehicles) | 9 | 9 | 1.1k | 485/d | 310/d | ▁▁▁▂▁▁▁▂▁▁▁▁█▁ | 2026-12-09 | [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) |
| 8 | **larp** (+vodka) | 18 | 18 | 3.5k | 333/d | 366/d | ▁▂▂▃▄▃▄▄▆▅▇█▆▄ | 2026-12-06 | [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) |
| 9 | **simulates** | 8 | 8 | 1.6k | 277/d | 164/d | ▁▁▁▁▁▁▁▁▇██▅▄▃ | 2026-12-13 | [Priyakowalczyk/marvelous-designer-14-enterprise](https://github.com/Priyakowalczyk/marvelous-designer-14-enterprise) |
| 10 | **rob** | 8 | 8 | 957 | 255/d | 223/d | ▁▁▂▁▁▁▁▁▁▁▅█▅▂ | 2026-12-07 | [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 158 more) | 434 | 434 | 106.8k | 18.5k/d | 15.8k/d | ▁▁▁▁▁▁▁▁▇███▇▄ | 2026-12-13 | [Laur403/ujam-virtual-bassist-rowdy-2](https://github.com/Laur403/ujam-virtual-bassist-rowdy-2) | flat-stars |
| 2 | **software-engineering** (+wondershare, apply, adjust, windows-app, setup, 54 more) | 347 | 342 | 78.4k | 8.3k/d | 1.2k/d | ▁▁▁▁▁▁▁▁█▅▁▁▁▁ | 2026-12-06 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 3 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 121 more) | 370 | 305 | 25.4k | 6.8k/d | 4.8k/d | ▁▁▁▁▁▁▁▁▁▅▄▁█▄ | 2026-12-15 | [AndyDufresne422/rut-validator-chile-js](https://github.com/AndyDufresne422/rut-validator-chile-js) | near-duplicate, same-day, flat-stars |
| 4 | **aax** (+audio-plugin, vst, distortion, saturation, mixing, 132 more) | 171 | 171 | 35.0k | 5.8k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▇█▇▄▂▂ | 2026-12-08 | [Leafbranchcore1991/native-instruments-supercharger-gt](https://github.com/Leafbranchcore1991/native-instruments-supercharger-gt) | same-day, flat-stars |
| 5 | **virtual-instrument** (+composers, strings, desktop-tools, orchestral, percussion, 145 more) | 93 | 93 | 26.0k | 4.9k/d | 5.2k/d | ▁▁▁▁▁▁▁▁▄▅▆█▇▅ | 2026-12-14 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 6 | **beginners** (+tips, initial, tricks, ehancements, unity-3d, 25 more) | 85 | 85 | 25.1k | 4.7k/d | 5.6k/d | ▁▁▁▁▁▁▁▁▃▄▅██▅ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | flat-stars |
| 7 | **rule34xxx** (+toggle, npcs, nsfw, adult, nudity, 11 more) | 61 | 61 | 10.1k | 4.5k/d | 3.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▂█▁ | 2026-12-08 | [aisite209-dev/ai-model](https://github.com/aisite209-dev/ai-model) | near-duplicate, same-day, flat-stars |
| 8 | **producers** (+beginner-biotek-2, tracktion-biotek-2-tutorial, native-instruments-komplete, dawesome, tracktion-music-production-pc-install, 1 more) | 34 | 34 | 10.1k | 1.9k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▃▄▅██▅ | 2026-12-13 | [Limaramon/reason-studios-reason](https://github.com/Limaramon/reason-studios-reason) | flat-stars |
| 9 | **artists** (+keyer, pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, supercomp, redgiant-knoll-light-factory-demo, 10 more) | 35 | 35 | 9.1k | 1.6k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▆▆▇█▇▅ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 27 | 27 | 7.9k | 1.5k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▄▄▅██▅ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 12 repos, 42.9k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 35.1k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 4.3k★ Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & m…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.1k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) 568★ Open-source alternative to OpenAI Skydive: voice-first, local-first computer-us…
- [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) 518★ The #1 fully local, free and open source alternative to OpenAI Skydive. Talk to…

</details>

<details><summary><b>engineers</b>: 47 repos, 10.8k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.4k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d](https://github.com/victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d) 395★ Vienna Mir Pro 3D; 3D room simulation and spatialization engine for Windows; mu…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 389★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 369★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …

</details>

<details><summary><b>sample</b>: 34 repos, 4.7k stars</summary>

- [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) 762★ Reduce background noise, separate vocals from music, and use a voice sample to …
- [tc3lik/tracktion-biotek-3](https://github.com/tc3lik/tracktion-biotek-3) 399★ Tracktion Biotek 3 is a software synthesizer that combines sample playback with…
- [WindLabs66/vienna-symphonic-library-vienna-instruments-pro](https://github.com/WindLabs66/vienna-symphonic-library-vienna-instruments-pro) 397★ Vienna Instruments Pro is a sample player and virtual instrument engine for Win…
- [shan-sanchez/eastwest-voices-of-soul](https://github.com/shan-sanchez/eastwest-voices-of-soul) 396★ Eastwest Voices Of Soul is a soul and gospel vocal sample library for music pro…
- [QazSmartVision-AI/FaceSDK-Windows-Linux](https://github.com/QazSmartVision-AI/FaceSDK-Windows-Linux) 271★ Face recognition SDK(CPU/GPU) for Windows and Linux with sample applications in…

</details>

<details><summary><b>nano-banana-3</b>: 6 repos, 5.7k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.7k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 1.3k★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 219★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 214★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…
- [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) 169★ ☕ Pixel Barista — Curated compilation of independent studio-grade pixel-art gam…

</details>

<details><summary><b>ensemble</b>: 8 repos, 2.9k stars</summary>

- [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) 397★ Loads syllable-based choir phrases with legato, poly-syllabic and ostinato arti…
- [qford1991/reason-studios-friktion](https://github.com/qford1991/reason-studios-friktion) 397★ Reason Studios Friktion models bowed string physical behavior for Windows compo…
- [prpetrov5435/vienna-symphonic-library-vienna-ensemble-pro-7](https://github.com/prpetrov5435/vienna-symphonic-library-vienna-ensemble-pro-7) 396★ Hosts and routes multi-instrument sample libraries over a network for orchestra…
- [johnsonandres/ujam-symphonic-elements-striiiings](https://github.com/johnsonandres/ujam-symphonic-elements-striiiings) 393★ Ujam Symphonic Elements Striiiings; orchestral string ensemble plugin for Windo…
- [slow-app07/presonus-notion-7](https://github.com/slow-app07/presonus-notion-7) 393★ PreSonus Notion 7; music notation and scoring software for Windows desktop; sco…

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
