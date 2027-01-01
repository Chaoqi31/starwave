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
_recent 3,795 repos  2026-12-18..2027-01-01  stars>=40 · baseline 5,390 repos  2026-10-19..2026-12-17  stars>=150 · generated 2027-01-01 15:00 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **blood** (+blood-lang, lang, blood-language, firecracker) | 106 | 92 | 35.8k | 7.3k/d | 4.9k/d | ▁▁▁▁▁▂▂▅█▆▆▇▇█ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 2 | **developers** (+pipelines) | 67 | 65 | 33.4k | 3.9k/d | 3.0k/d | ▁▁▁▂▄▇█▄▇▃▅▅▆▄ | 2026-12-18 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 3 | **mitnc** | 5 | 5 | 27.1k | 2.1k/d | 292/d | ▁▄█▄▂▂▁▁▁▁▁▁▁▁ | 2026-12-19 | [the-shop/mitnc](https://github.com/the-shop/mitnc) |
| 4 | **scans** (+recovering, data-recovery-software, file-recovery-tool, recovering-data, file-recovery) | 15 | 15 | 4.0k | 758/d | 377/d | ▂▁▁▁▁▂▂█▃▄▇▅▄▃ | 2026-12-18 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 5 | **rattle** (+signup) | 13 | 10 | 9.5k | 707/d | 341/d | ▁█▇▄▃▃▃▃▂▂▂▂▂▂ | 2026-12-18 | [Bndrwe/bob](https://github.com/Bndrwe/bob) |
| 6 | **how-to-install-rx** (+stem, izotope-windows, stem-separation, izotope-rx-pc, izotope-desktop, 7 more) | 8 | 8 | 5.2k | 523/d | 366/d | ▁▁▁▁▁▆█▄▇▂▃▃▄▃ | 2026-12-22 | [obinna-studio93/izotope-nectar-3](https://github.com/obinna-studio93/izotope-nectar-3) |
| 7 | **extract** (+audio-extraction, audio-extractor, extract-audio-from-video, video-audio-extractor, extract-and-run, 23 more) | 36 | 26 | 3.2k | 483/d | 195/d | ▁▁▁▅▁▅█▄▁▁▃▃▃▂ | 2026-12-20 | [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) |
| 8 | **applies** (+fps-booster, ease, stutters) | 13 | 13 | 4.0k | 462/d | 287/d | ▁▁▁▁▂▇▆▆█▂▃▃▄▃ | 2026-12-22 | [patel-oksana-7/audio-ease-altiverb-7](https://github.com/patel-oksana-7/audio-ease-altiverb-7) |
| 9 | **plaidbox** | 5 | 4 | 789 | 402/d | 164/d | ▁▁▁▁▁▁▂▂▂▂▁▁▅█ | 2026-12-20 | [jiahao2333/PlaidBox](https://github.com/jiahao2333/PlaidBox) |
| 10 | **certificate** (+ssl, lexicon) | 8 | 8 | 2.6k | 368/d | 227/d | ▁▁▁▁▂▇█▄▇▂▄▃▆▃ | 2026-12-21 | [good-site97/lexicon-224](https://github.com/good-site97/lexicon-224) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, cons, pros, universal-recipe, 50 more) | 146 | 146 | 68.7k | 8.1k/d | 6.6k/d | ▁▁▁▁▁▇█▄▇▂▄▄▆▄ | 2026-12-22 | [mergeshellmoon/fabfilter-simplon](https://github.com/mergeshellmoon/fabfilter-simplon) | same-day, flat-stars |
| 2 | **system-utility** (+restores, partition, desktop-app, windows-11, data-recovery, 18 more) | 88 | 88 | 18.4k | 3.6k/d | 3.8k/d | ▁▁▁▁▁▁▁▂▁▂▆▆█▆ | 2026-12-25 | [richardnet49/pcmark-10-professional-edition](https://github.com/richardnet49/pcmark-10-professional-edition) | same-day, flat-stars |
| 3 | **users** (+apowersoft, protecting) | 73 | 73 | 15.3k | 3.0k/d | 3.0k/d | ▁▁▁▁▁▂▁▁▁▂▆▆█▆ | 2026-12-19 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 4 | **decentralized-applications** (+smart-contracts, wuthering-waves, epaper, cryptography, wuthering, 13 more) | 36 | 36 | 23.3k | 2.3k/d | 1.7k/d | ▁▁▁▁▁▇█▄▇▂▃▃▄▃ | 2026-12-22 | [choprashashank05/waves-tune](https://github.com/choprashashank05/waves-tune) | same-day, flat-stars |
| 5 | **january** (+keyless, roblox-executor, roblox-scripts, script-hub, executor, 23 more) | 65 | 65 | 4.9k | 2.1k/d | 724/d | ▁▁▁▁▁▁▁▁▂▅▁▄█▂ | 2026-12-20 | [windeconomicsouk/solara-executor](https://github.com/windeconomicsouk/solara-executor) | same-day, flat-stars |
| 6 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, arturia-pigments-windows-installation, 14 more) | 31 | 31 | 20.1k | 2.0k/d | 1.4k/d | ▁▁▁▁▁▇█▄█▂▃▃▄▃ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 7 | **graphic-design** (+corel, graphic, photo-editing, image-editing, photographers) | 32 | 32 | 6.9k | 1.4k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▂▆▆█▆ | 2026-12-27 | [Heathkum/tvpaint-animation-11-pro](https://github.com/Heathkum/tvpaint-animation-11-pro) | same-day, flat-stars |
| 8 | **audio-effects** (+loc, devil, soundtoys, alterboy, primaltap, 22 more) | 24 | 24 | 11.9k | 1.2k/d | 804/d | ▁▁▁▁▁▇█▆▇▂▃▃▄▃ | 2026-12-22 | [evwalker3/soundtoys-devil-loc](https://github.com/evwalker3/soundtoys-devil-loc) | same-day, flat-stars |
| 9 | **networking** | 23 | 23 | 5.3k | 1.2k/d | 939/d | ▁▁▁▁▁▁▁▁▂▅▆▅█▅ | 2026-12-20 | [devzeroo/PacketTriage](https://github.com/devzeroo/PacketTriage) | same-day |
| 10 | **converts** (+compresses, signs) | 28 | 28 | 5.7k | 1.1k/d | 1.1k/d | ▁▁▁▁▁▁▁▂▁▂▆▆█▆ | 2026-12-19 | [danielalab06/macpaw-gemini-2](https://github.com/danielalab06/macpaw-gemini-2) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>blood</b>: 106 repos, 35.8k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 8.8k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 6.2k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [anomalyco/bleed](https://github.com/anomalyco/bleed) 1.7k★ A design tool in your browser. Layout, photo editing, live shaders, and code on…
- [anomalyco/switchblade](https://github.com/anomalyco/switchblade) 1.3k★ A native keyboard launcher for macOS, Windows, and Linux, written in Blood.
- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) 984★ Ultra-fast, memory-safe AnyDesk/RustDesk reimagined in Blood: 1.2 MB single bin…

</details>

<details><summary><b>developers</b>: 67 repos, 33.4k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 7.0k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 664★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Moreiramarilyn/cursor-rules](https://github.com/Moreiramarilyn/cursor-rules) 656★ For developers using AI coding agents, Cursor Rules is the rules file collectio…
- [Loric56/relab-lx480-complete](https://github.com/Loric56/relab-lx480-complete) 655★ Relab Lx480 Complete is a reverb plugin that emulates the Lexicon 480L hardware…
- [obinnaalmeida/fly-machines](https://github.com/obinnaalmeida/fly-machines) 655★ For developers running app backends close to users, Fly Machines launches and s…

</details>

<details><summary><b>mitnc</b>: 5 repos, 27.1k stars</summary>

- [the-shop/mitnc](https://github.com/the-shop/mitnc) 26.8k★ MIT + No Capture License (MITNC-1.1): MIT-style permissive license excluding Co…
- [wangshihao0726-lang/bmw-cic-sport-data](https://github.com/wangshihao0726-lang/bmw-cic-sport-data) 114★ Universal for BMW E & F-Series CIC (E/F底盘通用) — Strictly read-only native live t…
- [CodingLikeCoking/MIT-No-Proprietary-AI](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI) 92★ MIT + NO PROPRIETARY AI License (MIT-NPAI-1.0). MIT-style terms that exclude Cl…
- [aigogogo123/opd2515-ipados27-flasher](https://github.com/aigogogo123/opd2515-ipados27-flasher) 87★ OPPO Pad Mini (OPD2515) 无损双系统刷 iPadOS 27 刷机工具与 Agent Skill（支持 Android 16 ↔ iPad…
- [manuelpaulo/awesome-mitnc](https://github.com/manuelpaulo/awesome-mitnc) 67★ 2,750 projects adopting MITNC (MIT + No Capture 1.1 + original 1.0) — 83 confir…

</details>

<details><summary><b>scans</b>: 15 repos, 4.0k stars</summary>

- [EddizEge/nobody](https://github.com/EddizEge/nobody) 1.3k★ A man who does not exist, drawn live in your browser. Pull his cheek, splash hi…
- [ChaoKapoor750/giskard-ai](https://github.com/ChaoKapoor750/giskard-ai) 644★ Giskard AI is a testing platform that scans machine learning models for bias, p…
- [resarytrew/bookworm](https://github.com/resarytrew/bookworm) 280★ Bookworm is a privacy-first, offline-first 3D reader for PDF/EPUB/FB2/TXT/CBZ w…
- [goelvictoria5002/vispel-duplicate-finder-pro](https://github.com/goelvictoria5002/vispel-duplicate-finder-pro) 212★ Vispel Duplicate Finder Pro; duplicate file detection utility for the Windows d…
- [Cachebignet8552/eset-nod32-antivirus-18](https://github.com/Cachebignet8552/eset-nod32-antivirus-18) 209★ Scans files, memory, and network traffic in real time with signature and behavi…

</details>

<details><summary><b>rattle</b>: 13 repos, 9.5k stars</summary>

- [Bndrwe/bob](https://github.com/Bndrwe/bob) 5.6k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.9k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 406★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [ShuaixinHuang/sculta-rattle](https://github.com/ShuaixinHuang/sculta-rattle) 368★ Sculta is an open-source 3D modeling engine built with Rattle. AI assistants us…
- [codejunkie99/rattlecraft](https://github.com/codejunkie99/rattlecraft) 337★ RattleCraft — layered photo editor with pure Anthropic Rattle core, AnTT formal…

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
