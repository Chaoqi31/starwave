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
_recent 3,270 repos  2026-11-19..2026-12-03  stars>=40 · baseline 4,435 repos  2026-09-20..2026-11-18  stars>=150 · generated 2026-12-03 07:29 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **gdk** (+xbox-series, d3d12, rdna2) | 11 | 11 | 15.6k | 1.6k/d | 1.4k/d | ▁▁▁▁█▆▂▃▂▂▂▄▃▃ | 2026-11-20 | [xcl-dev/xcl](https://github.com/xcl-dev/xcl) |
| 2 | **shape** (+save-editor) | 19 | 19 | 3.5k | 594/d | 450/d | ▁▁▁▁▁▁▁▁▇█▂█▃▂ | 2026-11-19 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 3 | **modular** | 13 | 13 | 2.2k | 504/d | 239/d | ▁▁▁▁▁▁▁▁▇█▃▄▂▄ | 2026-11-22 | [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) |
| 4 | **holdem** (+poker, texas, texas-holdem, poker-tools) | 8 | 8 | 1.9k | 384/d | 224/d | ▁▁▁▁▁▁▁▁▁▃█▆▁▁ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 5 | **rob** | 10 | 10 | 797 | 276/d | 176/d | ▁▁▄▁▅▁▂▁▁▁▁██▄ | 2026-11-21 | [Jaikrishna-2309/rob-run-aim](https://github.com/Jaikrishna-2309/rob-run-aim) |
| 6 | **cam** | 8 | 8 | 1.6k | 268/d | 393/d | ▁▁▁▁▁▁▁▁▁▂▃█▃▂ | 2026-11-22 | [simsek-linda/powermill-autodesk](https://github.com/simsek-linda/powermill-autodesk) |
| 7 | **executor** | 9 | 9 | 1.1k | 227/d | 100/d | ▁▁▁▁▁▁▁▁▃▅█▄▂▂ | 2026-11-24 | [Blackfrost-AI/Ablagent](https://github.com/Blackfrost-AI/Ablagent) |
| 8 | **acp** | 8 | 8 | 1.3k | 219/d | 79/d | ▁▁█▆▄▃▄▂▄▅▃▂▃▅ | 2026-11-19 | [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |
| 9 | **dsp** | 5 | 5 | 1.2k | 202/d | 217/d | ▁▁▁▁▁▁▁▁▃▆███▅ | 2026-11-24 | [rain-loud-1985/izotope-iris-2](https://github.com/rain-loud-1985/izotope-iris-2) |
| 10 | **macro** | 9 | 9 | 1.2k | 173/d | 77/d | ▁▁▁▁▁▁▁▁▇█▁▄▁▂ | 2026-11-20 | [cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar](https://github.com/cheongkahwai663-boop/path-of-exile-2-auto-flask-dodge-roll-ramar) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **activator** (+crack, setup, download, portable, x64, 50 more) | 331 | 329 | 50.5k | 11.9k/d | 8.8k/d | ▁▁▁▁▁▁▁▁▁▂█▆▄▃ | 2026-11-20 | [syncproxybyte/crystaldiskinfo-pro](https://github.com/syncproxybyte/crystaldiskinfo-pro) | flat-stars |
| 2 | **software-engineering** (+windows-app, windows-10, installer, utilities, windows-11, 24 more) | 140 | 139 | 44.7k | 7.9k/d | 9.8k/d | ▁▁▁▁▁▁▁▁▁▄▇██▅ | 2026-11-23 | [Buggo404/RID-Uninstaller](https://github.com/Buggo404/RID-Uninstaller) | near-duplicate, flat-stars |
| 3 | **aimbot** (+wallhack, hack, cheat, cheats, trainer, 25 more) | 198 | 198 | 17.1k | 4.6k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▂▂█▃▁▂ | 2026-11-20 | [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) | near-duplicate, flat-stars |
| 4 | **letting** (+mixes, shapes, producers, vocals, audiokit, 25 more) | 67 | 66 | 21.9k | 4.3k/d | 4.8k/d | ▁▁▁▁▁▁▁▁▁▄███▅ | 2026-11-25 | [rogersgalih80/plugin-boutique-carbon-electra](https://github.com/rogersgalih80/plugin-boutique-carbon-electra) | same-day, flat-stars |
| 5 | **autofarm** (+roblox-script, pastebin, roblox-scripts, keyless, scripthub, 9 more) | 124 | 124 | 9.4k | 3.0k/d | 74/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-11-20 | [Nishasree123/rbxsig-php-library](https://github.com/Nishasree123/rbxsig-php-library) | same-day, flat-stars |
| 6 | **rpocket** (+streamline, telegrambot, rpg, fling, boost, 1 more) | 124 | 124 | 5.2k | 2.5k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-20 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | near-duplicate, same-day, flat-stars |
| 7 | **utility** (+desktop-utility, desktop-package, windows-tools, deadlock, related, 1 more) | 67 | 67 | 9.0k | 2.0k/d | 736/d | ▁▁▁▁▁▁▁▁▇█▄▃▂▄ | 2026-11-19 | [WestNode99/pentax-digital-camera-utility-5](https://github.com/WestNode99/pentax-digital-camera-utility-5) | flat-stars |
| 8 | **performance-tuning** (+directx-11, multithreading, configuration, directx-12, cmake, 7 more) | 35 | 35 | 4.7k | 1.9k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▄ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, same-day, flat-stars |
| 9 | **coregold** (+vcc, usdt, applepay, november, googlepay, 15 more) | 112 | 104 | 10.9k | 1.3k/d | 1.1k/d | ▂▂▁▂▅▅█▇▇█▆█▇▆ | 2026-11-19 | [Henriettepedersen30/Stablecoin-Payment-Gateway](https://github.com/Henriettepedersen30/Stablecoin-Payment-Gateway) | near-duplicate, flat-stars |
| 10 | **desktop-ai** (+hyper, desktop-apps, serum, desktop-files, desktop-hyper, 13 more) | 20 | 20 | 6.3k | 1.1k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▄███▅ | 2026-11-25 | [script-lab-true-35/bruno-desktop-pro](https://github.com/script-lab-true-35/bruno-desktop-pro) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>gdk</b>: 11 repos, 15.6k stars</summary>

- [xcl-dev/xcl](https://github.com/xcl-dev/xcl) 9.1k★ Xbox Series compatibility layer for Windows - runs console game code natively, …
- [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) 3.3k★ A compatibility layer that runs Xbox Series (GDK) executables on Windows: conso…
- [zortos293/XSEmu](https://github.com/zortos293/XSEmu) 1.6k★ Experimental Xbox Series X\|S (GDK) title runner for Windows, built on the XCL t…
- [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) 861★ A modern Windows launcher that automatically sets up, updates, builds, and laun…
- [PlutonusDev/OpenEra](https://github.com/PlutonusDev/OpenEra) 235★ An open-source compatibility layer and runtime environment for running Xbox One…

</details>

<details><summary><b>shape</b>: 19 repos, 3.5k stars</summary>

- [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) 332★ An offline sound studio for coding agents. Shape a single keypress or layer a c…
- [Sazheng70/izotope-tonal-balance](https://github.com/Sazheng70/izotope-tonal-balance) 331★ Izotope Tonal Balance for Windows 10/11. Analyzes your mix against genre refere…
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) 225★ A local-first family portal and 1920x1080 kitchen wall dashboard you can run an…
- [Sleiman-Eid/ralor-dlss5-enhancer](https://github.com/Sleiman-Eid/ralor-dlss5-enhancer) 177★ Tune your visual pipeline, swap presets, and shape the look you want.
- [Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven](https://github.com/Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven) 177★ Shape Slay The Spire 2 runs with a modder-first loader console built by Faleven.

</details>

<details><summary><b>modular</b>: 13 repos, 2.2k stars</summary>

- [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) 319★ Native Instruments Reaktor 6 Blocks: modular synthesis rack environment for Win…
- [PrivateInverter/ComfyUI](https://github.com/PrivateInverter/ComfyUI) 215★ Node-based GUI, API and backend for diffusion models. Build image, video and au…
- [ryslavy/matcher](https://github.com/ryslavy/matcher) 211★ Liquid Glass Android TV / Google TV launcher, 8 localized modular add-ons, seas…
- [azzeddinemaadane3-eng/after-effects-nodemar-motion-design](https://github.com/azzeddinemaadane3-eng/after-effects-nodemar-motion-design) 175★ Build modular motion design workflows in After Effects with structured node-bas…
- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 168★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…

</details>

<details><summary><b>holdem</b>: 8 repos, 1.9k stars</summary>

- [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) 363★ Velvet Hold'em — Self-hosted 3D multiplayer Texas Hold'em club with CPU-only GT…
- [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) 275★ Free poker tracker: winnings graph with all-in EV, bb/100 by stake and position…
- [CyanMillerSaw/poker-pushfold](https://github.com/CyanMillerSaw/poker-pushfold) 269★ Free push/fold calculator for tournaments: pick your position, stack in big bli…
- [PierSocialAwaken/poker-rangedrill](https://github.com/PierSocialAwaken/poker-rangedrill) 255★ Free preflop trainer: quiz spots from opens to 3-bets, answer shove fold or cal…
- [Clasponpierce/pokerwise-ai-trainer](https://github.com/Clasponpierce/pokerwise-ai-trainer) 227★ AI poker coach that reads your hand histories: why you lose from the small blin…

</details>

<details><summary><b>rob</b>: 10 repos, 797 stars</summary>

- [Jaikrishna-2309/rob-run-aim](https://github.com/Jaikrishna-2309/rob-run-aim) 173★ In-game aim and run aids with clear on-screen cues.
- [terry-holmes71/devlabs](https://github.com/terry-holmes71/devlabs) 128★ 
- [basintypespot/rob-run-cheat](https://github.com/basintypespot/rob-run-cheat) 93★ rob run cheat 2026
- [basil2471/Rob-Run-Cheats](https://github.com/basil2471/Rob-Run-Cheats) 84★ Rob Run Cheats — Windows 10 / 11 (x64) standalone package and configuration wor…
- [codytony/Rob-Run-Cheat-2026-December](https://github.com/codytony/Rob-Run-Cheat-2026-December) 74★ The Latest Rob Run Cheat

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
| `--from <file>` | | read a saved capture or snapshot (`.json` or `.json.gz`) instead of searching GitHub; missing star history may still be fetched |
| `--save <file>` | | write the raw capture |
| `--no-history` | | skip star history (about 500 requests) |
| `--no-cache`, `--no-color` | | ignore the cache, plain output |

To replay saved data without a GitHub token or API requests, combine `--from` with `--no-history`:

```bash
npx github:Chaoqi31/starwave --from data/2026-09-30.json.gz --no-history --md
```

`--from` skips repository searches. By default, if a token is available, starwave still fetches missing star history for waves without `daily`. `--no-history` skips that enrichment and preserves any history already stored in the snapshot. A raw capture contains no star history, so its offline output has no 3-day rate or 14-day chart.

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
