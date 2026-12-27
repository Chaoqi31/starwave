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
_recent 3,465 repos  2026-12-13..2026-12-27  stars>=40 · baseline 5,138 repos  2026-10-14..2026-12-12  stars>=150 · generated 2026-12-27 13:24 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, desktop-agent, freefall, 3 more) | 29 | 29 | 64.6k | 5.7k/d | 2.0k/d | ▁▁▇█▅▅▃▃▃▃▃▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang) | 26 | 26 | 9.9k | 4.5k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▂▅█ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 3 | **rattle** | 15 | 12 | 42.1k | 4.4k/d | 842/d | ▁▁▁▁▁█▇▅▃▂▂▂▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **designers** (+areia, audio-imperia, audio-imperia-areia-review, audio-imperia-decimator-tutorial, audio-imperia-jaeger-2026, 7 more) | 50 | 50 | 29.8k | 4.2k/d | 5.1k/d | ▁▂▂▂▂▂▁▁▂▄▇█▄█ | 2026-12-13 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 5 | **enemies** (+walls) | 18 | 18 | 3.7k | 972/d | 847/d | ▁▁▁▁▁▄▁▁▁▁▁▁▁█ | 2026-12-16 | [JunaidIqbal-collab/warframehelperaio](https://github.com/JunaidIqbal-collab/warframehelperaio) |
| 6 | **alternatives** | 13 | 13 | 7.1k | 645/d | 1.0k/d | ▁▃▄▃▃▂▃▂▂▂▇█▄█ | 2026-12-13 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| 7 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-console-emulator) | 8 | 8 | 1.7k | 569/d | 497/d | ▁▁▁▁▁▁▁▁▂▁▁▁▁█ | 2026-12-20 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |
| 8 | **scripting** | 10 | 10 | 3.3k | 530/d | 614/d | ▁▃▃▃▁▂▁▁▁▁▄▅▆█ | 2026-12-13 | [hillquery22/sweetscape-010-editor](https://github.com/hillquery22/sweetscape-010-editor) |
| 9 | **automates** | 9 | 9 | 1.5k | 506/d | 364/d | ▁▁▁▁▁▃▁▁▁▁▁▁▂█ | 2026-12-18 | [gerafdd632-prog/half-punch-script](https://github.com/gerafdd632-prog/half-punch-script) |
| 10 | **autofarm** | 5 | 5 | 1.4k | 469/d | 469/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-24 | [EmreK42/hypershot-script](https://github.com/EmreK42/hypershot-script) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, beginners, tips, pro-tools-audio, wuthering, 518 more) | 783 | 783 | 384.4k | 50.5k/d | 72.4k/d | ▁▂▃▃▂▁▁▁▁▁▇█▄█ | 2026-12-13 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, same-day, flat-stars |
| 2 | **aax** (+audio-plugin, vst, mastering, vst3, delay, 113 more) | 166 | 166 | 93.4k | 8.3k/d | 15.4k/d | ▁▄▄▄▂▁▁▁▁▁▆▇▄█ | 2026-12-13 | [fangt74/vmix](https://github.com/fangt74/vmix) | same-day, flat-stars |
| 3 | **premium** (+latest, comparison, complete, gpt-3, features, 4 more) | 69 | 69 | 33.2k | 4.8k/d | 6.8k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [Bulentchowdhury/netbox](https://github.com/Bulentchowdhury/netbox) | flat-stars |
| 4 | **fea** (+mesher, cfd, demo, portable, dassault, 51 more) | 101 | 101 | 58.8k | 4.6k/d | 9.6k/d | ▁▄▅▄▂▁▁▁▁▁▆▇▄█ | 2026-12-13 | [pandeyhamza07/posit-connect-2024](https://github.com/pandeyhamza07/posit-connect-2024) | flat-stars |
| 5 | **developers** (+neovim) | 57 | 57 | 27.5k | 3.9k/d | 5.6k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [byteplus231/coderunner](https://github.com/byteplus231/coderunner) | flat-stars |
| 6 | **audio-effects** (+audio-plugin, reverb, beginner-eventide-sp2016-reverb, eventide, eventide-h9-demo, 50 more) | 33 | 33 | 15.0k | 2.7k/d | 3.4k/d | ▁▁▁▁▁▁▁▁▁▁▇█▄▇ | 2026-12-13 | [Jians54/soundtoys-echoboy](https://github.com/Jians54/soundtoys-echoboy) | near-duplicate, same-day, flat-stars |
| 7 | **saturation** (+softube-tsar-1-reverb-sound-design, grit, windows-app, warmth) | 33 | 33 | 15.7k | 2.4k/d | 3.2k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [Rochapolina/cadence-virtuoso](https://github.com/Rochapolina/cadence-virtuoso) | same-day, flat-stars |
| 8 | **virtual-instrument** (+composers, orchestral, desktop-tools, percussion, music-production, 78 more) | 53 | 53 | 29.8k | 2.4k/d | 4.3k/d | ▁▄▄▄▃▂▂▁▁▁▆▇▄█ | 2026-12-14 | [Kowalczykgalih5307/audiobro-la-modern-strings](https://github.com/Kowalczykgalih5307/audiobro-la-modern-strings) | same-day, flat-stars |
| 9 | **arturia** (+dx7, pigments, arturia-keylab, keylab, setup-arturia-v-collection, 18 more) | 30 | 30 | 13.4k | 2.3k/d | 2.8k/d | ▁▁▁▂▂▂▁▁▁▁▇█▄█ | 2026-12-14 | [studioeastpatch/arturia-analog-lab-pro](https://github.com/studioeastpatch/arturia-analog-lab-pro) | same-day, flat-stars |
| 10 | **cheats** | 25 | 25 | 6.6k | 2.1k/d | 2.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-18 | [getawte/phantom-blade-zero-resp-enhancement](https://github.com/getawte/phantom-blade-zero-resp-enhancement) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 29 repos, 64.6k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 45.0k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.6k★ Native Rust alternative to OpenAI Skydive (<= 21 MiB) for Linux, macOS & Window…
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.1k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.3k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>blood</b>: 26 repos, 9.9k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 3.8k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 2.8k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 458★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 413★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 389★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…

</details>

<details><summary><b>rattle</b>: 15 repos, 42.1k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 33.7k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.3k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.7k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 603★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 395★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 50 repos, 29.8k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 5.2k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 688★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [pramodsystems255/autodesk-moldflow-insight-2026](https://github.com/pramodsystems255/autodesk-moldflow-insight-2026) 607★ For plastics engineers and mold designers, Autodesk Moldflow Insight 2026 is th…
- [ikennamitchell1709/lightwright](https://github.com/ikennamitchell1709/lightwright) 603★ Lightwright; entertainment lighting documentation for the Windows desktop; fixt…
- [taofedorov231/audio-imperia-decimator](https://github.com/taofedorov231/audio-imperia-decimator) 603★ Audio Imperia Decimator; bit-crushing distortion plugin for native Windows; sam…

</details>

<details><summary><b>enemies</b>: 18 repos, 3.7k stars</summary>

- [JunaidIqbal-collab/warframehelperaio](https://github.com/JunaidIqbal-collab/warframehelperaio) 284★ Track enemies and resources through walls, aim moving targets, automate farming…
- [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) 284★ Mark enemies through walls and filter valuable loot with PUBG PC Hack's overlay…
- [ARITRA77/world-war-3-smg-menu](https://github.com/ARITRA77/world-war-3-smg-menu) 283★ World War 3 Menu reveals enemies through walls - bone-selected aim keeps fire s…
- [Pabbar03/apex-respocket-helper-tool-github](https://github.com/Pabbar03/apex-respocket-helper-tool-github) 283★ Apex Helper Tool marks enemies and highlights armor and healing loot.
- [UNKNOWNkile/hunt-showdown-menu](https://github.com/UNKNOWNkile/hunt-showdown-menu) 282★ Mark enemies, monsters, loot, and extracts through walls—tune aim assist and Ra…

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
