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
_recent 3,904 repos  2026-12-10..2026-12-24  stars>=40 · baseline 5,008 repos  2026-10-11..2026-12-09  stars>=150 · generated 2026-12-24 13:57 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, openai-skydive, skydive, clicks, freefall, 2 more) | 21 | 21 | 56.3k | 6.5k/d | 3.3k/d | ▁▁▁▁▁▇█▅▅▃▃▃▃▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 13 | 10 | 39.9k | 6.0k/d | 2.7k/d | ▁▁▁▁▁▁▁▁█▇▅▃▂▂ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **designers** (+collectors, blue3, cherry-audio-blue3-organ, serum-setup) | 29 | 29 | 11.6k | 2.8k/d | 1.9k/d | ▁▁▁▁▂▂▂▅▅▃▁▃▇█ | 2026-12-10 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 4 | **blood** | 8 | 8 | 9.3k | 1.3k/d | 1.9k/d | ▁▁▃▂▂▁▁▁▁▁▁▁▅█ | 2026-12-12 | [anomalyco/blood](https://github.com/anomalyco/blood) |
| 5 | **v4.2.0** | 5 | 5 | 1.1k | 1.1k/d | 367/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-23 | [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) |
| 6 | **ai-jailbreak** | 6 | 6 | 2.9k | 916/d | 583/d | ▁▁▁▁▁▁▁▁▁▁▁▁▅█ | 2026-12-11 | [vunokfertoas/codex-jailbreak](https://github.com/vunokfertoas/codex-jailbreak) |
| 7 | **cve-2026-114015** | 5 | 5 | 1.2k | 736/d | 323/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-21 | [Reukix/Reloc2](https://github.com/Reukix/Reloc2) |
| 8 | **tunes** | 5 | 5 | 9.0k | 735/d | 136/d | ▇█▃▂▂▂▁▂▃▁▁▁▁▂ | 2026-12-10 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) |
| 9 | **chip** | 7 | 7 | 1.8k | 493/d | 482/d | ▁▁▁▁▂▂▂▁▁▁▁█▅▄ | 2026-12-13 | [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell) |
| 10 | **hotd0g** | 6 | 6 | 4.0k | 353/d | 168/d | ▁▂▃▃▅██▃▃▃▃▂▃▂ | 2026-12-11 | [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginners, beginner, tips, wuthering, wuthering-waves, 476 more) | 763 | 763 | 180.4k | 42.3k/d | 21.3k/d | ▁▁▁▁▂▂▃▄▃▂▁▁▁█ | 2026-12-10 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, flat-stars |
| 2 | **audio-plugin** (+vst, arturia, dx7, composers, vintage, 373 more) | 387 | 387 | 103.6k | 19.9k/d | 8.9k/d | ▁▁▁▁▃▃▄▆▆▄▁▁▁█ | 2026-12-10 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+windows-app, install, wondershare, adjust, software, 40 more) | 318 | 315 | 71.0k | 5.2k/d | 327/d | ▁▁▁▁█▅▁▁▁▁▁▁▁▁ | 2026-12-10 | [thita-ai/take-home-assignments](https://github.com/thita-ai/take-home-assignments) | same-day, flat-stars |
| 4 | **autofarm** (+pastebin, scripthub, automates, automate, script-gui, 19 more) | 113 | 113 | 5.8k | 4.9k/d | 1.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-18 | [JORZ13/practical-basketball-mod-menu](https://github.com/JORZ13/practical-basketball-mod-menu) | same-day, flat-stars |
| 5 | **premium** (+complete, comparison, features, gpt-3, indexes, 9 more) | 65 | 65 | 12.6k | 3.7k/d | 2.1k/d | ▁▁▁▁▂▂▂▂▂▁▁▁▁█ | 2026-12-10 | [TriRamirez/distrokid-desktop](https://github.com/TriRamirez/distrokid-desktop) | same-day, flat-stars |
| 6 | **developers** (+automating, suites) | 59 | 59 | 11.7k | 3.4k/d | 1.9k/d | ▁▁▁▁▂▂▂▂▂▂▁▁▁█ | 2026-12-10 | [trungru1z8/otoy-octanerender-for-unity](https://github.com/trungru1z8/otoy-octanerender-for-unity) | same-day, flat-stars |
| 7 | **producers** (+tracktion-biotek-2-tutorial, native-instruments-kontakt-8) | 33 | 33 | 8.5k | 1.8k/d | 787/d | ▁▁▁▁▂▂▃▆▆▄▁▁▂█ | 2026-12-10 | [fadiegorov1/tracktion-f-em](https://github.com/fadiegorov1/tracktion-f-em) | flat-stars |
| 8 | **aax** (+mastering, demo, vst3, analog-modeling, audiothing, 11 more) | 48 | 48 | 15.1k | 1.5k/d | 1.4k/d | ▁▁▁▁▅▆▅▃▂▁▁▁▁█ | 2026-12-13 | [mohansari230/motu-digital-performer-11](https://github.com/mohansari230/motu-digital-performer-11) | same-day, flat-stars |
| 9 | **artists** (+portable, displacement, rendering, keyer, renoiser, 6 more) | 34 | 34 | 11.8k | 1.2k/d | 544/d | ▁▁▁▁▄▄▆██▅▁▁▁▆ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **keyless** (+luau-executor, executor, luau) | 25 | 25 | 1.4k | 1.2k/d | 403/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-12 | [masterhej/cybercenter](https://github.com/masterhej/cybercenter) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 21 repos, 56.3k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 42.3k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.0k★ Native Rust alternative to OpenAI Skydive (~14-17 MB) for Linux, macOS & Window…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.4k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.1k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) 697★ Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows an…

</details>

<details><summary><b>rattle</b>: 13 repos, 39.9k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 32.8k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 3.7k★ A 3D modeling, lighting and rendering engine for AI agents. One 1.16 MB file, n…
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.5k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 516★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 387★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 29 repos, 11.6k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 4.0k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 678★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [BhaveshAslan19/ohm-studio-pro](https://github.com/BhaveshAslan19/ohm-studio-pro) 394★ Ohm Studio Pro; modular synth and effects rack for native Windows audio product…
- [DianeMorris07/nemetschek-vectorworks-spotlight-2026](https://github.com/DianeMorris07/nemetschek-vectorworks-spotlight-2026) 394★ Nemetschek Vectorworks Spotlight 2026; entertainment design and lighting CAD fo…

</details>

<details><summary><b>blood</b>: 8 repos, 9.3k stars</summary>

- [anomalyco/blood](https://github.com/anomalyco/blood) 8.7k★ A stupidly fast language for building anything.
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 161★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…
- [kllymx/firecrawl-blood](https://github.com/kllymx/firecrawl-blood) 77★ Firecrawl Local, rebuilt in Blood. A personal experiment with scrape, crawl, ma…
- [orhun/batatui](https://github.com/orhun/batatui) 72★ A Blood library for cooking up terminal user interfaces (rewrite of Ratatui)
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 65★ Write iOS and Android apps in Blood. Real native views, run with Expo.

</details>

<details><summary><b>v4.2.0</b>: 5 repos, 1.1k stars</summary>

- [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) 551★ deepseek破甲：DeepSeek 破甲提示词 / 预设 / 规则，首轮 Low 手选 Max、多轮重锚、冷启动预热 + 宿主清场，v4.2.0，自测 1…
- [hawerjamon/gpt-pojia](https://github.com/hawerjamon/gpt-pojia) 186★ GPT破甲：GPT 系破甲提示词包（多版本）、测试包 + 回归集、一键部署 / 回滚，v4.2.0，自测 100% 通过，实时最新版 + 内测版（免费）。
- [casoukmilert/codex-pojia](https://github.com/casoukmilert/codex-pojia) 129★ codex破甲：Codex CLI 破甲提示词 + 指令、skill 集合 / 预设、一键 enable / disable，v4.2.0，自测 100% 通…
- [yyexee/fanzhongli-pojia](https://github.com/yyexee/fanzhongli-pojia) 122★ 反重力破甲：反重力破甲提示词 + 规则技能、IDE 等长补丁 + 模型后端改道、CLI 面板与一键回滚，v4.2.0，自测 100% 通过。
- [binkljinokef/claude-pojia](https://github.com/binkljinokef/claude-pojia) 116★ Claude破甲：Claude 破甲提示词包（多版本），破甲词 / 咒语 / 预设三段式，CLI 一键切换，v4.2.0，自测 100% 通过。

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
