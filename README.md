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
_recent 3,043 repos  2026-11-26..2026-12-10  stars>=40 · baseline 4,661 repos  2026-09-27..2026-11-25  stars>=150 · generated 2026-12-10 22:51 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **larp** (+rdna) | 9 | 8 | 17.0k | 3.6k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▇█▇▆▅ | 2026-12-01 | [larpcity/larp](https://github.com/larpcity/larp) |
| 2 | **portable** (+windows-x64, remappable, module-loader, hotkeys, portable-app) | 59 | 59 | 9.9k | 2.2k/d | 1.2k/d | ▁▂▂▃▄▃▅▆▂▂▂▂█▅ | 2026-11-26 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 3 | **hack** (+aimbot, respocket, tactical, readouts, undetected, 10 more) | 62 | 62 | 8.4k | 1.5k/d | 619/d | ▁▇█▁▅▂▃▂▃▂▂▅▂▃ | 2026-11-26 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 4 | **cve-2026-142748** (+nemesiis) | 5 | 5 | 698 | 698/d | 185/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-09 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 5 | **victory** (+mod-menu) | 32 | 31 | 6.6k | 611/d | 270/d | ▂▄▄▄▄█▆▅▃▂▂▃▂▃ | 2026-11-26 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 6 | **tarkov** (+escape-from-tarkov, spt) | 7 | 7 | 554 | 430/d | 184/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-08 | [Centershocontact/tarkov-quest-guide](https://github.com/Centershocontact/tarkov-quest-guide) |
| 7 | **macro** | 10 | 10 | 1.4k | 413/d | 111/d | ▁▇█▁▁▁▃▁▁▁▁▁▁▆ | 2026-11-26 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |
| 8 | **sniper** (+jito, perp) | 10 | 9 | 981 | 342/d | 164/d | ▁▇█▁▁▁▁▁▁▁▁▃▇▇ | 2026-11-26 | [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) |
| 9 | **shape** | 19 | 19 | 3.1k | 320/d | 86/d | ▁▇█▁▅▂▁▁▂▁▂▁▂▂ | 2026-11-26 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) |
| 10 | **post-quantum** (+cryptography, pqc, quantum) | 9 | 9 | 1.5k | 310/d | 221/d | ▁▁▁▁▁▁▁▃▃█▇▇█▆ | 2026-12-03 | [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **directx-11** (+performance-tuning, configuration, win32-api, cmake, directx-12, 17 more) | 43 | 43 | 5.8k | 2.9k/d | 902/d | ▁▁▁▁█▁▁▁▁▁▁▁▁▇ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, same-day, flat-stars |
| 2 | **software-engineering** (+windows-10, windows-app, utilities, windows-11, activated, 7 more) | 132 | 131 | 15.8k | 2.5k/d | 370/d | ▁▁▁▁▁▁▁▁█▁▁▁▁▂ | 2026-11-26 | [EnesKeremAYDIN/SeniorMode](https://github.com/EnesKeremAYDIN/SeniorMode) | near-duplicate, same-day, flat-stars |
| 3 | **game-tool** (+overlay, game-overlay, timers, dota2, dota-2, 6 more) | 21 | 21 | 3.4k | 2.5k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) | flat-stars |
| 4 | **presets** (+apply, blender-extension, tweaker, saved, config-optimizer, 2 more) | 31 | 31 | 3.9k | 2.3k/d | 451/d | ▁▃▂▂▃▂▂▃▁▁▂▁▅█ | 2026-11-26 | [eltirera1986/tumblewick-sim](https://github.com/eltirera1986/tumblewick-sim) | flat-stars |
| 5 | **values** (+save-editor, restore, save, savegame, unlocks, 5 more) | 33 | 33 | 2.2k | 2.1k/d | 728/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-08 | [jay1523joshi/microsoft-excel-raderen](https://github.com/jay1523joshi/microsoft-excel-raderen) | same-day, flat-stars |
| 6 | **coregold** (+vcc, usdt, visa, applepay, ustd, 37 more) | 147 | 126 | 11.0k | 1.3k/d | 838/d | ▂▃▄▃▅▇▆█▄▁▃▅▄▅ | 2026-11-26 | [Henriettepedersen30/Stablecoin-Payment-Gateway](https://github.com/Henriettepedersen30/Stablecoin-Payment-Gateway) | near-duplicate, flat-stars |
| 7 | **cheat** (+trainer, rob, fling, table, robrun, 20 more) | 44 | 44 | 4.2k | 1.1k/d | 441/d | ▁▇█▁▂▂▄▂▂▁▁▁█▄ | 2026-11-26 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | near-duplicate, same-day, flat-stars |
| 8 | **utility** (+rely, loadout, maintain, protect) | 68 | 68 | 9.5k | 1.1k/d | 345/d | ▁▇█▁▃▁▂▁▂▁▂▂▂▂ | 2026-11-26 | [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) | flat-stars |
| 9 | **setup** (+travelers, failed, basic, otp, worldwide) | 40 | 40 | 4.9k | 795/d | 366/d | ▁▇█▁▂▁▁▁▂▁▁▂▃▂ | 2026-11-26 | [ichikuruma22-star/agent-hub](https://github.com/ichikuruma22-star/agent-hub) | flat-stars |
| 10 | **autofarm** (+pastebin, roblox, scripthub, on-screen, info) | 19 | 19 | 1.5k | 740/d | 493/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-08 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>larp</b>: 9 repos, 17.0k stars</summary>

- [larpcity/larp](https://github.com/larpcity/larp) 15.6k★ Mirror (read-only). LarpCity development moved to https://git.larpcity.xyz/larp…
- [larpcity/larpcity-neo](https://github.com/larpcity/larpcity-neo) 358★ LarpCity Neo: experimental C++ edition of LarpCity. NOT the regular release (th…
- [DelusionalWizard/Delusion](https://github.com/DelusionalWizard/Delusion) 353★ Delusion (formerly DelusionFix): a larp build and launcher tuned for 8 GB GPUs
- [VGLALALA/ReVictory-RDNA3](https://github.com/VGLALALA/ReVictory-RDNA3) 348★ Run the Xbox Series version of the game on Windows from your own copy, tuned fo…
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 170★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…

</details>

<details><summary><b>portable</b>: 59 repos, 9.9k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.6k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) 209★ Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM p…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 202★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…
- [Tracktercharge/RustyFiles-X](https://github.com/Tracktercharge/RustyFiles-X) 202★ Community fork of RustyFiles — a fast file manager for Windows and macOS that n…
- [Yottaflatrack/ExplorerPatcher](https://github.com/Yottaflatrack/ExplorerPatcher) 199★ Restores the Windows 10 taskbar, Start menu, Alt+Tab and File Explorer ribbon o…

</details>

<details><summary><b>hack</b>: 62 repos, 8.4k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 1.4k★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…
- [jalaazakh-hash/apexleg-menu-vederin](https://github.com/jalaazakh-hash/apexleg-menu-vederin) 174★ In-game guidance on tap—Vederin menus surface match intel and controls.

</details>

<details><summary><b>cve-2026-142748</b>: 5 repos, 698 stars</summary>

- [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) 243★ NemesIIS-CVE-2026-142748-Exploit
- [dinosn/CVE-2026-142748](https://github.com/dinosn/CVE-2026-142748) 177★ PoC for CVE-2026-142748 (NemesIIS): unauthenticated RCE in IIS + ASP.NET Framew…
- [cssxn/CVE-2026-142748](https://github.com/cssxn/CVE-2026-142748) 107★ 
- [ynsmroztas/IISniper](https://github.com/ynsmroztas/IISniper) 97★ IISniper - NemesIIS (CVE-2026-142748) Pre-Auth RCE for IIS + ASP.NET Framework
- [bdziyi/CVE-2026-142748](https://github.com/bdziyi/CVE-2026-142748) 74★ CVE-2026-142748 (NemesIIS) 单文件利用工具：35 条 WinSxS 载体路径、检测/命令执行/反弹 shell，仅标准库

</details>

<details><summary><b>victory</b>: 32 repos, 6.6k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.3k★ 
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 656★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 478★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 351★ GTA VI Mod Menu / Trainer for VIctory, foxhound & darner
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 324★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…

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
