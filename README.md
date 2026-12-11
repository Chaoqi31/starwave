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
_recent 2,836 repos  2026-11-27..2026-12-11  stars>=40 · baseline 4,932 repos  2026-09-28..2026-11-26  stars>=150 · generated 2026-12-11 23:36 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+windows-x64, remappable, hotkeys, module-loader, portable-app) | 64 | 63 | 12.3k | 3.3k/d | 1.7k/d | ▂▂▃▄▃▇▅▂▂▂▂█▆▆ | 2026-11-27 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **larp** (+rdna) | 12 | 11 | 18.2k | 3.2k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▇█▇▆▆▄ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 3 | **pure-rust** | 7 | 4 | 19.1k | 2.2k/d | 1.6k/d | ▁▁▁▁▁▅█▅▅▄▄▃▅▄ | 2026-12-02 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 4 | **presets** (+stutter-fix, saved, config-optimizer, tweaker, entries, 2 more) | 32 | 32 | 3.6k | 1.2k/d | 680/d | ▃▂▂▄▁▂▃▂▁▂▁▅█▅ | 2026-11-27 | [Archmorattle/ExplorerPatcher-Enhanced](https://github.com/Archmorattle/ExplorerPatcher-Enhanced) |
| 5 | **blender-extension** (+game-ready) | 6 | 5 | 2.6k | 686/d | 518/d | ▁▁▁▁▁▁▁▁▁▁█▇▅▁ | 2026-12-07 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) |
| 6 | **cve-2026-142748** (+nemesiis, asp, asp.net, iis) | 6 | 6 | 980 | 479/d | 295/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 7 | **victory** (+mod-menu) | 26 | 26 | 5.7k | 452/d | 142/d | ▄▄▄▄█▆▄▃▂▂▂▂▂▂ | 2026-11-27 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 8 | **designing** | 8 | 3 | 626 | 298/d | 158/d | ▁▁▁▁▁▂▃▂▁▂▂█▇█ | 2026-12-02 | [Justin-sky/experience-engine-skill](https://github.com/Justin-sky/experience-engine-skill) |
| 9 | **unreal-engine-5** (+marvel-rivals, interactive-map) | 7 | 7 | 888 | 297/d | 182/d | ▂▂▁▃▁▁▁▁▁▁▁▁█▁ | 2026-11-27 | [jojojotb/marvel-rivals-ue5-external-bounding-box-lenomir](https://github.com/jojojotb/marvel-rivals-ue5-external-bounding-box-lenomir) |
| 10 | **conversion** | 14 | 12 | 1.8k | 258/d | 158/d | ▁▁▁▅▂▂▃█▂▂▅▄▆▃ | 2026-11-28 | [sarwarner/dark-social-attribution](https://github.com/sarwarner/dark-social-attribution) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-10, windows-app, windows-11, utilities, activated, 4 more) | 132 | 128 | 15.4k | 1.9k/d | 399/d | ▁▁▁▁▁▁▁█▁▁▁▁▁▁ | 2026-11-27 | [Gostox/pioneer-dj-rekordbox-nobaron](https://github.com/Gostox/pioneer-dj-rekordbox-nobaron) | near-duplicate, same-day, flat-stars |
| 2 | **coregold** (+vcc, usdt, visa, applepay, ustd, 40 more) | 158 | 115 | 12.1k | 1.8k/d | 1.2k/d | ▂▂▃▄▆▆▇▃▁▂▅▅▇█ | 2026-11-27 | [AlbertusPecori930129/coregold-usdt-vcc-shopify-independent-store-plugins-billing](https://github.com/AlbertusPecori930129/coregold-usdt-vcc-shopify-independent-store-plugins-billing) | near-duplicate, flat-stars |
| 3 | **performance-tuning** (+directx-11, win32-api, cmake, directx-12, multithreading, 17 more) | 47 | 47 | 6.4k | 1.6k/d | 903/d | ▁▁▁█▁▁▁▁▁▁▁▁▆▁ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, flat-stars |
| 4 | **game-tool** (+overlay, game-overlay, timers, game-companion, dota-2, 1 more) | 21 | 21 | 3.4k | 1.4k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▂ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 5 | **values** (+restore, save, save-editor, profiles, unlocks, 5 more) | 33 | 33 | 2.1k | 1.0k/d | 703/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-08 | [jay1523joshi/microsoft-excel-raderen](https://github.com/jay1523joshi/microsoft-excel-raderen) | same-day, flat-stars |
| 6 | **autofarm** (+scripthub, on-screen, info, pastebin, roblox, 2 more) | 25 | 25 | 1.9k | 641/d | 11/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day, flat-stars |
| 7 | **setup** (+travelers, maintain, one-command, desktop-utility) | 38 | 37 | 3.8k | 617/d | 386/d | ▇█▁▃▁▁▁█▁▁▂▆▅▃ | 2026-11-27 | [nurkhairfitron-eng/fl-studio-installer-dedaven](https://github.com/nurkhairfitron-eng/fl-studio-installer-dedaven) | flat-stars |
| 8 | **comprehensive** (+focused) | 10 | 2 | 679 | 436/d | 192/d | ▁▁▁▁▁▁▁▁▁▁▃▄▄█ | 2026-12-07 | [PhoenixYin13/awesome-quant-econophysics](https://github.com/PhoenixYin13/awesome-quant-econophysics) | same-day, few-owners |
| 9 | **digital-art** (+image-manipulation, photo-management, color-grading, graphic-design, image-analysis, 1 more) | 10 | 10 | 1.3k | 371/d | 215/d | ▁▁▁█▁▁▁▁▁▁▁▁█▁ | 2026-11-27 | [Leandrojps7/illustrator-kalin-vector-design](https://github.com/Leandrojps7/illustrator-kalin-vector-design) | near-duplicate, same-day |
| 10 | **rob** (+configuration-management, rob-run, mod-menu, desktop-software, desktop-tools, 11 more) | 12 | 12 | 878 | 271/d | 261/d | ▁▁▁▁▁▂▁▁▁▁▁█▁▁ | 2026-12-02 | [BeastStorekeeperPlan/ROB-RUN-Aim-WH-Cheats](https://github.com/BeastStorekeeperPlan/ROB-RUN-Aim-WH-Cheats) | near-duplicate, same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 64 repos, 12.3k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.8k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [ampdonortrolley/antimicrox-Enhanced](https://github.com/ampdonortrolley/antimicrox-Enhanced) 477★ Unofficial enhanced fork of AntiMicroX 3.4.1 (GPL-3.0). Per-game auto profiles,…
- [ActivistHide/BorderlessGaming-Enhanced](https://github.com/ActivistHide/BorderlessGaming-Enhanced) 475★ Unofficial enhanced fork of Borderless Gaming 9.5.9 (GPL-2.0). Rule engine, pro…
- [AlchemistModify/Sparrow-Wallet-Enhanced](https://github.com/AlchemistModify/Sparrow-Wallet-Enhanced) 466★ Unofficial enhanced fork of Sparrow Wallet 2.3.0 (Apache-2.0). Portable vault, …
- [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) 223★ Portable Windows exe for chatting with local GGUF models - just run it, pick a …

</details>

<details><summary><b>larp</b>: 12 repos, 18.2k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 16.1k★ LarpCity main repository. Read-only mirror: git.larpcity.xyz/larpcity/larp
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 409★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 396★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 356★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs
- [VGLALALA/ReVictory-RDNA3](https://github.com/VGLALALA/ReVictory-RDNA3) 350★ Run the Xbox Series version of the game on Windows from your own copy, tuned fo…

</details>

<details><summary><b>pure-rust</b>: 7 repos, 19.1k stars</summary>

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 18.4k★ A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative…
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) 206★ Pure-Rust/WASM zero-dependency headless 3D renderer with opt-in Apple Metal 3 H…
- [sungkue/FormFrame](https://github.com/sungkue/FormFrame) 152★ Zero-dependency pure-Rust 37-op headless 3D CLI (CPU 0% GPU default + optional …
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) 98★ Pure-Rust (Native + WASM) headless rigging, kinematics & procedural animation e…
- [raspy135/Tsuki](https://github.com/raspy135/Tsuki) 86★ Pure-Rust O(1)-VRAM continual RL & self-distillation engine for SmallTide (Qwen…

</details>

<details><summary><b>presets</b>: 32 repos, 3.6k stars</summary>

- [Archmorattle/ExplorerPatcher-Enhanced](https://github.com/Archmorattle/ExplorerPatcher-Enhanced) 476★ Unofficial enhanced fork of ExplorerPatcher 26100.6 (GPL-2.0). Settings GUI ove…
- [LuckyHead11/ViceLauncher](https://github.com/LuckyHead11/ViceLauncher) 304★ Launcher for GTA VI PC port projects tracked at buildwatch.online. Installs, bu…
- [Eizovoid/gta-vi-ps5-patches](https://github.com/Eizovoid/gta-vi-ps5-patches) 301★ GTA VI XML patches for PS5 and PS5 Pro (PPSA38500). Includes 47 entries for 01.…
- [Spymcconnector/hyperframes-studio-plus](https://github.com/Spymcconnector/hyperframes-studio-plus) 204★ Community fork of HyperFrames — the open-source AI video editor where you write…
- [joeseesun/qiaomu-ui-learn-agy](https://github.com/joeseesun/qiaomu-ui-learn-agy) 186★ 乔木 UI 学习 Antigravity 插件：13,500+ 真实设计图库、62 个交互组件词典、44 种视觉风格与 Vibe Coding 复刻工作台 \|…

</details>

<details><summary><b>blender-extension</b>: 6 repos, 2.6k stars</summary>

- [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) 1.4k★ AI assistant and MCP bridge for Blender: chat with a local or cloud model that …
- [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) 715★ Free AI for Blender that edits only what you select: draw a region, pick faces …
- [skalolfira1981/unfoldry-uv](https://github.com/skalolfira1981/unfoldry-uv) 124★ UV toolkit for Blender: smart seams, one-click UV unwrap, checker maps, texel d…
- [ciotamarno1971/sinewly-rig](https://github.com/ciotamarno1971/sinewly-rig) 111★ Auto-rig add-on for Blender: one-click humanoid and quadruped rigs, bone placem…
- [ciotamarno1971/plinthwise-print](https://github.com/ciotamarno1971/plinthwise-print) 110★ Plinthwise print: a 3D printing add-on for Blender. Check manifold, overhangs a…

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
