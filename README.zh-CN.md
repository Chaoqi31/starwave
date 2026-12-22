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
_recent 3,726 repos  2026-12-08..2026-12-22  stars>=40 · baseline 5,112 repos  2026-10-09..2026-12-07  stars>=150 · generated 2026-12-22 14:07 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, openai-skydive, skydive, desktop-agent, clicks, 1 more) | 17 | 17 | 57.9k | 8.5k/d | 4.1k/d | ▁▁▁▁▁▁▁▇█▅▄▃▃▃ | 2026-12-14 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 8 | 6 | 36.0k | 7.7k/d | 7.5k/d | ▁▁▁▁▁▁▁▁▁▁█▇▅▃ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **engineers** (+nastran, siemens-nx) | 44 | 43 | 10.6k | 1.4k/d | 427/d | ▁▁▁▁▁▁▇█▇▄▄▃▂▂ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 4 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 22 | 22 | 5.9k | 850/d | 275/d | ▁▁▁▁▁▁▄▄▅██▄▁▁ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 5 | **nano-banana-3** | 6 | 3 | 7.4k | 679/d | 188/d | ▁▅█▅▂▄▄▂▂▂▂▂▂▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 6 | **tips** (+vmix-pro-broadcasting-workflow) | 12 | 12 | 3.3k | 432/d | 144/d | ▁▁▁▁▁▁▅▅▆█▇▅▁▁ | 2026-12-13 | [ForgeSkyRiver9440/vmix-pro](https://github.com/ForgeSkyRiver9440/vmix-pro) |
| 7 | **nemesiis** (+cve-2026-142748, asp, iis, asp.net) | 9 | 9 | 1.7k | 329/d | 152/d | ▁█▅▄▂▂▂▂▁▁▁▁▄▅ | 2026-12-08 | [cicinauramaya/NemesIIS-Mitigation](https://github.com/cicinauramaya/NemesIIS-Mitigation) |
| 8 | **saved** (+presets, tarkov, config-optimizer, tweaker, compared) | 29 | 29 | 2.8k | 277/d | 59/d | ▃█▁▁▆▂▁▁▂▂▃▂▁▂ | 2026-12-08 | [Rubydemir33/tidal-desktop](https://github.com/Rubydemir33/tidal-desktop) |
| 9 | **enemies** (+distance, vehicles) | 9 | 9 | 1.1k | 250/d | 0/d | ▁▂▁▁▁▂▁▁▁▁█▁▁▁ | 2026-12-09 | [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) |
| 10 | **maschine** (+native-instruments-maschine-tutorial, native-instruments, native-instruments-polyplex-tutorial, native-instruments-supercharger-tutorial) | 6 | 6 | 1.5k | 205/d | 54/d | ▁▁▁▁▁▁▆▇▇█▇▄▁▁ | 2026-12-14 | [OwlDevSnow2008/native-instruments-maschine-standalone](https://github.com/OwlDevSnow2008/native-instruments-maschine-standalone) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 140 more) | 416 | 416 | 102.6k | 13.1k/d | 3.3k/d | ▁▁▁▁▁▁▇███▇▄▁▁ | 2026-12-13 | [mergesun2005/arturia-efx-fragments](https://github.com/mergesun2005/arturia-efx-fragments) | flat-stars |
| 2 | **audio-plugin** (+virtual-instrument, vst, composers, strings, desktop-tools, 353 more) | 275 | 275 | 72.5k | 9.7k/d | 3.0k/d | ▁▁▁▁▁▁▅▆▇█▇▅▁▁ | 2026-12-09 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+wondershare, windows-app, setup, install, apply, 52 more) | 332 | 330 | 74.0k | 6.5k/d | 458/d | ▁▁▁▁▁▁█▅▁▁▁▁▁▁ | 2026-12-09 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **beginners** (+initial, tricks, ehancements, unity-3d, ansys-fluent, 17 more) | 72 | 72 | 20.4k | 2.8k/d | 1.0k/d | ▁▁▁▁▁▁▄▄▅██▅▁▁ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | flat-stars |
| 5 | **rule34xxx** (+toggle, npcs, nsfw, adult, nudity, 14 more) | 57 | 57 | 12.0k | 2.5k/d | 1.0k/d | ▁▁▁▁▁▁▁▁▁▂█▁▁▃ | 2026-12-08 | [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) | same-day |
| 6 | **aax** (+vst3, saturation, mixing, mastering, au-plugin, 29 more) | 71 | 71 | 13.8k | 1.7k/d | 58/d | ▁▁▁▁▁▁▇█▇▃▁▁▁▁ | 2026-12-13 | [NileshNavarro7528/maxon-red-giant-complete-2026](https://github.com/NileshNavarro7528/maxon-red-giant-complete-2026) | same-day, flat-stars |
| 7 | **mesher** (+fea, cfd, portable, dassault, catia, 31 more) | 63 | 63 | 12.1k | 1.5k/d | 28/d | ▁▁▁▁▁▁▇█▇▂▁▁▁▁ | 2026-12-13 | [Zeynepm696/terragen-4-creative](https://github.com/Zeynepm696/terragen-4-creative) | flat-stars |
| 8 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 19 more) | 83 | 45 | 5.6k | 1.4k/d | 360/d | ▁▁▁▁▁▁▁▁▁▁█▂▁▁ | 2026-12-18 | [AndyDufresne422/rut-validator-chile-js](https://github.com/AndyDufresne422/rut-validator-chile-js) | near-duplicate, same-day, flat-stars |
| 9 | **artists** (+keyer, pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, supercomp, redgiant-knoll-light-factory-demo, 8 more) | 33 | 33 | 8.7k | 1.1k/d | 334/d | ▁▁▁▁▁▁▆▆▇█▇▅▁▁ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **audio-extraction** (+audio-extractor, extract-audio-from-video, video-audio-extractor, local-processing, offline-converter, 27 more) | 21 | 2 | 1.1k | 997/d | 330/d | ▁▂▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-09 | [Shams519/losslesscut-lenoron-video-trim](https://github.com/Shams519/losslesscut-lenoron-video-trim) | same-day, few-owners, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 17 repos, 57.9k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 39.6k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [saadkamal/opensky](https://github.com/saadkamal/opensky) 7.3k★ The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 5.2k★ Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & m…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.3k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 703★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>rattle</b>: 8 repos, 36.0k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 31.0k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 3.0k★ 3D modeling, animation and photoreal rendering for AI agents. 189x faster than …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.3k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 350★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [Bndrwe/andrewframes](https://github.com/Bndrwe/andrewframes) 209★ HyperFrames rewritten in 100% Rattle. Motion graphics from a text file, rendere…

</details>

<details><summary><b>engineers</b>: 44 repos, 10.6k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.5k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) 780★ PDD Kit makes formal verification practical for software engineers by giving co…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 389★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 389★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …

</details>

<details><summary><b>designers</b>: 22 repos, 5.9k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 662★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [richardyildirim/rpg-maker-unite](https://github.com/richardyildirim/rpg-maker-unite) 393★ For RPG designers building tile-based games, Rpg Maker Unite is the Windows edi…
- [crawal01/adobe-substance-3d-sampler-2026](https://github.com/crawal01/adobe-substance-3d-sampler-2026) 392★ For 3D artists and material designers, Adobe Substance 3D Sampler 2026 is the W…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 392★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …

</details>

<details><summary><b>nano-banana-3</b>: 6 repos, 7.4k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.9k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 1.4k★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) 1.4k★ Turn ONE flat image into a 60fps 2.5D parallax reel with Nano Banana 3 native R…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 271★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 221★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…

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
