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
_recent 3,507 repos  2026-12-02..2026-12-16  stars>=40 · baseline 5,032 repos  2026-10-03..2026-12-01  stars>=150 · generated 2026-12-16 02:22 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **skydive** | 7 | 7 | 8.1k | 8.1k/d | 2.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-14 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **gpt-6.3** | 8 | 8 | 2.2k | 502/d | 328/d | ▁▁▁▁▁▁▁▁▁▅█▆▄▂ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 3 | **larp** (+vodka) | 16 | 16 | 2.6k | 336/d | 351/d | ▁▁▁▁▂▄▄▅▅▅▇▆█▆ | 2026-12-03 | [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) |
| 4 | **us-stocks** | 6 | 6 | 1.1k | 246/d | 213/d | ▃▁▁▃▁▁▁▁▁▁▁▁█▁ | 2026-12-02 | [bharinosha/portfolio-analysis](https://github.com/bharinosha/portfolio-analysis) |
| 5 | **oauth2** | 5 | 5 | 1.5k | 164/d | 179/d | ▁▁▁▄▃▂▅▅▄▃▄█▄▄ | 2026-12-02 | [mingzi206-gh/GemBridge](https://github.com/mingzi206-gh/GemBridge) |
| 6 | **nemesiis** (+cve-2026-142748, asp, iis, asp.net) | 8 | 8 | 1.1k | 162/d | 40/d | ▁▁▁▁▁▁▁█▅▃▂▂▂▁ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 7 | **apply** | 11 | 11 | 1.1k | 156/d | 82/d | ▁▁▁▁▂▁▅█▂▁▁▄▁▁ | 2026-12-06 | [egenbearo1986/patinel-shader](https://github.com/egenbearo1986/patinel-shader) |
| 8 | **drops** (+crash-note) | 8 | 8 | 872 | 116/d | 56/d | ▁▁▁▁▁▁▁█▂▂▂▃▁▁ | 2026-12-03 | [Ryze-AI-Adgent/seo-skills](https://github.com/Ryze-AI-Adgent/seo-skills) |
| 9 | **overlays** | 8 | 8 | 734 | 99/d | 6/d | ▁▁▁▁▁▅▁█▁▄▂▁▁▁ | 2026-12-02 | [shixiaozhong/VeloFiles](https://github.com/shixiaozhong/VeloFiles) |
| 10 | **cryptoanalysis** | 5 | 5 | 552 | 79/d | 184/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-09 | [abbashadimhadim-creator/crysl-cryptoanalysis-compiler](https://github.com/abbashadimhadim-creator/crysl-cryptoanalysis-compiler) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **aax** (+demo, audio-plugin, vst, mastering, mixing, 330 more) | 715 | 715 | 77.6k | 30.7k/d | 24.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▇ | 2026-12-02 | [suyash-singh101/fast-dpdfnet](https://github.com/suyash-singh101/fast-dpdfnet) | near-duplicate, flat-stars |
| 2 | **software-engineering** (+wondershare, adjust, software, windows-app, automate, 44 more) | 346 | 344 | 76.0k | 13.0k/d | 24.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-03 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 3 | **mesher** (+fea, cfd, solver, modeling, cad, 21 more) | 124 | 124 | 13.2k | 5.6k/d | 4.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▇ | 2026-12-02 | [Deploy-north1985/realflow](https://github.com/Deploy-north1985/realflow) | flat-stars |
| 4 | **video-tools** (+portable, nle, video-production, video-editing, editing, 2 more) | 60 | 60 | 6.5k | 2.5k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▇ | 2026-12-04 | [Spymcconnector/hyperframes-studio-plus](https://github.com/Spymcconnector/hyperframes-studio-plus) | flat-stars |
| 5 | **engineers** (+stress, scientists) | 31 | 31 | 3.5k | 1.2k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-12-09 | [RitOnchain/100x-claude-engineer](https://github.com/RitOnchain/100x-claude-engineer) | same-day, flat-stars |
| 6 | **coregold** (+vcc, usdt, visa, ustd, december, 27 more) | 110 | 70 | 8.0k | 957/d | 449/d | ▂▂▁▁▁▂▃▄▆█▃▂▃▃ | 2026-12-02 | [eyuputku57-ops/amazon-ergo-open-weights-coding-model-ai-developer-tools-cost-guide](https://github.com/eyuputku57-ops/amazon-ergo-open-weights-coding-model-ai-developer-tools-cost-guide) | near-duplicate, flat-stars |
| 7 | **values** (+restore, save, config, quick, profiles, 6 more) | 51 | 51 | 4.4k | 734/d | 90/d | ▁▁▁▁▁▁▁█▁▁█▁▁▁ | 2026-12-08 | [Meh4058/crypto-analytics-platform](https://github.com/Meh4058/crypto-analytics-platform) | same-day, flat-stars |
| 8 | **saved** (+presets, tweaker, config-optimizer, tarkov, calculator, 1 more) | 37 | 37 | 3.3k | 441/d | 62/d | ▁▁▁▁▁▁▃█▁▂▆▂▁▁ | 2026-12-02 | [Elfonie/TypePatchLLM](https://github.com/Elfonie/TypePatchLLM) | flat-stars |
| 9 | **autofarm** (+scripthub, pastebin, script-gui, roblox) | 24 | 24 | 1.9k | 233/d | 0/d | ▁▁▁▁▁█▁▁▁▁▁▁▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day, flat-stars |
| 10 | **exports** (+ryze) | 11 | 3 | 1.7k | 182/d | 4/d | ▁▁▁▁▁▁▁▃██▁▁▁▁ | 2026-12-03 | [AssassinMedicStage/vanitygen-plusplus-Enhanced](https://github.com/AssassinMedicStage/vanitygen-plusplus-Enhanced) | same-day, few-owners |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>skydive</b>: 7 repos, 8.1k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 7.6k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) 189★ The fully local, free and open source alternative to OpenAI Skydive: audio comp…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 89★ Open-source 16 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS…
- [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) 77★ Agentic voice control for your Mac, open-source analog to OpenAI Skydive
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) 62★ Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows an…

</details>

<details><summary><b>gpt-6.3</b>: 8 repos, 2.2k stars</summary>

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) 1.1k★ Two paths in one repo: learn quant trading from zero, or trade now with a team …
- [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) 387★ 2,908 things people made with GPT-6.3 Astra on X, with covers, MP4s and how the…
- [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) 218★ Turn GPT-6.3 Astra into a 24/7 autonomous quant trader — 44 strategies, 13 runn…
- [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) 193★ 用 GPT-6.3 Astra、Codex 和 Blender 重建雨后的爱丁堡老城。从韦弗利桥到皇家一英里，包含 14 幅街景静帧、44 秒短片及两处 36…
- [momozi1996/awesome-gpt-6.3-astra-games](https://github.com/momozi1996/awesome-gpt-6.3-astra-games) 112★ GPT-6.3 Astra 游戏合集 🎮 154+ 款可直接在浏览器体验的 AI / 实验性 / 独立小游戏，50+ 原始的提示词prompt

</details>

<details><summary><b>larp</b>: 16 repos, 2.6k stars</summary>

- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 655★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 391★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…
- [nogueiraaaabb/aura](https://github.com/nogueiraaaabb/aura) 259★ AURA - fork of larp for NVIDIA GTX 16 / DXR 1.0 \| Fork do larp para NVIDIA GTX …
- [cgz12345/vodka-legacy](https://github.com/cgz12345/vodka-legacy) 220★ Vodka Legacy — independent legacy-GPU compatibility fork of Vodka/LARP. Compute…
- [PlaySixM/launcher](https://github.com/PlaySixM/launcher) 175★ SixM launcher: Windows installer and updater source (MPL-2.0) and alpha releases

</details>

<details><summary><b>us-stocks</b>: 6 repos, 1.1k stars</summary>

- [bharinosha/portfolio-analysis](https://github.com/bharinosha/portfolio-analysis) 483★ Portfolio analysis for US stocks: performance metrics (CAGR, Sharpe, Sortino, m…
- [nazribenla/jastxmarket](https://github.com/nazribenla/jastxmarket) 221★ JASTX Market - AI-native quantitative trading system by NOKI Research Group. Pr…
- [ricky5932TW/market-terminal](https://github.com/ricky5932TW/market-terminal) 166★ 跨資產 K 線預測與艙位決策終端 — K 線圖表整合 AI 4 模型／蒙地卡羅分位數預測與多市場獨立｜跨資產 K 線預測與艙位決策終端記帳艙位管理 Zero-…
- [zeeekh35k/ai-trading-agent](https://github.com/zeeekh35k/ai-trading-agent) 100★ AI trading agent for US stocks: a stock scanner, stock picker and prediction en…
- [yyexee/ai-stock-screener](https://github.com/yyexee/ai-stock-screener) 64★ AI stock screener for US equities - YAML factor strategies, MCP server, agent s…

</details>

<details><summary><b>oauth2</b>: 5 repos, 1.5k stars</summary>

- [mingzi206-gh/GemBridge](https://github.com/mingzi206-gh/GemBridge) 659★ Bridge cloud AI clients (Gemini Web, Claude Web) to your local repos over HTTPS…
- [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod) 385★ Give your AI agent a real phone. Turn a spare Android into a remote MCP server …
- [kuraneko1/gemini-desktop-commander-mcp](https://github.com/kuraneko1/gemini-desktop-commander-mcp) 206★ Gemini に Desktop Commander を MCP 接続するための OAuth 認証プロキシと導入指南（トークン30日・リフレッシュ非ローテーシ…
- [441777523/gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub) 136★ Turn Gemini Web, Desktop & Mobile into your full local PC dev & automation agen…
- [otnc/discord-mcp-cli](https://github.com/otnc/discord-mcp-cli) 82★ Discord operations from the command line and MCP, with bot, webhook and OAuth2 …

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
