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
_recent 3,572 repos  2026-12-16..2026-12-30  stars>=40 · baseline 5,391 repos  2026-10-17..2026-12-15  stars>=150 · generated 2026-12-30 14:24 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **blood** (+blood-lang, systems-programming, lang) | 63 | 57 | 23.6k | 5.9k/d | 4.2k/d | ▁▁▁▁▁▁▁▂▃▅█▆▇▇ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 2 | **developers** (+suites) | 64 | 63 | 26.9k | 3.9k/d | 2.4k/d | ▁▁▁▁▁▂▄▇█▄▇▃▅▅ | 2026-12-17 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 3 | **rattle** | 16 | 13 | 44.1k | 3.5k/d | 639/d | ▁▁█▇▅▃▂▂▂▁▁▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **voice-control** | 21 | 21 | 11.4k | 1.2k/d | 971/d | ▁▂▃▃▂▄▄█▃▃▂▄▅▃ | 2026-12-16 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) |
| 5 | **detects** | 5 | 4 | 1.8k | 922/d | 573/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-27 | [farrashaykar/not-just-x](https://github.com/farrashaykar/not-just-x) |
| 6 | **scans** | 13 | 13 | 2.9k | 690/d | 462/d | ▁▁▃▁▁▁▁▂▂█▂▄▇▅ | 2026-12-18 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 7 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-pc-port-windows, gta6-console-emulator, gta6-version-pc, 2 more) | 11 | 11 | 2.4k | 614/d | 221/d | ▁▁▁▁▁▂▁▁▁▁█▂▂▃ | 2026-12-21 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |
| 8 | **enemies** (+walls, plots) | 17 | 17 | 3.6k | 512/d | 0/d | ▁▁▄▁▁▁▁▁▁▁█▁▁▁ | 2026-12-18 | [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) |
| 9 | **applies** (+ease, fps-booster) | 13 | 13 | 3.3k | 473/d | 169/d | ▁▁▁▁▁▁▂▇▆▆█▂▃▃ | 2026-12-17 | [justinc3193/universal-audio-ssl-g-bus-compressor](https://github.com/justinc3193/universal-audio-ssl-g-bus-compressor) |
| 10 | **individual** | 6 | 6 | 4.0k | 373/d | 169/d | ▁▁▂█▄▂▂▂▃▂▂▁▂▂ | 2026-12-16 | [emberian/swarmholler](https://github.com/emberian/swarmholler) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, universal-recipe, cons, pros, 52 more) | 145 | 145 | 52.9k | 8.0k/d | 4.4k/d | ▁▁▁▁▁▁▁▇█▄▇▂▅▄ | 2026-12-22 | [Code-smalL-red/universal-audio-emt-140-plate-reverb](https://github.com/Code-smalL-red/universal-audio-emt-140-plate-reverb) | flat-stars |
| 2 | **system-utility** (+partition, restores, desktop-app, partitions, disk-management, 25 more) | 82 | 82 | 9.0k | 2.9k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▇ | 2026-12-25 | [Aldo0704/aomei-partition-pro](https://github.com/Aldo0704/aomei-partition-pro) | same-day, flat-stars |
| 3 | **decentralized-applications** (+smart-contracts, wuthering-waves, epaper, cryptography, wuthering, 20 more) | 33 | 33 | 17.9k | 2.2k/d | 1.0k/d | ▁▁▁▁▁▁▁▇█▄▇▂▃▃ | 2026-12-22 | [farai64/waves-primary-source-expander](https://github.com/farai64/waves-primary-source-expander) | same-day, flat-stars |
| 4 | **users** (+apowersoft, permanent, regions) | 64 | 64 | 7.6k | 2.2k/d | 1.7k/d | ▁▁▁▁▁▁▁▂▂▁▂▂█▇ | 2026-12-16 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 5 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, setup-arturia-v-collection, 15 more) | 31 | 31 | 16.8k | 2.1k/d | 964/d | ▁▁▁▁▁▁▁▇█▄█▂▃▃ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 6 | **audio-effects** (+loc, devil, soundtoys, alterboy, primaltap, 22 more) | 24 | 24 | 10.2k | 1.3k/d | 530/d | ▁▁▁▁▁▁▁▇█▇▇▂▃▃ | 2026-12-22 | [RAQUELDESAI/soundtoys-5](https://github.com/RAQUELDESAI/soundtoys-5) | same-day, flat-stars |
| 7 | **graphic-design** (+graphic, corel, photo-editing, image-editing, photographers) | 32 | 32 | 3.5k | 1.2k/d | 953/d | ▁▁▁▁▁▁▁▁▁▁▁▂█▇ | 2026-12-27 | [Netsnow40/image-line-sytrus-full](https://github.com/Netsnow40/image-line-sytrus-full) | same-day, flat-stars |
| 8 | **cheats** (+spawn) | 28 | 28 | 7.0k | 1.2k/d | 20/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▁ | 2026-12-18 | [getawte/phantom-blade-zero-resp-enhancement](https://github.com/getawte/phantom-blade-zero-resp-enhancement) | same-day, flat-stars |
| 9 | **weiss** (+softube-weiss-maximizer, maximizer, setup-softube-complete, reverb, softube-plugins, 14 more) | 17 | 17 | 9.2k | 1.2k/d | 557/d | ▁▁▁▁▁▁▁▇█▄▇▂▃▃ | 2026-12-22 | [Marie4403/softube-tape-echoes](https://github.com/Marie4403/softube-tape-echoes) | same-day |
| 10 | **converts** (+compresses, signs, merging) | 27 | 27 | 3.0k | 920/d | 719/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▇ | 2026-12-19 | [BAAI-Brain-Inspired-Group/braintoken](https://github.com/BAAI-Brain-Inspired-Group/braintoken) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>blood</b>: 63 repos, 23.6k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 7.4k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 5.3k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) 746★ A native keyboard launcher for macOS, Windows, and Linux, written in Blood.
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 636★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 492★ A deterministic rendering engine in Rust, with WebKit views and hardware media …

</details>

<details><summary><b>developers</b>: 64 repos, 26.9k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 6.5k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 556★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Moreiramarilyn/cursor-rules](https://github.com/Moreiramarilyn/cursor-rules) 555★ For developers using AI coding agents, Cursor Rules is the rules file collectio…
- [nowakandres/pieces-for-developers](https://github.com/nowakandres/pieces-for-developers) 552★ Pieces For Developers; AI productivity companion for the Windows desktop; on-de…
- [obinnaalmeida/fly-machines](https://github.com/obinnaalmeida/fly-machines) 552★ For developers running app backends close to users, Fly Machines launches and s…

</details>

<details><summary><b>rattle</b>: 16 repos, 44.1k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.5k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 5.1k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 601★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 402★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>voice-control</b>: 21 repos, 11.4k stars</summary>

- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.4k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.6k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.4k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [AliSharjeell/BUADive](https://github.com/AliSharjeell/BUADive) 1.2k★ Ultra Fast Computer Use Agent Built in Rust. Speak while it works. Change your …
- [sherwinvishesh/bungee](https://github.com/sherwinvishesh/bungee) 853★ The open-source desktop agent you can rewind. Say the job, watch it done in you…

</details>

<details><summary><b>detects</b>: 5 repos, 1.8k stars</summary>

- [farrashaykar/not-just-x](https://github.com/farrashaykar/not-just-x) 663★ Anti-slop and humanizer skill for every medium, in English, Indonesian and Mand…
- [elsyegvirre/Clipboard-crypto-guard](https://github.com/elsyegvirre/Clipboard-crypto-guard) 517★ Real-time Windows clipboard security monitor that detects and blocks crypto-cli…
- [elsyegvirre/Priv-esc-auditor](https://github.com/elsyegvirre/Priv-esc-auditor) 510★ Windows local privilege escalation (LPE) auditor and auto-remediator that detec…
- [karimrocha456/dr-web-katana](https://github.com/karimrocha456/dr-web-katana) 105★ Detects and blocks malicious files and URLs in real time on Windows endpoints u…
- [commonLuke/slop-detector](https://github.com/commonLuke/slop-detector) 42★ The code from my video where I try to build an AI that detects AI images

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
