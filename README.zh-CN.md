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
_recent 3,481 repos  2026-12-04..2026-12-18  stars>=40 · baseline 5,079 repos  2026-10-05..2026-12-03  stars>=150 · generated 2026-12-18 12:51 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **engineers** (+software-rendering, scientists) | 29 | 29 | 5.9k | 1.8k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▆█▇▅ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 2 | **desktop-connector** (+autodesk-revit, autodesk-data-management, autodesk, autodesk-fabrication-cadmep-2026-tutorial, cadmep, 8 more) | 18 | 18 | 3.4k | 982/d | 849/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-10 | [emekanikitin/autodesk-vault-professional-2026](https://github.com/emekanikitin/autodesk-vault-professional-2026) |
| 3 | **designers** | 14 | 14 | 2.7k | 844/d | 691/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 4 | **rob** (+rob-run-cheat-2026, robrun) | 13 | 13 | 1.3k | 631/d | 219/d | ▁▁▁▁▂▃▁▁▅▁▁▁▄█ | 2026-12-07 | [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) |
| 5 | **gpt-6.3** (+quant-trading) | 9 | 9 | 3.1k | 486/d | 333/d | ▁▁▁▁▁▁▁▅█▆▄▃▅▃ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 6 | **mixes** (+multitrack, outputs) | 6 | 6 | 1.2k | 394/d | 339/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-15 | [Rubydemir33/tidal-desktop](https://github.com/Rubydemir33/tidal-desktop) |
| 7 | **larp** (+vodka) | 20 | 20 | 3.3k | 383/d | 472/d | ▁▁▁▂▂▃▄▄▅▄▆▅▇█ | 2026-12-05 | [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) |
| 8 | **analyzes** (+visualizes) | 8 | 8 | 1.4k | 280/d | 306/d | ▁▁▁▁▁▃▁▁▁▁██▇▂ | 2026-12-09 | [chopratomas99/imaris](https://github.com/chopratomas99/imaris) |
| 9 | **simulates** | 6 | 6 | 1.0k | 279/d | 235/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▃ | 2026-12-13 | [highwolf193/gams](https://github.com/highwolf193/gams) |
| 10 | **molecular** | 6 | 6 | 867 | 182/d | 192/d | ▁▁▁▁▁▁▁▁▁▁██▇▃ | 2026-12-05 | [darkbest21/gaussian-16](https://github.com/darkbest21/gaussian-16) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, audio-dsp, pro-audio, audio-effect, 77 more) | 252 | 252 | 48.7k | 13.2k/d | 12.5k/d | ▁▁▁▁▁▁▁▁▁▁▄▅▆█ | 2026-12-13 | [aminaferreira/nemetschek-allplan-2026](https://github.com/aminaferreira/nemetschek-allplan-2026) | flat-stars |
| 2 | **audio-plugin** (+vst, virtual-instrument, composers, strings, music-production, 266 more) | 216 | 216 | 42.1k | 11.9k/d | 10.7k/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-04 | [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+wondershare, apply, setup, windows-app, install, 63 more) | 360 | 353 | 79.2k | 10.8k/d | 9.5k/d | ▁▁▁▁▁▁▁▁▁▁█▅▁▁ | 2026-12-04 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **beginners** (+tips, tricks, initial, ehancements, unity-3d, 3 more) | 57 | 57 | 11.0k | 3.3k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | same-day, flat-stars |
| 5 | **aax** (+demo, mixing, mastering, vst3, emulates, 17 more) | 51 | 51 | 9.7k | 2.3k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▃ | 2026-12-13 | [mohansari230/motu-digital-performer-11](https://github.com/mohansari230/motu-digital-performer-11) | same-day, flat-stars |
| 6 | **artists** (+displacement, keyer, redgiant-vfx-chromatic-displacement-tutorial, supercomp, rendering, 9 more) | 33 | 33 | 6.4k | 1.8k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-13 | [Ramirezthomas/adobe-substance-3d-painter-2026](https://github.com/Ramirezthomas/adobe-substance-3d-painter-2026) | flat-stars |
| 7 | **mesher** (+fea, cfd, solver, cad, modeling, 2 more) | 27 | 27 | 5.1k | 1.1k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▂ | 2026-12-13 | [Calmeida2008/eviews](https://github.com/Calmeida2008/eviews) | flat-stars |
| 8 | **coregold** (+vcc, usdt, visa, december, checkout, 19 more) | 96 | 87 | 7.3k | 916/d | 670/d | ▁▁▁▂▃▄▅█▄▂▅▅▅▂ | 2026-12-04 | [Web-lake/clo-enterprise-2026](https://github.com/Web-lake/clo-enterprise-2026) | near-duplicate, flat-stars |
| 9 | **premium** (+latest, complete, update, gamers) | 22 | 22 | 3.9k | 858/d | 902/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▅ | 2026-12-07 | [TriRamirez/distrokid-desktop](https://github.com/TriRamirez/distrokid-desktop) | same-day, flat-stars |
| 10 | **producers** (+portable, midi, beginner-biotek-2, tracktion-outersect-2026, tracktion-biotek-2-tutorial, 2 more) | 15 | 15 | 2.8k | 813/d | 718/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-04 | [SergeyMenon/ujam-beatmaker-nemesis](https://github.com/SergeyMenon/ujam-beatmaker-nemesis) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>engineers</b>: 29 repos, 5.9k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 692★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 340★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …
- [RitOnchain/100x-claude-engineer](https://github.com/RitOnchain/100x-claude-engineer) 199★ Code like a team of 100 senior FAANG engineers.
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 193★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [New-true-node/dassault-abaqus-standard-2024](https://github.com/New-true-node/dassault-abaqus-standard-2024) 192★ Abaqus Standard 2024 is finite element analysis software used by engineers to s…

</details>

<details><summary><b>desktop-connector</b>: 18 repos, 3.4k stars</summary>

- [emekanikitin/autodesk-vault-professional-2026](https://github.com/emekanikitin/autodesk-vault-professional-2026) 202★ Autodesk Vault Professional 2026 is a product data management system for CAD fi…
- [shirley-fisher/autodesk-autocad-map-3d-2026](https://github.com/shirley-fisher/autodesk-autocad-map-3d-2026) 199★ Autodesk AutoCAD Map 3D 2026 is Autodesk's GIS-focused CAD platform for Windows…
- [STAR-SKY-FIRE/autodesk-autocad-architecture-2026](https://github.com/STAR-SKY-FIRE/autodesk-autocad-architecture-2026) 198★ Draws building sections, elevations and schedules from parametric models in the…
- [floresbryan87/autodesk-autocad-plant-3d-2026](https://github.com/floresbryan87/autodesk-autocad-plant-3d-2026) 197★ Autodesk AutoCAD Plant 3D 2026 is plant design software that routes piping, bui…
- [webowlgreen/autodesk-fusion-2026](https://github.com/webowlgreen/autodesk-fusion-2026) 197★ Autodesk Fusion 2026 is a CAD, CAM and CAE design platform for Windows. Include…

</details>

<details><summary><b>designers</b>: 14 repos, 2.7k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 320★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 205★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 199★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …
- [richardyildirim/rpg-maker-unite](https://github.com/richardyildirim/rpg-maker-unite) 199★ For RPG designers building tile-based games, Rpg Maker Unite is the Windows edi…
- [ForgeKernelGit477/native-instruments-komplete-15-ultimate-collectors-edition](https://github.com/ForgeKernelGit477/native-instruments-komplete-15-ultimate-collectors-edition) 197★ For composers and sound designers, Komplete 15 Ultimate Collectors Edition bund…

</details>

<details><summary><b>rob</b>: 13 repos, 1.3k stars</summary>

- [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) 205★ Rob Run PRIVATE Cheat 2026 — Silent Aim, Loot ESP, Instant Money, Fly Speed. Pr…
- [Blockdescreate/rob-run-ghost-mode](https://github.com/Blockdescreate/rob-run-ghost-mode) 176★ Rob Run Cheat 2026 — Aimbot, ESP, Wallhack, Triggerbot, Money Cheat, Speed Hack…
- [coseribiwry6/ROB-RUN-Krolik-Internal](https://github.com/coseribiwry6/ROB-RUN-Krolik-Internal) 176★ Krolik Internal — ROB RUN internal cheat. Aimbot, Player ESP, CHAMS, Loot ESP, …
- [alidmahbub/rob-run-mod-trainer](https://github.com/alidmahbub/rob-run-mod-trainer) 109★ Rob Run Mod Trainer outlines loot through walls and tags heist objects.
- [DaemonSoldier/rob-run-pl-mod-menu](https://github.com/DaemonSoldier/rob-run-pl-mod-menu) 106★ Rob Run Cheat 2026 — Aimbot, ESP, Wallhack, Triggerbot, Nieskończona kasa, Spee…

</details>

<details><summary><b>gpt-6.3</b>: 9 repos, 3.1k stars</summary>

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) 1.2k★ Two paths in one repo: learn quant trading from zero, or trade now with a team …
- [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) 706★ 2,908 things people made with GPT-6.3 Astra on X, with covers, MP4s and how the…
- [Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) 363★ The quant playbook your AI runs: a GPT-6.3 Astra agent that works the desk alon…
- [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) 291★ 用 GPT-6.3 Astra、Codex 和 Blender 重建雨后的爱丁堡老城。从韦弗利桥到皇家一英里，包含 14 幅街景静帧、44 秒短片及两处 36…
- [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) 233★ Turn GPT-6.3 Astra into a 24/7 autonomous quant trader — 44 strategies, 13 runn…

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
