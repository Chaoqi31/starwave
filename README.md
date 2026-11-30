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
_recent 3,338 repos  2026-11-16..2026-11-30  stars>=40 · baseline 4,421 repos  2026-09-17..2026-11-15  stars>=150 · generated 2026-11-30 19:18 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **desktop-application** (+windows-application) | 9 | 9 | 8.4k | 4.0k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▁█▄▃ | 2026-11-26 | [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) |
| 2 | **scripting** | 11 | 11 | 3.4k | 2.6k/d | 645/d | ▁▁▁▁▁▁▁▁▁▁▁▂▃█ | 2026-11-25 | [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) |
| 3 | **game-tools** | 6 | 6 | 3.2k | 2.6k/d | 643/d | ▁▁▁▁▁▁▁▁▁▁▁▃▃█ | 2026-11-27 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) |
| 4 | **c-plus-plus** | 5 | 5 | 3.7k | 2.5k/d | 863/d | ▁▁▁▁▁▁▁▁▁▁▁▇▅█ | 2026-11-27 | [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) |
| 5 | **holdem** (+poker, texas, texas-holdem) | 5 | 5 | 1.3k | 935/d | 177/d | ▁▁▁▁▁▁▂▂▂▁▂▂▂█ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 6 | **shape** (+modder) | 19 | 19 | 3.5k | 897/d | 863/d | ▁▁▁▂▁▁▁▁▁▁▁█▇▁ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 7 | **inspect** | 8 | 5 | 1.6k | 652/d | 179/d | ▁▁▁▃▅▃▃▃▄▃▆▅▄█ | 2026-11-18 | [hoangsvit/google-ai](https://github.com/hoangsvit/google-ai) |
| 8 | **riemann** (+alp, hypothesis) | 10 | 10 | 4.6k | 621/d | 299/d | ▁▁▁▁▆▄▄▃▃█▆▅▃▂ | 2026-11-20 | [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) |
| 9 | **streamlined** | 11 | 11 | 1.8k | 475/d | 495/d | ▁▁▁▂▁▁▁▁▁▁▁██▁ | 2026-11-17 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 10 | **macro** (+loot-filter) | 10 | 10 | 1.6k | 443/d | 391/d | ▁▁▁▁▁▁▁▁▁▁▁██▁ | 2026-11-18 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **roblox-script** (+autofarm, pastebin, script-gui, roblox-scripts, keyless, 21 more) | 326 | 326 | 74.4k | 73.7k/d | 24.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | near-duplicate, same-day, flat-stars |
| 2 | **activator** (+crack, x64, portable, patch, setup, 31 more) | 331 | 331 | 76.0k | 71.7k/d | 22.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [oatraven/pro-tools-audio-x64](https://github.com/oatraven/pro-tools-audio-x64) | same-day, flat-stars |
| 3 | **mod-menu** (+aimbot, external-cheat, wallhack, trainer, cheats, 18 more) | 205 | 205 | 44.4k | 41.4k/d | 14.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [tantivyassembly/american-truck-simulator-companion-x64](https://github.com/tantivyassembly/american-truck-simulator-companion-x64) | flat-stars |
| 4 | **windows-x64** (+fp8, webui, installer, cuda, stable-diffusion) | 70 | 70 | 17.3k | 17.3k/d | 5.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-29 | [Graysons504/liveportrait-webui](https://github.com/Graysons504/liveportrait-webui) | near-duplicate, same-day, flat-stars |
| 5 | **mev** (+crypto-bot, copy-trading, mev-bot, sniper-bot, sniper, 13 more) | 53 | 53 | 13.3k | 12.2k/d | 4.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [egretprairie62787/solana-bot-cli](https://github.com/egretprairie62787/solana-bot-cli) | same-day, flat-stars |
| 6 | **game-mods** (+mod-manager, modding, cplusplus, mods, game-development, 2 more) | 14 | 14 | 7.7k | 6.3k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▂▁▁▃▂█ | 2026-11-23 | [peak85-sketch/stardew-valley-mod-manager](https://github.com/peak85-sketch/stardew-valley-mod-manager) | same-day |
| 7 | **utility** (+desktop-utility, serum, desktop-package, keyshot, hyper, 23 more) | 86 | 86 | 17.5k | 5.0k/d | 3.9k/d | ▁▁▁▁▁▁▁▁▄▁▁██▅ | 2026-11-17 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) | flat-stars |
| 8 | **software-engineering** (+utilities, windows-10, windows-app, windows-11, compressor, 12 more) | 66 | 66 | 10.1k | 2.1k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▄█ | 2026-11-18 | [Buggo404/RID-Uninstaller](https://github.com/Buggo404/RID-Uninstaller) | same-day, flat-stars |
| 9 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 18 more) | 115 | 100 | 10.1k | 1.4k/d | 944/d | ▁▁▁▃▃▁▂▆▅█▇▆▅▄ | 2026-11-16 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |
| 10 | **community-driven** | 24 | 24 | 4.9k | 1.3k/d | 1.6k/d | ▁▁▁▁▁▁▁▁▁▁▁██▁ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>desktop-application</b>: 9 repos, 8.4k stars</summary>

- [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) 1.8k★ Fast, free Windows image viewer with photo browsing, editing, folder management…
- [nocta1554/windows-video-downloader-gui](https://github.com/nocta1554/windows-video-downloader-gui) 1.6k★ Free open-source Windows video downloader GUI for YouTube and 1,000+ websites, …
- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.5k★ Free open-source Windows laptop fan control software with custom cooling profil…
- [Ash793318/windows-hardware-monitor](https://github.com/Ash793318/windows-hardware-monitor) 1.4k★ Free open-source Windows hardware monitoring app for CPU, GPU, RAM, SSD tempera…
- [zephyr-85/windows-dlss-fsr-xess-manager](https://github.com/zephyr-85/windows-dlss-fsr-xess-manager) 481★ Free Windows GUI to download, manage, and swap NVIDIA DLSS, AMD FSR, and Intel …

</details>

<details><summary><b>scripting</b>: 11 repos, 3.4k stars</summary>

- [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) 495★ Free open-source DOOM engine port for Windows with OpenGL, Vulkan rendering, ad…
- [Wispbyte8777/unreal-engine-lua-modding-toolkit](https://github.com/Wispbyte8777/unreal-engine-lua-modding-toolkit) 488★ Free Windows Unreal Engine 4/5 mod loader, Lua scripting framework, SDK generat…
- [Ivory-73/cyberpunk-2077-modding-framework](https://github.com/Ivory-73/cyberpunk-2077-modding-framework) 471★ Free Cyberpunk 2077 modding framework for Windows with Lua scripting, developer…
- [ghost075364/luau-windows-runtime](https://github.com/ghost075364/luau-windows-runtime) 469★ Free standalone Luau runtime for Windows with async APIs, scripting tools, file…
- [Dev0518-eng/bee-swarm-macro-windows](https://github.com/Dev0518-eng/bee-swarm-macro-windows) 456★ Free open-source Bee Swarm Simulator macro for Windows with automated farming, …

</details>

<details><summary><b>game-tools</b>: 6 repos, 3.2k stars</summary>

- [dazacode/vilauncher](https://github.com/dazacode/vilauncher) 867★ VILauncher by the VIPortLive team: install, update and play community game proj…
- [loop474/league-of-legends-client-toolkit](https://github.com/loop474/league-of-legends-client-toolkit) 476★ Free open-source League of Legends client manager, LCU API toolkit, automation …
- [Ivory153/path-of-exile-build-planner](https://github.com/Ivory153/path-of-exile-build-planner) 469★ Free offline Path of Exile build planner for skill trees, character stats, DPS …
- [pixel-1396/oldschool-runescape-client](https://github.com/pixel-1396/oldschool-runescape-client) 465★ Free open-source Old School RuneScape client for Windows with plugins, game enh…
- [willow58-lab/path-of-exile-price-checker](https://github.com/willow58-lab/path-of-exile-price-checker) 465★ Free open-source Path of Exile trade tool for instant item price checking, mark…

</details>

<details><summary><b>c-plus-plus</b>: 5 repos, 3.7k stars</summary>

- [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) 1.8k★ Free open-source KVM software to share one keyboard and mouse across multiple W…
- [elkar84/openxcom-windows-strategy-game](https://github.com/elkar84/openxcom-windows-strategy-game) 511★ Free open-source X-COM UFO Defense and Terror from the Deep remake with turn-ba…
- [Moth34342/openjk-star-wars-jedi-engine](https://github.com/Moth34342/openjk-star-wars-jedi-engine) 480★ Open-source Star Wars Jedi Academy and Jedi Outcast game engine for Windows, Li…
- [pixel273594/dungeon-keeper-open-source-rts](https://github.com/pixel273594/dungeon-keeper-open-source-rts) 469★ Free open-source Dungeon Keeper remake and fan expansion with enhanced gameplay…
- [Dusk4906/heroes3-open-source-game-engine](https://github.com/Dusk4906/heroes3-open-source-game-engine) 454★ Free open-source Heroes of Might and Magic III game engine for Windows, Linux, …

</details>

<details><summary><b>holdem</b>: 5 repos, 1.3k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 320★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 273★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 266★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 247★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 233★ AI poker coach that reads your hand histories: why you lose from the small blin…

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
