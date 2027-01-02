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
_recent 3,313 repos  2026-12-19..2027-01-02  stars>=40 · baseline 5,383 repos  2026-10-20..2026-12-18  stars>=150 · generated 2027-01-02 13:47 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **developers** (+eclipse) | 53 | 52 | 32.8k | 3.4k/d | 3.1k/d | ▁▁▂▅▇█▄▇▃▅▄▆▄▇ | 2026-12-21 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 2 | **blood-lang** (+blood, lang, blood-language) | 33 | 29 | 9.7k | 2.2k/d | 1.8k/d | ▁▁▁▁▁▃▂▂▂▂▄▄▄█ | 2026-12-22 | [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) |
| 3 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-pc-port-windows, gta-6-pc-portable, gta-vi-for-pc, 3 more) | 11 | 11 | 2.5k | 1.2k/d | 302/d | ▁▁▁▁▁▁▁█▁▁▂▄▁▄ | 2026-12-22 | [RiteshwarDunzo/GTA-6-PC](https://github.com/RiteshwarDunzo/GTA-6-PC) |
| 4 | **scans** (+recovering, data-recovery-software, file-recovery-tool, recovering-data, partition-recovery, 1 more) | 13 | 13 | 3.8k | 648/d | 321/d | ▁▁▁▁▂▂█▃▄▆▅▄▃▄ | 2026-12-21 | [EddizEge/nobody](https://github.com/EddizEge/nobody) |
| 5 | **applies** (+ease) | 12 | 12 | 4.1k | 429/d | 340/d | ▁▁▁▂▇▆▅█▂▃▃▄▃▅ | 2026-12-22 | [patel-oksana-7/audio-ease-altiverb-7](https://github.com/patel-oksana-7/audio-ease-altiverb-7) |
| 6 | **ehancements** | 8 | 8 | 2.1k | 349/d | 457/d | ▁▁▁▁▁▁▁▁▂▅▄▆▅█ | 2026-12-27 | [Songalberto/simpleocr-pro](https://github.com/Songalberto/simpleocr-pro) |
| 7 | **opentype** | 11 | 11 | 2.5k | 337/d | 286/d | ▂▁▁▃█▄▃▂▂▅▅▆▄▆ | 2026-12-19 | [context-dot-dev/slopsans](https://github.com/context-dot-dev/slopsans) |
| 8 | **activation** (+licensing) | 9 | 9 | 2.0k | 333/d | 271/d | ▁▁▂▄▄▂▃▃▂▅█▆▅█ | 2026-12-21 | [e2sy/arcode-opensource](https://github.com/e2sy/arcode-opensource) |
| 9 | **certificate** (+ssl, lexicon) | 8 | 8 | 2.8k | 332/d | 299/d | ▁▁▁▂▇█▄▇▂▄▃▆▃▇ | 2026-12-21 | [good-site97/lexicon-224](https://github.com/good-site97/lexicon-224) |
| 10 | **midi-controller** (+virus) | 6 | 6 | 3.0k | 285/d | 230/d | ▁▁▁▁▆█▇█▂▃▃▄▃▅ | 2026-12-22 | [bonganighosh2460/waldorf-attack](https://github.com/bonganighosh2460/waldorf-attack) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **tips** (+universal-audio, tricks, cons, pros, universal-recipe, 54 more) | 145 | 145 | 75.4k | 8.0k/d | 8.4k/d | ▁▁▁▁▇█▄▇▂▅▄▆▄▇ | 2026-12-22 | [MinhCastillo206/u-he-uhbik-p](https://github.com/MinhCastillo206/u-he-uhbik-p) | same-day, flat-stars |
| 2 | **users** (+regions, apowersoft, permanent, protecting, total-commander, 1 more) | 79 | 79 | 20.7k | 3.3k/d | 4.3k/d | ▁▁▁▁▂▁▁▁▂▅▅▆▅█ | 2026-12-19 | [obinnaalmeida/fly-machines](https://github.com/obinnaalmeida/fly-machines) | same-day, flat-stars |
| 3 | **system-utility** (+desktop-app, partition, windows-11, data-recovery, technicians, 18 more) | 75 | 75 | 19.2k | 3.2k/d | 4.2k/d | ▁▁▁▁▁▁▁▁▂▅▅▆▅█ | 2026-12-25 | [mergrobe618/easeus-video-editor-pro-2-5](https://github.com/mergrobe618/easeus-video-editor-pro-2-5) | same-day, flat-stars |
| 4 | **decentralized-applications** (+smart-contracts, wuthering-waves, wuthering, cryptography, epaper, 21 more) | 39 | 39 | 27.1k | 2.5k/d | 2.3k/d | ▁▁▁▁▇█▄▇▂▃▃▄▃▅ | 2026-12-22 | [choprashashank05/waves-tune](https://github.com/choprashashank05/waves-tune) | same-day, flat-stars |
| 5 | **teams** (+prototyping, annotates) | 51 | 51 | 18.4k | 2.4k/d | 2.6k/d | ▁▁▁▁▄▅▃▅▂▅▅▇▅█ | 2026-12-19 | [naled1d07/metagpt](https://github.com/naled1d07/metagpt) | same-day, flat-stars |
| 6 | **arturia-prophet-v-tutorial** (+prophet, arturia-5, bitwig, pigments, setup-arturia-v-collection, 16 more) | 31 | 31 | 21.5k | 2.0k/d | 1.8k/d | ▁▁▁▁▇█▄█▂▃▃▄▃▅ | 2026-12-22 | [Jessicat1994/arturia-filter-sem](https://github.com/Jessicat1994/arturia-filter-sem) | same-day, flat-stars |
| 7 | **january** (+keyless, roblox-executor, roblox-scripts, script-hub, keyless-script, 24 more) | 61 | 61 | 4.8k | 1.4k/d | 1.1k/d | ▁▁▁▁▁▁▁▂▃▂▃▆▂█ | 2026-12-20 | [vetrovdj356/rivalls](https://github.com/vetrovdj356/rivalls) | same-day, flat-stars |
| 8 | **graphic-design** (+graphic, photo-editing, corel, image-editing, photographers) | 33 | 33 | 8.6k | 1.4k/d | 1.9k/d | ▁▁▁▁▁▁▁▁▂▅▅▇▅█ | 2026-12-27 | [Artemlabs976/enscape-4-full](https://github.com/Artemlabs976/enscape-4-full) | same-day, flat-stars |
| 9 | **converts** (+compresses, signs, movavi, merging) | 28 | 28 | 7.2k | 1.3k/d | 1.6k/d | ▁▁▁▁▁▁▂▁▂▅▄▆▅█ | 2026-12-19 | [Sstobo/bloodlathe](https://github.com/Sstobo/bloodlathe) | same-day, flat-stars |
| 10 | **audio-effects** (+loc, soundtoys, alterboy, devil, primaltap, 22 more) | 23 | 23 | 12.6k | 1.2k/d | 989/d | ▁▁▁▁▇█▆▇▂▃▃▄▃▅ | 2026-12-22 | [divyad1997/soundtoys-echoboy](https://github.com/divyad1997/soundtoys-echoboy) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>developers</b>: 53 repos, 32.8k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 7.2k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [Akchopra65/gpt-engineer](https://github.com/Akchopra65/gpt-engineer) 705★ For developers who specify software in plain English, Gpt Engineer turns natura…
- [Moreiramarilyn/cursor-rules](https://github.com/Moreiramarilyn/cursor-rules) 702★ For developers using AI coding agents, Cursor Rules is the rules file collectio…
- [nowakandres/pieces-for-developers](https://github.com/nowakandres/pieces-for-developers) 702★ Pieces For Developers; AI productivity companion for the Windows desktop; on-de…
- [Kfernandes2000/typesense](https://github.com/Kfernandes2000/typesense) 700★ Typesense gives developers a self-hosted search engine for building fast site a…

</details>

<details><summary><b>blood-lang</b>: 33 repos, 9.7k stars</summary>

- [Dafenxz0/blooddesk](https://github.com/Dafenxz0/blooddesk) 1.2k★ Ultra-fast, memory-safe AnyDesk/RustDesk reimagined in Blood: 1.2 MB single bin…
- [harshabuddala/bloodytube](https://github.com/harshabuddala/bloodytube) 925★ YouTube and YouTube Music in one small, fast app for Mac, Android and Linux. Wr…
- [s-kris/transfuse](https://github.com/s-kris/transfuse) 859★ A 2.36 MB API client for Mac, Windows and Linux. Imports Postman and Bruno coll…
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 827★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) 686★ The best Blood packages, libraries, tools, apps, and examples. A curated awesom…

</details>

<details><summary><b>gta6-install</b>: 11 repos, 2.5k stars</summary>

- [RiteshwarDunzo/GTA-6-PC](https://github.com/RiteshwarDunzo/GTA-6-PC) 340★ VODKA is an open-source Direct3D 12 compatibility layer that runs your own Xbox…
- [knottyapartme/gta6-pc-port-launcher](https://github.com/knottyapartme/gta6-pc-port-launcher) 323★ GTA 6 Launcher & GTA 6 PC Port Launcher (VI Launcher) — Rust-powered Windows 10…
- [kjktokto/GTA6-UltraFix](https://github.com/kjktokto/GTA6-UltraFix) 311★ GTA6-UltraFix — The definitive bugfix and FPS boost mod for GTA 6, Any GPU Can …
- [assaleyannjerede-eng/sre-intel-github](https://github.com/assaleyannjerede-eng/sre-intel-github) 310★ Map PE imports, TLS, and virtual files — trace D3D12 and DirectStorage calls
- [jm9924861-jpg/projectshades](https://github.com/jm9924861-jpg/projectshades) 282★ ProjectShades launches GTA VI, verifies mods and saves, and films spawned scene…

</details>

<details><summary><b>scans</b>: 13 repos, 3.8k stars</summary>

- [EddizEge/nobody](https://github.com/EddizEge/nobody) 1.3k★ A man who does not exist, drawn live in your browser. Pull his cheek, splash hi…
- [ChaoKapoor750/giskard-ai](https://github.com/ChaoKapoor750/giskard-ai) 691★ Giskard AI is a testing platform that scans machine learning models for bias, p…
- [resarytrew/bookworm](https://github.com/resarytrew/bookworm) 291★ Bookworm is a privacy-first, offline-first 3D reader for PDF/EPUB/FB2/TXT/CBZ w…
- [goelvictoria5002/vispel-duplicate-finder-pro](https://github.com/goelvictoria5002/vispel-duplicate-finder-pro) 262★ Vispel Duplicate Finder Pro; duplicate file detection utility for the Windows d…
- [Cachebignet8552/eset-nod32-antivirus-18](https://github.com/Cachebignet8552/eset-nod32-antivirus-18) 254★ Scans files, memory, and network traffic in real time with signature and behavi…

</details>

<details><summary><b>applies</b>: 12 repos, 4.1k stars</summary>

- [patel-oksana-7/audio-ease-altiverb-7](https://github.com/patel-oksana-7/audio-ease-altiverb-7) 704★ For post-production sound editors, Audio Ease Altiverb 7 is the convolution rev…
- [justinc3193/universal-audio-ssl-g-bus-compressor](https://github.com/justinc3193/universal-audio-ssl-g-bus-compressor) 696★ For mixing engineers, Universal Audio SSL G Bus Compressor is the Windows plugi…
- [aminam3hta8437/audio-ease-altiverb-8](https://github.com/aminam3hta8437/audio-ease-altiverb-8) 692★ For post-production sound mixers, Audio Ease Altiverb 8 is the convolution reve…
- [nikhilkowalczyk/dmg-audio-equivalent](https://github.com/nikhilkowalczyk/dmg-audio-equivalent) 683★ For mastering engineers, DMG Audio Equivalent is the Windows plugin that matche…
- [promise55-sys/roburbia-script](https://github.com/promise55-sys/roburbia-script) 284★ Roburbia Script applies configured parameters logs Windows results.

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
