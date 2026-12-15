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
_recent 3,350 repos  2026-12-01..2026-12-15  stars>=40 · baseline 5,055 repos  2026-10-02..2026-11-30  stars>=150 · generated 2026-12-15 01:52 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **pure-rust** | 8 | 4 | 27.1k | 2.1k/d | 2.6k/d | ▁▅█▅▅▄▄▃▅▄▃▅▇▄ | 2026-12-02 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 2 | **larp** (+vodka, mod-menu) | 19 | 18 | 20.3k | 2.1k/d | 640/d | ▁▁▁▁▇█▇▆▆▄▂▂▂▂ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 3 | **uncensored** (+abliterated) | 19 | 17 | 10.4k | 2.0k/d | 842/d | ▂▂▁▁▁▁▁▁▁▆█▃▃▂ | 2026-12-01 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) |
| 4 | **nano-banana-3** | 5 | 4 | 5.4k | 1.1k/d | 513/d | ▁▁▁▁▁▁▁▁▅█▅▂▄▃ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 5 | **lean4** | 17 | 15 | 4.0k | 460/d | 164/d | ▁▁▂▂▆█▅▅▅█▃▃▃▂ | 2026-12-01 | [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) |
| 6 | **blender-extension** (+game-ready) | 6 | 5 | 2.6k | 336/d | 8/d | ▁▁▁▁▁▁█▇▅▁▁▁▁▁ | 2026-12-07 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) |
| 7 | **apply** | 13 | 13 | 1.3k | 194/d | 84/d | ▁▁▁▂▂▂▁▅█▂▁▁▄▁ | 2026-12-04 | [egenbearo1986/patinel-shader](https://github.com/egenbearo1986/patinel-shader) |
| 8 | **nemesiis** (+cve-2026-142748, iis, asp, asp.net) | 8 | 8 | 1.1k | 182/d | 49/d | ▁▁▁▁▁▁▁▁█▅▃▂▂▁ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 9 | **changed** | 7 | 6 | 1.2k | 177/d | 150/d | ▁▁▁▁▁▁▁▁▁▆█▆▃▂ | 2026-12-04 | [papapitufo/atlas](https://github.com/papapitufo/atlas) |
| 10 | **orders** | 10 | 10 | 1.1k | 165/d | 194/d | ▁▂▁▁▁▁▁▁▅▂▂▂█▁ | 2026-12-02 | [Ryze-AI-Adgent/shopify-mcp](https://github.com/Ryze-AI-Adgent/shopify-mcp) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **aax** (+demo, audio-plugin, vst, mastering, mixing, 137 more) | 299 | 299 | 13.6k | 9.6k/d | 4.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-01 | [bmz404/ReelCue](https://github.com/bmz404/ReelCue) | flat-stars |
| 2 | **software-engineering** (+wondershare, automate, adjust, setup, install, 56 more) | 352 | 347 | 20.9k | 4.1k/d | 5.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-01 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 3 | **mesher** (+fea, cfd, solver, modeling, dassault, 4 more) | 39 | 39 | 1.8k | 1.3k/d | 604/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-12 | [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) | flat-stars |
| 4 | **coregold** (+vcc, usdt, visa, ustd, december, 37 more) | 127 | 65 | 9.5k | 1.2k/d | 593/d | ▂▂▃▁▁▁▃▃▄▆█▄▁▃ | 2026-12-01 | [proofofian/treasury-deposit-tokens](https://github.com/proofofian/treasury-deposit-tokens) | near-duplicate, flat-stars |
| 5 | **values** (+restore, save, profiles, config, quick, 10 more) | 55 | 55 | 4.8k | 918/d | 745/d | ▁▁▁▁▁▁▁▁█▁▁▇▁▁ | 2026-12-08 | [SummitFiscalLeap/Pukey-ModLoader](https://github.com/SummitFiscalLeap/Pukey-ModLoader) | near-duplicate, same-day, flat-stars |
| 6 | **enhanced** | 13 | 13 | 4.7k | 903/d | 25/d | ▁▁▁▁▁▁▁▁▁█▁▁▁▁ | 2026-12-01 | [ActivistHide/BorderlessGaming-Enhanced](https://github.com/ActivistHide/BorderlessGaming-Enhanced) | same-day |
| 7 | **video-tools** (+portable, nle, video-production, production, kontakt) | 27 | 27 | 1.1k | 823/d | 383/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-13 | [Greensoft59/millumin](https://github.com/Greensoft59/millumin) | flat-stars |
| 8 | **saved** (+presets, config-optimizer, tarkov, tweaker, calculator, 2 more) | 37 | 37 | 3.3k | 511/d | 401/d | ▁▁▁▁▁▁▁▃█▁▂▆▂▁ | 2026-12-02 | [Elfonie/TypePatchLLM](https://github.com/Elfonie/TypePatchLLM) | flat-stars |
| 9 | **game-tool** (+game-overlay, timers, overlay, game-companion, damage, 3 more) | 20 | 20 | 3.3k | 505/d | 0/d | ▁▁▁▁▁▁▁▆█▂▁▁▁▁ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 10 | **gta6-download** (+gta6-pc-port, graphics-optimization, gta6-leonida, gta6-pc-version, gta6-project, 9 more) | 8 | 8 | 1.2k | 324/d | 1/d | ▁▁▁▁▁▁▁▂▂▁█▁▁▁ | 2026-12-04 | [Villageuepincers/GTA6-Vice-City-Port-Research](https://github.com/Villageuepincers/GTA6-Vice-City-Port-Research) | near-duplicate |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>pure-rust</b>: 8 repos, 27.1k stars</summary>

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 26.3k★ A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative…
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) 224★ Pure-Rust/WASM zero-dependency headless 3D renderer with opt-in Apple Metal 3 H…
- [sungkue/FormFrame](https://github.com/sungkue/FormFrame) 161★ Zero-dependency pure-Rust 37-op headless 3D CLI (CPU 0% GPU default + optional …
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) 118★ Pure-Rust (Native + WASM) headless rigging, kinematics & procedural animation e…
- [raspy135/Tsuki](https://github.com/raspy135/Tsuki) 106★ Pure-Rust O(1)-VRAM continual RL & self-distillation engine for SmallTide (Qwen…

</details>

<details><summary><b>larp</b>: 19 repos, 20.3k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 17.0k★ LarpCity main repository.
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 594★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 492★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 360★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 356★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs

</details>

<details><summary><b>uncensored</b>: 19 repos, 10.4k stars</summary>

- [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) 6.7k★ Your own uncensored AI on your computer or phone. One command checks your devic…
- [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) 1.9k★ 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+）
- [vipeak/vipeak-ai-intro](https://github.com/vipeak/vipeak-ai-intro) 301★ Uncensored NSFW AI video API & generator for adults — Seedance Spicy (2.5 & 3.0…
- [BraDeep-AI/AI-HotStuff](https://github.com/BraDeep-AI/AI-HotStuff) 188★ Your go-to AI generator for hot photos, realistic videos, and unrestricted crea…
- [LightningTruss/Uncensored-AI-Generation](https://github.com/LightningTruss/Uncensored-AI-Generation) 157★ AI tool for generating uncensored images and videos! Get For Free - https://top…

</details>

<details><summary><b>nano-banana-3</b>: 5 repos, 5.4k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.3k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) 1.2k★ Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native …
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 654★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 199★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…
- [paolotosolini/nano-banana-3-layer-explode](https://github.com/paolotosolini/nano-banana-3-layer-explode) 55★ Split photos and 360° panoramas into layers with Nano Banana 3, then explore th…

</details>

<details><summary><b>lean4</b>: 17 repos, 4.0k stars</summary>

- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) 1.6k★ Open collection of machine-checked mathematical and computer science formalizat…
- [stubbi/qed](https://github.com/stubbi/qed) 521★ The proof registry
- [lexifina/lean-us-law](https://github.com/lexifina/lean-us-law) 387★ US federal and state law in force, in Lean 4 · Part of global law
- [Kuberwastaken/leanvidhan](https://github.com/Kuberwastaken/leanvidhan) 237★ The Indian Constitution Lean Formalisation Project
- [lean-cn-law/lean-cn-law](https://github.com/lean-cn-law/lean-cn-law) 167★ China's first open-source Lean 4 formalization & machine-checked legislative ve…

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
