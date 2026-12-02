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
_recent 3,662 repos  2026-11-18..2026-12-02  stars>=40 · baseline 4,419 repos  2026-09-19..2026-11-17  stars>=150 · generated 2026-12-02 02:40 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **victory** | 23 | 21 | 4.0k | 816/d | 630/d | ▁▁▁▁▁▁▁▃▃▇█▅▅█ | 2026-11-24 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 2 | **holdem** (+poker, texas, texas-holdem, poker-tools) | 8 | 8 | 1.9k | 495/d | 503/d | ▁▁▁▁▁▁▁▁▁▁▃█▆▁ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 3 | **modular** | 17 | 17 | 2.7k | 460/d | 273/d | ▁▁▁▁▁▁▁▁▁▇█▃▄▂ | 2026-11-22 | [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) |
| 4 | **macro** (+loot-filter) | 10 | 10 | 1.4k | 243/d | 128/d | ▁▁▁▁▁▁▁▁▂▇█▁▆▁ | 2026-11-18 | [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) |
| 5 | **streamlined** | 8 | 8 | 1.1k | 181/d | 0/d | ▁▂▁▁▁▁▁▁▁▇█▁▁▁ | 2026-11-18 | [siceloheaven-bit/mintmousse-console](https://github.com/siceloheaven-bit/mintmousse-console) |
| 6 | **modders** | 6 | 6 | 1.1k | 179/d | 78/d | ▁▁▁▁▁▁▁▁▁▇█▂▂▂ | 2026-11-25 | [patelnoor8615/unreal-editor-fortnite](https://github.com/patelnoor8615/unreal-editor-fortnite) |
| 7 | **tesla** | 7 | 7 | 812 | 108/d | 78/d | ▁▁▂▅▂█▆▄▃▃▄▃▇▄ | 2026-11-19 | [nbald/volta-forever](https://github.com/nbald/volta-forever) |
| 8 | **whatsapp-web** | 5 | 5 | 407 | 46/d | 16/d | ▁▂▂▅▂▂█▆▆▆▇▃▂▃ | 2026-11-19 | [Shirtep/WA-audio-stickers](https://github.com/Shirtep/WA-audio-stickers) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **portable** (+solana-trading-bot, x64, portable-app, sniper, windows-x64, 54 more) | 579 | 577 | 118.9k | 55.7k/d | 38.9k/d | ▁▁▁▁▁▁▁▁▁▁▁█▃▁ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) | near-duplicate, flat-stars, same-day |
| 2 | **roblox-script** (+roblox-scripts, autofarm, pastebin, scripthub, keyless, 21 more) | 297 | 297 | 57.4k | 27.8k/d | 19.0k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-11-26 | [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | same-day, flat-stars |
| 3 | **aimbot** (+wallhack, mod-menu, external-cheat, hack, cheats, 30 more) | 348 | 348 | 63.6k | 26.1k/d | 19.8k/d | ▁▁▁▁▁▁▁▁▁▁▁█▂▁ | 2026-11-18 | [tantivyassembly/american-truck-simulator-companion-x64](https://github.com/tantivyassembly/american-truck-simulator-companion-x64) | near-duplicate, same-day, flat-stars |
| 4 | **software-engineering** (+setup, download, windows-10, windows-app, installer, 113 more) | 305 | 304 | 77.3k | 17.4k/d | 22.1k/d | ▁▁▁▁▁▁▁▁▁▁▄▇█▆ | 2026-11-18 | [wesmar/wsa-next](https://github.com/wesmar/wsa-next) | near-duplicate, same-day, flat-stars |
| 5 | **luau-executor** (+roblox-executor, executor, script-executor, solara) | 53 | 53 | 10.8k | 5.2k/d | 3.6k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-11-29 | [rickhayashi296/codex-executor-luau](https://github.com/rickhayashi296/codex-executor-luau) | same-day, flat-stars |
| 6 | **letting** (+shapes, producers, audiokit, encrypts, alliance, 16 more) | 66 | 65 | 17.1k | 4.2k/d | 5.0k/d | ▁▁▁▁▁▁▁▁▁▁▄██▆ | 2026-11-25 | [raymondsantoso77/atlas-vpn-premium](https://github.com/raymondsantoso77/atlas-vpn-premium) | same-day, flat-stars |
| 7 | **utility** (+desktop-utility, desktop-package, lag, keyshot, desktop-etcher, 8 more) | 74 | 74 | 10.7k | 1.8k/d | 1.2k/d | ▁▂▁▁▁▁▁▁▁▇█▅▄▂ | 2026-11-18 | [sergio-fisher/tana-desktop](https://github.com/sergio-fisher/tana-desktop) | flat-stars |
| 8 | **coregold** (+vcc, usdt, applepay, googlepay, billing, 15 more) | 110 | 102 | 9.5k | 1.2k/d | 880/d | ▁▂▂▁▂▅▅█▇▇▆▅▇▄ | 2026-11-18 | [bensafifatima57-svg/coregold-usdt-vcc-okx-binance-fiat-crypto-guide](https://github.com/bensafifatima57-svg/coregold-usdt-vcc-okx-binance-fiat-crypto-guide) | near-duplicate, flat-stars |
| 9 | **community-driven** | 24 | 24 | 3.8k | 653/d | 15/d | ▁▁▁▁▁▁▁▁▁▇█▁▁▁ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |
| 10 | **shape** (+modder) | 21 | 21 | 3.3k | 552/d | 310/d | ▁▂▁▁▁▁▁▁▁██▁▇▁ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>victory</b>: 23 repos, 4.0k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 974★ 
- [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified) 498★ An enhanced fork of VIctory, combining performance optimizations, improved NVID…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 412★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 384★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [Slaktarn700/SlaktarnVI](https://github.com/Slaktarn700/SlaktarnVI) 283★ Linux + AMD Radeon only. Valhalla, by Slaktarn: an Xbox Series compatibility la…

</details>

<details><summary><b>holdem</b>: 8 repos, 1.9k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 349★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 277★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 271★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 257★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 229★ AI poker coach that reads your hand histories: why you lose from the small blin…

</details>

<details><summary><b>modular</b>: 17 repos, 2.7k stars</summary>

- [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) 263★ Arturia Synthi V: modular EMS synth emulation plugin for Windows 10/11, with pi…
- [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) 250★ Native Instruments Reaktor 6 Blocks: modular synthesis rack environment for Win…
- [ryslavy/matcher](https://github.com/ryslavy/matcher) 182★ Liquid Glass Android TV / Google TV launcher, 8 localized modular add-ons, seas…
- [azzeddinemaadane3-eng/after-effects-nodemar-motion-design](https://github.com/azzeddinemaadane3-eng/after-effects-nodemar-motion-design) 175★ Build modular motion design workflows in After Effects with structured node-bas…
- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 168★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…

</details>

<details><summary><b>macro</b>: 10 repos, 1.4k stars</summary>

- [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) 177★ Auto flask and dodge roll support for Path of Exile 2 combat.
- [kuangyu064-cmyk/path-of-exile-2-map-reveal-zoom-out-kadalor](https://github.com/kuangyu064-cmyk/path-of-exile-2-map-reveal-zoom-out-kadalor) 174★ Track reveals and zoom out further in Path Of Exile 2 with Kadalor.
- [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) 164★ FxDeck FiveM Controls - Your Pocket for FiveM and RedM
- [choclito007/omniclicker](https://github.com/choclito007/omniclicker) 164★ OmniClicker: X11 and Wayland autoclicker for Linux, native input synthesis
- [iharsh01/anime-adventures-helper](https://github.com/iharsh01/anime-adventures-helper) 163★ Anime Adventures Helper: Auto Farm, Banner Sniper, ESP and More for Windows

</details>

<details><summary><b>streamlined</b>: 8 repos, 1.1k stars</summary>

- [siceloheaven-bit/mintmousse-console](https://github.com/siceloheaven-bit/mintmousse-console) 165★ MintMousse Console: A polished web console for streamlined project contribution.
- [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) 164★ Community-friendly TikTok Reporting Bot for streamlined appeals and violation r…
- [starxz-commit/easywinget-web-gui](https://github.com/starxz-commit/easywinget-web-gui) 164★ EasyWinget Web GUI: Streamlined Software Management for Windows Package Manager
- [RYukiii/appointease-appointment-system](https://github.com/RYukiii/appointease-appointment-system) 162★ Appointease Appointment System: Streamlined Booking Platform with Admin Dashboa…
- [kamalnandana/viruagent-automation-cli](https://github.com/kamalnandana/viruagent-automation-cli) 162★ ViruAgent Automation CLI: AI agent-powered command-line system for streamlined …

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
