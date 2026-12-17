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
_recent 3,819 repos  2026-12-03..2026-12-17  stars>=40 · baseline 5,059 repos  2026-10-04..2026-12-02  stars>=150 · generated 2026-12-17 13:11 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **designers** | 17 | 17 | 2.4k | 796/d | 712/d | ▁▁▁▁▁▁▁▁▁▁▁▇▇█ | 2026-12-13 | [jacquelinegonzalez09/siemens-solid-edge](https://github.com/jacquelinegonzalez09/siemens-solid-edge) |
| 2 | **larp** (+vodka) | 19 | 19 | 3.4k | 394/d | 464/d | ▁▁▁▂▃▃▅▄▄▅▅▇▆█ | 2026-12-03 | [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) |
| 3 | **multitrack** (+magix) | 8 | 8 | 609 | 263/d | 74/d | ▁▁▁▁▁▁▄▁▄▁▁▁▁█ | 2026-12-09 | [santi3215/vegas-pro-23-taralin](https://github.com/santi3215/vegas-pro-23-taralin) |
| 4 | **ensemble** | 6 | 6 | 502 | 220/d | 116/d | ▁▁▁▁▁▁▁▁▁▁▁▃▃█ | 2026-12-14 | [mehmetbarbosa/cinesamples-hollywoodwinds](https://github.com/mehmetbarbosa/cinesamples-hollywoodwinds) |
| 5 | **post-quantum** (+cryptography, pqc, quantum, post-quantum-cryptography, dsa) | 14 | 13 | 2.4k | 213/d | 111/d | ▂▃█▇▇█▆▇▂▆█▄▄▄ | 2026-12-03 | [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) |
| 6 | **cve-2026-142748** (+nemesiis, asp, asp.net, iis) | 8 | 8 | 1.3k | 167/d | 39/d | ▁▁▁▁▁▁█▅▃▂▂▂▂▁ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 7 | **studios** | 6 | 6 | 618 | 157/d | 58/d | ▁▁▃▄▄▃▃▂▂▂▁▂▂█ | 2026-12-04 | [synvia-corp/Open-Higgsfield](https://github.com/synvia-corp/Open-Higgsfield) |
| 8 | **apply** | 11 | 11 | 1.1k | 154/d | 24/d | ▁▁▁▁▁▅█▂▁▁▄▁▁▁ | 2026-12-08 | [egenbearo1986/patinel-shader](https://github.com/egenbearo1986/patinel-shader) |
| 9 | **prime** | 7 | 7 | 465 | 123/d | 38/d | ▁▁▁▂▄▅▃▇▂▁▂▂▁█ | 2026-12-05 | [Savagepakind/tcs-nqt-coding-practice-platform](https://github.com/Savagepakind/tcs-nqt-coding-practice-platform) |
| 10 | **assemble** | 5 | 5 | 487 | 84/d | 15/d | ▁▁▁▁▁▁█▁▃▁▅▁▁▂ | 2026-12-08 | [satyaegaatmaja-creator/kling-4-0-prompts](https://github.com/satyaegaatmaja-creator/kling-4-0-prompts) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, demo, pro-tools-audio, audio-effect, audio-dsp, 184 more) | 470 | 470 | 70.7k | 21.4k/d | 20.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▇██ | 2026-12-05 | [loris23-byte/windows-app-volume-mixer](https://github.com/loris23-byte/windows-app-volume-mixer) | flat-stars |
| 2 | **skydive-alternative** (+voice-control, skydive, desktop-agent, clicks, computer-use-agent) | 11 | 11 | 26.6k | 13.4k/d | 8.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | same-day |
| 3 | **software-engineering** (+wondershare, windows-app, setup, install, adjust, 57 more) | 354 | 347 | 77.0k | 11.6k/d | 24.3k/d | ▁▁▁▁▁▁▁▁▁▁▁█▅▁ | 2026-12-04 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **aax** (+audio-plugin, vst, distortion, mixing, saturation, 144 more) | 181 | 181 | 32.0k | 10.0k/d | 9.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-08 | [Light-good2006/devious-machines-texture](https://github.com/Light-good2006/devious-machines-texture) | same-day, flat-stars |
| 5 | **virtual-instrument** (+composers, strings, desktop-tools, orchestral, percussion, 155 more) | 96 | 96 | 12.6k | 4.7k/d | 3.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▆▆█ | 2026-12-14 | [Kowalczykgalih5307/audiobro-la-modern-strings](https://github.com/Kowalczykgalih5307/audiobro-la-modern-strings) | near-duplicate, same-day, flat-stars |
| 6 | **mesher** (+fea, cfd, portable, dassault, catia, 41 more) | 76 | 76 | 13.8k | 4.2k/d | 4.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-13 | [Calmeida2008/eviews](https://github.com/Calmeida2008/eviews) | flat-stars |
| 7 | **beginners** (+tips, tricks, initial, ehancements, flyway, 25 more) | 89 | 89 | 10.4k | 3.8k/d | 2.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▅▅█ | 2026-12-09 | [Spandey399/ansys-sherlock-2024](https://github.com/Spandey399/ansys-sherlock-2024) | near-duplicate, flat-stars |
| 8 | **artists** (+pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, keyer, supercomp, redgiant-knoll-light-factory-demo, 15 more) | 47 | 47 | 6.4k | 2.1k/d | 1.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▆▇█ | 2026-12-04 | [FireFast34/foundry-mari](https://github.com/FireFast34/foundry-mari) | flat-stars |
| 9 | **engineers** (+scientists, siemens-nx) | 40 | 40 | 7.2k | 2.0k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-09 | [kunchenguid/reav](https://github.com/kunchenguid/reav) | flat-stars |
| 10 | **producers** (+native-instruments-komplete, tracktion-biotek-2-tutorial, beginner-biotek-2, reason-studios-reason-13-2026, dawesome, 2 more) | 34 | 34 | 4.1k | 1.5k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▅▆█ | 2026-12-04 | [gianggroup21/telestream-wirecast](https://github.com/gianggroup21/telestream-wirecast) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>designers</b>: 17 repos, 2.4k stars</summary>

- [jacquelinegonzalez09/siemens-solid-edge](https://github.com/jacquelinegonzalez09/siemens-solid-edge) 192★ For mechanical and electrical designers, Siemens Solid Edge is the Windows CAD …
- [ning-trivedi/audio-imperia-jaeger](https://github.com/ning-trivedi/audio-imperia-jaeger) 190★ Audio Imperia Jaeger; orchestral sample library for cinematic scoring; epic str…
- [perryeric91/autodesk-vred-professional-2026](https://github.com/perryeric91/autodesk-vred-professional-2026) 190★ Autodesk Vred Professional 2026 is a real-time rendering and visualization tool…
- [amvolkov2005/fontforge](https://github.com/amvolkov2005/fontforge) 189★ FontForge is an open-source font editor used by type designers and developers t…
- [ikennamitchell1709/lightwright](https://github.com/ikennamitchell1709/lightwright) 189★ Lightwright; entertainment lighting documentation for the Windows desktop; fixt…

</details>

<details><summary><b>larp</b>: 19 repos, 3.4k stars</summary>

- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 722★ Free, open-source mod menu and trainer for GTA VI story mode, built on ViceHook
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 436★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…
- [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) 422★ 
- [nogueiraaaabb/aura](https://github.com/nogueiraaaabb/aura) 300★ AURA - fork of larp for NVIDIA GTX 16 / DXR 1.0 \| Fork do larp para NVIDIA GTX …
- [cgz12345/vodka-legacy](https://github.com/cgz12345/vodka-legacy) 252★ Vodka Legacy — independent legacy-GPU compatibility fork of Vodka/LARP. Compute…

</details>

<details><summary><b>multitrack</b>: 8 repos, 609 stars</summary>

- [santi3215/vegas-pro-23-taralin](https://github.com/santi3215/vegas-pro-23-taralin) 108★ Grade color beside timeline and animate OFX envelopes with Bézier easing.
- [Ultimateplusoul/vegas-pro-free-2026](https://github.com/Ultimateplusoul/vegas-pro-free-2026) 105★ Vegas Pro Free 2026 refers to unauthorized patched installers, keygens, and pre…
- [ethanplusai/tempu](https://github.com/ethanplusai/tempu) 73★ TEMPU for Mac — make music with your own Codex or Claude Code in a multitrack s…
- [azevedoirfan63/magix-movie-studio-2026-suite](https://github.com/azevedoirfan63/magix-movie-studio-2026-suite) 66★ For video editors working on personal projects, Magix Movie Studio 2026 Suite i…
- [irfansystems/mixcraft-10-recording-studio](https://github.com/irfansystems/mixcraft-10-recording-studio) 66★ Mixcraft 10 Recording Studio; multitrack audio recording and mixing workstation…

</details>

<details><summary><b>ensemble</b>: 6 repos, 502 stars</summary>

- [mehmetbarbosa/cinesamples-hollywoodwinds](https://github.com/mehmetbarbosa/cinesamples-hollywoodwinds) 189★ Cinesamples Hollywoodwinds is an orchestral woodwind sample library that layers…
- [slow-app07/presonus-notion-7](https://github.com/slow-app07/presonus-notion-7) 65★ PreSonus Notion 7; music notation and scoring software for Windows desktop; sco…
- [johnsonandres/ujam-symphonic-elements-striiiings](https://github.com/johnsonandres/ujam-symphonic-elements-striiiings) 64★ Ujam Symphonic Elements Striiiings; orchestral string ensemble plugin for Windo…
- [qford1991/reason-studios-friktion](https://github.com/qford1991/reason-studios-friktion) 63★ Reason Studios Friktion models bowed string physical behavior for Windows compo…
- [Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro](https://github.com/Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro) 62★ Vienna Symphonic Library Synchron Strings Pro is a virtual string ensemble libr…

</details>

<details><summary><b>post-quantum</b>: 14 repos, 2.4k stars</summary>

- [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) 891★ Post-quantum BTC transaction authorization using P2MR and ML-DSA-65
- [DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe) 329★ Agent skill that migrates any codebase to post-quantum cryptography (hybrid ML-…
- [mogons/post-quantum-cryptography-rs](https://github.com/mogons/post-quantum-cryptography-rs) 213★ Post Quantum Engineer, Developer, Quantum Resistance. Opinionated post-quantum …
- [therandomsecurityguy/aperture](https://github.com/therandomsecurityguy/aperture) 185★ See what your agents are doing. Agentic security observability with PQC-only cr…
- [sortforge/ttsort](https://github.com/sortforge/ttsort) 123★ Fast, formally verified constant-time SIMD sort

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
