<div align="center">

# starwave

**GitHub Trending shows you the repos that are already famous.<br>starwave shows you the waves forming right now.**

[![ci](https://github.com/Chaoqi31/starwave/actions/workflows/ci.yml/badge.svg)](https://github.com/Chaoqi31/starwave/actions/workflows/ci.yml)
[![daily snapshot](https://github.com/Chaoqi31/starwave/actions/workflows/daily.yml/badge.svg)](https://github.com/Chaoqi31/starwave/actions/workflows/daily.yml)
[![dependencies: 0](https://img.shields.io/badge/dependencies-0-2ea44f)](package.json)
[![node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933)](package.json)
[![license: MIT](https://img.shields.io/badge/license-MIT-0969da)](LICENSE)

English · [简体中文](README.zh-CN.md) · [Live site](https://chaoqi31.github.io/starwave/) · [Today's JSON](https://chaoqi31.github.io/starwave/latest.json)

<img src="assets/waves.svg" alt="starwave terminal output: today's waves ranked by stars per day, and the clusters that look coordinated" width="100%">

</div>

A wave is a group of new repos that start using the same word at the same time. It forms around a model that launched last week, a harness everyone is writing plugins for, or a demo format that caught on. starwave reads every GitHub repo created in the last 14 days, finds the words whose use has burst against the 60 days before, and groups the repos around them. It ranks the groups by stars per day and sets aside the ones built from copies of one template.

```bash
npx github:Chaoqi31/starwave
```

You need Node 20 or newer and a GitHub token. A logged-in `gh` CLI works, and so does `GITHUB_TOKEN`.

## What it found on 2026-09-30

These numbers come from the 12:53 UTC capture that the tests use. The image at the top and the table below update every day.

- **jev: 249 repos and 145k stars in 15 days.** TypeSafe AI released its Jev decision model on September 15. starwave merged 40 terms into this wave (`laya`, `typesafe`, `system-one`, `decision-model`, and more), which no single keyword search would join. The wave's best day was September 21, with 24,568 new stars. It is cooling: its repos gained 10.3k stars a day on average over the 14 days, and 5.1k a day over the last 3.
- **opus: 21 repos about things people made with Claude Opus 5.5, 13 of them videos rendered in code.** The oldest is 8 days old. They gained 1.1k stars a day over the last 3 days, and none of them was on GitHub Trending's daily or weekly list that day.
- **Two clusters look coordinated.** All 173 `apimart` repos mention the same API reseller, and 146 of them were created on September 24. Four hours after the capture, 105 of the 173 returned 404. The 44 repos of the `auto-raid-complete-script` wave, all Roblox script executors, were created on September 18, and 98 % of their stars from the last 14 days arrived on one day, September 27. starwave lists both under "Looks coordinated", outside the ranking.

## Why not GitHub Trending?

| | GitHub Trending | starwave |
|---|---|---|
| What it ranks | single repos | groups of new repos that share a bursting term |
| Which repos | any age | created in the last 14 days |
| A launch with 249 satellite repos | separate entries, if any make the top 25 | one wave, with every repo |
| Near-identical repo clusters | no such view | listed apart, with the measurement behind each flag |
| Momentum | stars today, this week, or this month | stars per day over the last 3 days, and a 14-day chart |
| Output | a web page | terminal, Markdown, JSON, and an agent skill |

## Today's waves

A GitHub Action rewrites this table every day at 06:17 UTC. Earlier days are in [`data/`](data).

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

## Usage

```bash
npx github:Chaoqi31/starwave                           # waves from the last 14 days
npx github:Chaoqi31/starwave --show jev                # every repo in one wave, with its 14-day star chart
npx github:Chaoqi31/starwave --days 7 --min-stars 100  # a shorter window with a higher bar
npx github:Chaoqi31/starwave --json                    # the full snapshot, for scripts and agents
npx github:Chaoqi31/starwave --md                      # a Markdown table, ready to paste
```

The first run takes 3 to 5 minutes, because the GitHub search API allows 30 requests a minute. starwave caches results in `~/.cache/starwave` for 6 hours, so the next run returns at once. The first `npx github:` call also downloads and builds starwave, which took 10 seconds on a fast connection and 2 minutes on a slow one. To keep a `starwave` command around, run `npm install -g github:Chaoqi31/starwave`.

| Option | Default | Meaning |
|---|---|---|
| `--days <n>` | 14 | recent window, in days |
| `--min-stars <n>` | 40 | minimum stars for a recent repo |
| `--baseline-days <n>` | 60 | baseline window before the recent one |
| `--baseline-min-stars <n>` | 150 | minimum stars for a baseline repo |
| `--top <n>` | 15 | waves to print per section |
| `--show <id>` | | list every repo in one wave |
| `--json`, `--md` | | print JSON or Markdown instead of the table |
| `--from <file>` | | read a saved capture or snapshot (`.json` or `.json.gz`) instead of calling GitHub |
| `--save <file>` | | write the raw capture |
| `--no-history` | | skip star history (about 500 requests) |
| `--no-cache`, `--no-color` | | ignore the cache, plain output |

## Use it from your agent

`skills/starwave/SKILL.md` teaches Claude Code, Codex, and other agents that read `SKILL.md` to run starwave and summarize the result. After you install it, ask "what's blowing up on GitHub this week?"

In Claude Code:

```text
/plugin marketplace add Chaoqi31/starwave
/plugin install starwave@starwave
```

With the skills CLI, for any agent:

```bash
npx skills add Chaoqi31/starwave
```

## How it works

1. Fetch every repo created in the last 14 days with at least 40 stars, and a baseline of repos from the 60 days before with at least 150 stars. The search API returns at most 1,000 results per query, so starwave splits the dates into slices.
2. Turn each repo into a set of terms: the latin tokens of its name and description, the parts of joined words (`hermes-jev-skills` also gives `jev`), and its topics, minus a stop list.
3. Set aside templated repos. A repo whose terms match a repo from another owner with a Jaccard similarity of 0.6 or more counts as a copy, and copies are grouped on their own.
4. Score each term by burst: recent repos that carry it, divided by the number the baseline predicts. Merge terms whose repo sets overlap by 40 % or more into one wave. Drop waves whose repos share nothing beyond the wave's own terms.
5. Fetch the star history of every repo in every wave, 6 requests at a time. That gives stars per day over the last 3 days and a 14-day chart on the same repos as the lifetime rate.

[DESIGN.md](DESIGN.md) has the thresholds, the reasons for them, and the tests that pin them.

## Get the data without installing anything

- [chaoqi31.github.io/starwave](https://chaoqi31.github.io/starwave/) shows today's waves.
- [`latest.json`](https://chaoqi31.github.io/starwave/latest.json) is today's snapshot. Its shape is `Snapshot` in [DESIGN.md](DESIGN.md#data-shapes-srctypests).
- [`data/YYYY-MM-DD.json.gz`](data) is one snapshot per day, about 40 KB each.

## Use it as a library

The package exports `detectWaves`, `renderMarkdown`, `renderTable`, and the types. The library makes no network calls. Give it `Repo[]` arrays, for example from `--save capture.json`.

```ts
import { readFileSync } from "node:fs";
import { detectWaves, renderMarkdown } from "starwave";

const { recentWindow, baselineWindow, recent, baseline } = JSON.parse(readFileSync("capture.json", "utf8"));
const waves = detectWaves(recent, baseline, { today: "2026-09-30" });
const snapshot = { generatedAt: new Date().toISOString(), recentWindow, baselineWindow, recentCount: recent.length, baselineCount: baseline.length, waves };
console.log(renderMarkdown(snapshot, { top: 10 }));
```

## FAQ

**Is a flagged wave spam?** starwave does not decide that. Each flag names a measurement: `same-day` means 60 % or more of the repos were created on one day, `few-owners` means fewer owners than half the repos, `flat-stars` means no repo holds 10 % of the stars, and `near-duplicate` means the repos are copies of one template. Run `--show <id>` and look at the repos.

**Why only repos from the last 14 days?** GitHub Trending already covers established repos. A wave is visible first in new repos that borrow each other's words.

**Does it read Chinese, Japanese, or Korean descriptions?** Not yet. A CJK description contributes only its latin tokens and topics. Many CJK repos still join a wave through their names and topics.

**What does a run cost?** Only API quota: about 60 search requests and 500 star-history requests on your own token.

**How were the thresholds chosen?** On one capture from 2026-09-30, which is also the test fixture. The tests name the repos each threshold has to keep in or out.

## Star history

[![Star history of Chaoqi31/starwave](https://api.star-history.com/svg?repos=Chaoqi31/starwave&type=Date)](https://star-history.com/#Chaoqi31/starwave&Date)

If starwave showed you a wave before your timeline did, a star helps the next person find it.

MIT license.
