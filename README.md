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
_recent 4,332 repos  2026-12-15..2026-12-29  stars>=40 · baseline 5,868 repos  2026-10-16..2026-12-14  stars>=150 · generated 2026-12-29 15:04 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, desktop-agent, openai-skydive, clicks, 5 more) | 40 | 40 | 70.8k | 5.6k/d | 2.3k/d | ▇█▅▅▃▃▃▃▃▂▂▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang, systems-programming, blood-language) | 63 | 58 | 19.6k | 5.4k/d | 4.7k/d | ▁▁▁▁▁▁▁▁▂▂▅█▇▇ | 2026-12-15 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 3 | **rattle** | 15 | 12 | 43.3k | 3.7k/d | 595/d | ▁▁▁█▇▅▃▂▂▂▁▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **uncensored-ai-chat** (+dchai, dchai.in, ai-futa-generator, futa) | 7 | 7 | 13.5k | 1.9k/d | 1.8k/d | ▁▁▁▁▁▂█▁▁▄▁▄▂▅ | 2026-12-15 | [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) |
| 5 | **lossless** | 17 | 17 | 4.3k | 1.5k/d | 274/d | ▁▃█▆▄▂▂▂▁▁▃▄▄▄ | 2026-12-15 | [ApexAdmiralSwitch/Lossless-Scaling-Desktop](https://github.com/ApexAdmiralSwitch/Lossless-Scaling-Desktop) |
| 6 | **stores** (+password-manager) | 16 | 16 | 3.2k | 616/d | 405/d | ▁▂▃▃▂▁▁▁▇█▄▇▃█ | 2026-12-15 | [ManishButler/lancedb](https://github.com/ManishButler/lancedb) |
| 7 | **enemies** (+walls) | 18 | 18 | 3.7k | 611/d | 847/d | ▁▁▁▄▁▁▁▁▁▁▁█▁▁ | 2026-12-16 | [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) |
| 8 | **uniapp** (+sveltekit) | 9 | 9 | 4.4k | 601/d | 492/d | ▁▁▂▂▂▁▁▁▇█▄▇▂▃ | 2026-12-15 | [old-leaf-black-2003/u-he-hive-2](https://github.com/old-leaf-black-2003/u-he-hive-2) |
| 9 | **drones** (+elt, data-integration, control-systems, workflow-engine, etl) | 9 | 9 | 4.1k | 580/d | 480/d | ▁▁▁▂▁▁▁▁▇█▄▇▂▃ | 2026-12-18 | [FreeServerSlow445/fleet-ai](https://github.com/FreeServerSlow445/fleet-ai) |
| 10 | **autogen** (+crewai) | 7 | 7 | 3.5k | 500/d | 426/d | ▁▁▁▁▁▁▁▁▆█▄▇▂▃ | 2026-12-22 | [mustafaromanov847/groq-sdk](https://github.com/mustafaromanov847/groq-sdk) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **arturia-5** (+bitwig, arturia-prophet-v-tutorial, prophet, arturia-pigments-windows-installation, arturia-keylab, 22 more) | 65 | 65 | 31.7k | 4.0k/d | 3.2k/d | ▁▂▃▄▃▁▁▁▇█▄▇▂▄ | 2026-12-15 | [deployrepolink1/arturia-rev-spring-636](https://github.com/deployrepolink1/arturia-rev-spring-636) | same-day, flat-stars |
| 2 | **decentralized-applications** (+smart-contracts, cryptography, wuthering-waves, wavespeed, wuthering, 15 more) | 45 | 45 | 22.4k | 3.2k/d | 2.7k/d | ▁▁▁▁▁▁▁▁▇█▄▇▂▃ | 2026-12-22 | [owlrock1990/waves-puigchild-660](https://github.com/owlrock1990/waves-puigchild-660) | same-day, flat-stars |
| 3 | **users** (+parallels, permanent, apowersoft, protecting) | 82 | 82 | 7.9k | 2.6k/d | 1.4k/d | ▁▁▂▂▂▁▁▁▂▂▁▂▂█ | 2026-12-15 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | same-day, flat-stars |
| 4 | **system-utility** (+restores, disk-management, partitions, desktop-app, data-recovery, 13 more) | 82 | 82 | 5.3k | 2.6k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▂▁▂█ | 2026-12-25 | [Aldo0704/aomei-partition-pro](https://github.com/Aldo0704/aomei-partition-pro) | same-day, flat-stars |
| 5 | **universal-audio** (+universal-recipe, universal-audio-plugins, pluk, universal-audio-uad-spark-bundle-setup, pluk-universal-pipeline, 18 more) | 24 | 24 | 12.0k | 1.7k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▇█▄▇▂▃ | 2026-12-22 | [alejandro-labs1989/universal-audio-plate-140](https://github.com/alejandro-labs1989/universal-audio-plate-140) | same-day, flat-stars |
| 6 | **soundtoys-windows** (+soundtoys-devil-loc-deluxe-tutorial, soundtoys-pc, alterboy, primaltap, soundtoys-for-mac, 12 more) | 22 | 22 | 10.6k | 1.5k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▇█▄▇▂▃ | 2026-12-22 | [Katherine-sanchez/soundtoys-alterboy](https://github.com/Katherine-sanchez/soundtoys-alterboy) | same-day, flat-stars |
| 7 | **cons** (+pros, advanced, tricks, requirements, he-uhbik, 10 more) | 22 | 22 | 10.9k | 1.5k/d | 1.2k/d | ▁▁▂▂▂▁▁▁▇█▄█▂▃ | 2026-12-15 | [eastpatch1989/klanghelm-iv-giii](https://github.com/eastpatch1989/klanghelm-iv-giii) | same-day, flat-stars |
| 8 | **pro-q3** (+fabfilter-timeless, fabfilter-total-bundle-2026, fabfilter-pro-bundle, fabfilter, timeless, 4 more) | 20 | 20 | 10.0k | 1.4k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▇█▄▇▂▃ | 2026-12-22 | [martinvitaly/fabfilter-micro](https://github.com/martinvitaly/fabfilter-micro) | same-day, flat-stars |
| 9 | **cheats** | 28 | 28 | 7.0k | 1.4k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-18 | [getawte/phantom-blade-zero-resp-enhancement](https://github.com/getawte/phantom-blade-zero-resp-enhancement) | same-day, flat-stars |
| 10 | **cherryusb** (+cherrypy, cherry-audio-voltage-modular-tutorial, cherry-audio-voltage, cherry-desktop, cherry-audio-voltage-modular, 13 more) | 19 | 19 | 9.5k | 1.4k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▇█▄▇▂▃ | 2026-12-22 | [Jymukherjee/cherry-audio-ps-20](https://github.com/Jymukherjee/cherry-audio-ps-20) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 40 repos, 70.8k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 46.8k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 7.0k★ Native Rust alternative to OpenAI Skydive (<= 25 MiB) for Linux, macOS & Window…
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.3k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.6k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [starixs/StarDive](https://github.com/starixs/StarDive) 1.4k★ Open-source alternative to OpenAI Skydive for macOS & Windows. Native voice & s…

</details>

<details><summary><b>blood</b>: 63 repos, 19.6k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 6.5k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 4.7k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 561★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 489★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 445★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…

</details>

<details><summary><b>rattle</b>: 15 repos, 43.3k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.3k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.8k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 602★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 402★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>uncensored-ai-chat</b>: 7 repos, 13.5k stars</summary>

- [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) 3.6k★ Uncensored AI image & video generator for adults (18+). Design a realistic or a…
- [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) 3.5k★ AI girlfriend photo & video generator: create your own AI girlfriend or boyfrie…
- [User-fpj/-NSFW-AI-Image-Video-Generator](https://github.com/User-fpj/-NSFW-AI-Image-Video-Generator) 3.2k★ 2026 reviews and comparisons of AI companions, NSFW chat, and AI image and AI v…
- [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) 1.9k★ Anime AI image & video generator: create anime characters, chat with them and g…
- [erlansandi76/AI-Futa-Manhwa-Generator](https://github.com/erlansandi76/AI-Futa-Manhwa-Generator) 950★ Uncensored AI futa & manhwa character generator: trans and futa-style adult cha…

</details>

<details><summary><b>lossless</b>: 17 repos, 4.3k stars</summary>

- [ApexAdmiralSwitch/Lossless-Scaling-Desktop](https://github.com/ApexAdmiralSwitch/Lossless-Scaling-Desktop) 1.0k★ Lossless Scaling is a versatile application for resizing images and videos with…
- [ksenia1993/beatsource-dj](https://github.com/ksenia1993/beatsource-dj) 468★ Beatsource DJ gives working DJs a streaming library and catalog browsing in one…
- [adityalewis/pinnacle-pixie](https://github.com/adityalewis/pinnacle-pixie) 457★ Pinnacle Pixie is a desktop image optimization utility for Windows. Includes ba…
- [Rubydemir33/tidal-desktop](https://github.com/Rubydemir33/tidal-desktop) 454★ Tidal Desktop is music streaming software for Windows that plays lossless audio…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 366★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…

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
