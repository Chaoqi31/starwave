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
_recent 3,465 repos  2026-12-13..2026-12-27  stars>=40 · baseline 5,138 repos  2026-10-14..2026-12-12  stars>=150 · generated 2026-12-27 13:24 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, desktop-agent, freefall, 3 more) | 29 | 29 | 64.6k | 5.7k/d | 2.0k/d | ▁▁▇█▅▅▃▃▃▃▃▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang) | 26 | 26 | 9.9k | 4.5k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▂▅█ | 2026-12-18 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 3 | **rattle** | 15 | 12 | 42.1k | 4.4k/d | 842/d | ▁▁▁▁▁█▇▅▃▂▂▂▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **designers** (+areia, audio-imperia, audio-imperia-areia-review, audio-imperia-decimator-tutorial, audio-imperia-jaeger-2026, 7 more) | 50 | 50 | 29.8k | 4.2k/d | 5.1k/d | ▁▂▂▂▂▂▁▁▂▄▇█▄█ | 2026-12-13 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 5 | **enemies** (+walls) | 18 | 18 | 3.7k | 972/d | 847/d | ▁▁▁▁▁▄▁▁▁▁▁▁▁█ | 2026-12-16 | [JunaidIqbal-collab/warframehelperaio](https://github.com/JunaidIqbal-collab/warframehelperaio) |
| 6 | **alternatives** | 13 | 13 | 7.1k | 645/d | 1.0k/d | ▁▃▄▃▃▂▃▂▂▂▇█▄█ | 2026-12-13 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| 7 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-console-emulator) | 8 | 8 | 1.7k | 569/d | 497/d | ▁▁▁▁▁▁▁▁▂▁▁▁▁█ | 2026-12-20 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |
| 8 | **scripting** | 10 | 10 | 3.3k | 530/d | 614/d | ▁▃▃▃▁▂▁▁▁▁▄▅▆█ | 2026-12-13 | [hillquery22/sweetscape-010-editor](https://github.com/hillquery22/sweetscape-010-editor) |
| 9 | **automates** | 9 | 9 | 1.5k | 506/d | 364/d | ▁▁▁▁▁▃▁▁▁▁▁▁▂█ | 2026-12-18 | [gerafdd632-prog/half-punch-script](https://github.com/gerafdd632-prog/half-punch-script) |
| 10 | **autofarm** | 5 | 5 | 1.4k | 469/d | 469/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-24 | [EmreK42/hypershot-script](https://github.com/EmreK42/hypershot-script) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, beginners, tips, pro-tools-audio, wuthering, 518 more) | 783 | 783 | 384.4k | 50.5k/d | 72.4k/d | ▁▂▃▃▂▁▁▁▁▁▇█▄█ | 2026-12-13 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, same-day, flat-stars |
| 2 | **aax** (+audio-plugin, vst, mastering, vst3, delay, 113 more) | 166 | 166 | 93.4k | 8.3k/d | 15.4k/d | ▁▄▄▄▂▁▁▁▁▁▆▇▄█ | 2026-12-13 | [fangt74/vmix](https://github.com/fangt74/vmix) | same-day, flat-stars |
| 3 | **premium** (+latest, comparison, complete, gpt-3, features, 4 more) | 69 | 69 | 33.2k | 4.8k/d | 6.8k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [Bulentchowdhury/netbox](https://github.com/Bulentchowdhury/netbox) | flat-stars |
| 4 | **fea** (+mesher, cfd, demo, portable, dassault, 51 more) | 101 | 101 | 58.8k | 4.6k/d | 9.6k/d | ▁▄▅▄▂▁▁▁▁▁▆▇▄█ | 2026-12-13 | [pandeyhamza07/posit-connect-2024](https://github.com/pandeyhamza07/posit-connect-2024) | flat-stars |
| 5 | **developers** (+neovim) | 57 | 57 | 27.5k | 3.9k/d | 5.6k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [byteplus231/coderunner](https://github.com/byteplus231/coderunner) | flat-stars |
| 6 | **audio-effects** (+audio-plugin, reverb, beginner-eventide-sp2016-reverb, eventide, eventide-h9-demo, 50 more) | 33 | 33 | 15.0k | 2.7k/d | 3.4k/d | ▁▁▁▁▁▁▁▁▁▁▇█▄▇ | 2026-12-13 | [Jians54/soundtoys-echoboy](https://github.com/Jians54/soundtoys-echoboy) | near-duplicate, same-day, flat-stars |
| 7 | **saturation** (+softube-tsar-1-reverb-sound-design, grit, windows-app, warmth) | 33 | 33 | 15.7k | 2.4k/d | 3.2k/d | ▁▂▂▂▁▁▁▁▁▁▇█▄█ | 2026-12-13 | [Rochapolina/cadence-virtuoso](https://github.com/Rochapolina/cadence-virtuoso) | same-day, flat-stars |
| 8 | **virtual-instrument** (+composers, orchestral, desktop-tools, percussion, music-production, 78 more) | 53 | 53 | 29.8k | 2.4k/d | 4.3k/d | ▁▄▄▄▃▂▂▁▁▁▆▇▄█ | 2026-12-14 | [Kowalczykgalih5307/audiobro-la-modern-strings](https://github.com/Kowalczykgalih5307/audiobro-la-modern-strings) | same-day, flat-stars |
| 9 | **arturia** (+dx7, pigments, arturia-keylab, keylab, setup-arturia-v-collection, 18 more) | 30 | 30 | 13.4k | 2.3k/d | 2.8k/d | ▁▁▁▂▂▂▁▁▁▁▇█▄█ | 2026-12-14 | [studioeastpatch/arturia-analog-lab-pro](https://github.com/studioeastpatch/arturia-analog-lab-pro) | same-day, flat-stars |
| 10 | **cheats** | 25 | 25 | 6.6k | 2.1k/d | 2.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-18 | [getawte/phantom-blade-zero-resp-enhancement](https://github.com/getawte/phantom-blade-zero-resp-enhancement) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 29 repos, 64.6k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 45.0k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.6k★ Native Rust alternative to OpenAI Skydive (<= 21 MiB) for Linux, macOS & Window…
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.1k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.3k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>blood</b>: 26 repos, 9.9k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 3.8k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 2.8k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 458★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 413★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 389★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…

</details>

<details><summary><b>rattle</b>: 15 repos, 42.1k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 33.7k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.3k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.7k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 603★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 395★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 50 repos, 29.8k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 5.2k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 688★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [pramodsystems255/autodesk-moldflow-insight-2026](https://github.com/pramodsystems255/autodesk-moldflow-insight-2026) 607★ For plastics engineers and mold designers, Autodesk Moldflow Insight 2026 is th…
- [ikennamitchell1709/lightwright](https://github.com/ikennamitchell1709/lightwright) 603★ Lightwright; entertainment lighting documentation for the Windows desktop; fixt…
- [taofedorov231/audio-imperia-decimator](https://github.com/taofedorov231/audio-imperia-decimator) 603★ Audio Imperia Decimator; bit-crushing distortion plugin for native Windows; sam…

</details>

<details><summary><b>enemies</b>: 18 repos, 3.7k stars</summary>

- [JunaidIqbal-collab/warframehelperaio](https://github.com/JunaidIqbal-collab/warframehelperaio) 284★ Track enemies and resources through walls, aim moving targets, automate farming…
- [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) 284★ Mark enemies through walls and filter valuable loot with PUBG PC Hack's overlay…
- [ARITRA77/world-war-3-smg-menu](https://github.com/ARITRA77/world-war-3-smg-menu) 283★ World War 3 Menu reveals enemies through walls - bone-selected aim keeps fire s…
- [Pabbar03/apex-respocket-helper-tool-github](https://github.com/Pabbar03/apex-respocket-helper-tool-github) 283★ Apex Helper Tool marks enemies and highlights armor and healing loot.
- [UNKNOWNkile/hunt-showdown-menu](https://github.com/UNKNOWNkile/hunt-showdown-menu) 282★ Mark enemies, monsters, loot, and extracts through walls—tune aim assist and Ra…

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
