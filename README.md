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
