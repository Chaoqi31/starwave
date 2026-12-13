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
_recent 2,845 repos  2026-11-29..2026-12-13  stars>=40 · baseline 5,082 repos  2026-09-30..2026-11-28  stars>=150 · generated 2026-12-13 21:42 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **larp** (+vodka, mod-menu) | 15 | 14 | 19.5k | 2.5k/d | 984/d | ▁▁▁▁▁▁▇█▇▆▆▄▂▂ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 2 | **pure-rust** | 7 | 4 | 23.9k | 2.2k/d | 1.7k/d | ▁▁▁▅█▅▅▄▄▃▅▄▃▅ | 2026-12-02 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 3 | **nano-banana-3** | 5 | 4 | 4.6k | 1.3k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▅█▅▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 4 | **gpt-6.3** (+quant-trading) | 6 | 6 | 1.5k | 959/d | 389/d | ▁▁▁▁▁▁▁▁▁▁▁▁▅█ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 5 | **lean4** | 15 | 13 | 3.7k | 513/d | 338/d | ▁▁▁▁▂▂▆█▅▅▄▇▃▃ | 2026-11-29 | [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) |
| 6 | **blender-extension** (+game-ready) | 6 | 5 | 2.6k | 449/d | 7/d | ▁▁▁▁▁▁▁▁█▇▅▁▁▁ | 2026-12-07 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) |
| 7 | **specification** | 5 | 5 | 1.8k | 444/d | 481/d | ▁▁▁▁▁▁▁▁▂▁▁▇█▆ | 2026-11-30 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) |
| 8 | **rob** | 11 | 11 | 827 | 317/d | 81/d | ▁▂▆▃▁▄▁▁▁▃▄▁▁█ | 2026-12-01 | [monishkannan997-cloud/rob-run-enhancer](https://github.com/monishkannan997-cloud/rob-run-enhancer) |
| 9 | **changed** (+setting) | 8 | 7 | 1.2k | 294/d | 371/d | ▁▁▁▁▁▁▁▁▁▁▁▆█▇ | 2026-12-04 | [papapitufo/atlas](https://github.com/papapitufo/atlas) |
| 10 | **post-quantum** (+cryptography, pqc, post-quantum-cryptography, quantum) | 12 | 11 | 1.9k | 283/d | 165/d | ▁▁▁▁▂▃█▇▇█▆▇▂▆ | 2026-12-03 | [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **coregold** (+vcc, usdt, visa, ustd, applepay, 41 more) | 137 | 85 | 10.6k | 1.5k/d | 1.7k/d | ▁▂▃▃▄▂▁▂▃▃▅▆█▄ | 2026-11-30 | [proofofian/treasury-deposit-tokens](https://github.com/proofofian/treasury-deposit-tokens) | near-duplicate, flat-stars |
| 2 | **enhanced** | 14 | 14 | 4.9k | 1.5k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-11-30 | [ampdonortrolley/antimicrox-Enhanced](https://github.com/ampdonortrolley/antimicrox-Enhanced) | same-day |
| 3 | **software-engineering** (+windows-10, windows-app, utilities, windows-11, productivity, 3 more) | 132 | 128 | 15.1k | 1.4k/d | 80/d | ▁▁▁▁▁█▁▁▁▁▁▁▁▁ | 2026-11-30 | [Yottaflatrack/ExplorerPatcher](https://github.com/Yottaflatrack/ExplorerPatcher) | near-duplicate, same-day, flat-stars |
| 4 | **values** (+restore, save, profiles, quick, profile, 10 more) | 49 | 49 | 4.2k | 1.4k/d | 665/d | ▁▁▁▁▁▁▁▁▁▁█▁▁█ | 2026-12-08 | [jay1523joshi/microsoft-excel-raderen](https://github.com/jay1523joshi/microsoft-excel-raderen) | same-day, flat-stars |
| 5 | **gta6-download** (+gta6-pc-port, graphics-optimization, gta6-leonida, gta6-pc-version, gta6-project, 9 more) | 8 | 8 | 1.2k | 910/d | 288/d | ▁▁▁▁▁▁▁▁▁▂▂▁█▁ | 2026-12-04 | [UniteArrowChaos/GTA6-Vice-City-PC-Research](https://github.com/UniteArrowChaos/GTA6-Vice-City-PC-Research) | near-duplicate |
| 6 | **saved** (+presets, tweaker, tarkov, config-optimizer, calculator, 3 more) | 37 | 37 | 3.2k | 759/d | 376/d | ▁▁▁▁▁▁▁▁▁▃█▁▂▆ | 2026-12-02 | [Shinmaba/wave-velocity-executor-keyless-lite-loader-100-samar](https://github.com/Shinmaba/wave-velocity-executor-keyless-lite-loader-100-samar) | flat-stars |
| 7 | **game-tool** (+game-overlay, timers, overlay, game-companion, dota-2, 2 more) | 20 | 20 | 3.3k | 734/d | 53/d | ▁▁▁▁▁▁▁▁▁▆█▂▁▁ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 8 | **autofarm** (+scripthub, pastebin, script-gui, roblox, on-screen, 1 more) | 25 | 25 | 1.9k | 385/d | 4/d | ▁▁▁▁▁▁▁▁█▁▁▁▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day, flat-stars |
| 9 | **exports** | 11 | 5 | 1.5k | 297/d | 434/d | ▁▁▁▁▁▁▁▁▁▂▂█▆▁ | 2026-12-01 | [AssassinMedicStage/vanitygen-plusplus-Enhanced](https://github.com/AssassinMedicStage/vanitygen-plusplus-Enhanced) | same-day, few-owners |
| 10 | **comprehensive** (+dedicated) | 13 | 2 | 870 | 230/d | 156/d | ▁▁▁▁▁▁▁▁▂▄▃█▂▁ | 2026-12-07 | [PhoenixYin13/awesome-quant-econophysics](https://github.com/PhoenixYin13/awesome-quant-econophysics) | same-day, few-owners |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>larp</b>: 15 repos, 19.5k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 16.7k★ LarpCity main repository.
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 522★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 466★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 360★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs
- [VGLALALA/ReVictory-RDNA](https://github.com/VGLALALA/ReVictory-RDNA) 350★ Run the Xbox Series version of the game on Windows from your own copy, tuned fo…

</details>

<details><summary><b>pure-rust</b>: 7 repos, 23.9k stars</summary>

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 23.2k★ A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative…
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) 218★ Pure-Rust/WASM zero-dependency headless 3D renderer with opt-in Apple Metal 3 H…
- [sungkue/FormFrame](https://github.com/sungkue/FormFrame) 160★ Zero-dependency pure-Rust 37-op headless 3D CLI (CPU 0% GPU default + optional …
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) 107★ Pure-Rust (Native + WASM) headless rigging, kinematics & procedural animation e…
- [raspy135/Tsuki](https://github.com/raspy135/Tsuki) 104★ Pure-Rust O(1)-VRAM continual RL & self-distillation engine for SmallTide (Qwen…

</details>

<details><summary><b>nano-banana-3</b>: 5 repos, 4.6k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.1k★ Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3…
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) 1.1k★ Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native …
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 180★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 178★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [paolotosolini/nano-banana-3-layer-explode](https://github.com/paolotosolini/nano-banana-3-layer-explode) 54★ Split photos and 360° panoramas into layers with Nano Banana 3, then explore th…

</details>

<details><summary><b>gpt-6.3</b>: 6 repos, 1.5k stars</summary>

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) 983★ Two paths in one repo: learn quant trading from zero, or trade now with a team …
- [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) 206★ Turn GPT-6.3 Astra into a 24/7 autonomous quant trader — 44 strategies, 13 runn…
- [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) 146★ 2,908 things people made with GPT-6.3 Astra on X, with covers, MP4s and how the…
- [Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) 66★ The quant playbook your AI runs: a GPT-6.3 Astra agent that works the desk alon…
- [RitOnchain/awesome-gpt-6.3-astra-trading](https://github.com/RitOnchain/awesome-gpt-6.3-astra-trading) 49★ Curated AI list to trade smarter with GPT-6.3 Astra: 37 skills, 109 one-click p…

</details>

<details><summary><b>lean4</b>: 15 repos, 3.7k stars</summary>

- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) 1.6k★ Open collection of machine-checked mathematical and computer science formalizat…
- [stubbi/qed](https://github.com/stubbi/qed) 485★ The proof registry
- [lexifina/lean-us-law](https://github.com/lexifina/lean-us-law) 378★ US federal and state law in force, in Lean 4 · Part of global law
- [Kuberwastaken/leanvidhan](https://github.com/Kuberwastaken/leanvidhan) 229★ The Indian Constitution Lean Formalisation Project
- [lean-cn-law/lean-cn-law](https://github.com/lean-cn-law/lean-cn-law) 154★ China's first open-source Lean 4 formalization & machine-checked legislative ve…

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
