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
_recent 3,819 repos  2026-12-03..2026-12-17  stars>=40 · baseline 5,059 repos  2026-10-04..2026-12-02  stars>=150 · generated 2026-12-17 13:11 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **designers** | 17 | 17 | 2.4k | 796/d | 712/d | ▁▁▁▁▁▁▁▁▁▁▁▇▇█ | 2026-12-13 | [jacquelinegonzalez09/siemens-solid-edge](https://github.com/jacquelinegonzalez09/siemens-solid-edge) |
| 2 | **larp** (+vodka) | 19 | 19 | 3.4k | 394/d | 464/d | ▁▁▁▂▃▃▅▄▄▅▅▇▆█ | 2026-12-03 | [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) |
| 3 | **multitrack** (+magix) | 8 | 8 | 609 | 263/d | 74/d | ▁▁▁▁▁▁▄▁▄▁▁▁▁█ | 2026-12-09 | [santi3215/vegas-pro-23-taralin](https://github.com/santi3215/vegas-pro-23-taralin) |
| 4 | **ensemble** | 6 | 6 | 502 | 220/d | 116/d | ▁▁▁▁▁▁▁▁▁▁▁▃▃█ | 2026-12-14 | [mehmetbarbosa/cinesamples-hollywoodwinds](https://github.com/mehmetbarbosa/cinesamples-hollywoodwinds) |
| 5 | **post-quantum** (+cryptography, pqc, quantum, post-quantum-cryptography, dsa) | 14 | 13 | 2.4k | 213/d | 111/d | ▂▃█▇▇█▆▇▂▆█▄▄▄ | 2026-12-03 | [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) |
| 6 | **cve-2026-142748** (+nemesiis, asp, asp.net, iis) | 8 | 8 | 1.3k | 167/d | 39/d | ▁▁▁▁▁▁█▅▃▂▂▂▂▁ | 2026-12-08 | [AabyssZG/NemesIIS-CVE-2026-142748](https://github.com/AabyssZG/NemesIIS-CVE-2026-142748) |
| 7 | **studios** | 6 | 6 | 618 | 157/d | 58/d | ▁▁▃▄▄▃▃▂▂▂▁▂▂█ | 2026-12-04 | [synvia-corp/Open-Higgsfield](https://github.com/synvia-corp/Open-Higgsfield) |
| 8 | **apply** | 11 | 11 | 1.1k | 154/d | 24/d | ▁▁▁▁▁▅█▂▁▁▄▁▁▁ | 2026-12-08 | [egenbearo1986/patinel-shader](https://github.com/egenbearo1986/patinel-shader) |
| 9 | **prime** | 7 | 7 | 465 | 123/d | 38/d | ▁▁▁▂▄▅▃▇▂▁▂▂▁█ | 2026-12-05 | [Savagepakind/tcs-nqt-coding-practice-platform](https://github.com/Savagepakind/tcs-nqt-coding-practice-platform) |
| 10 | **assemble** | 5 | 5 | 487 | 84/d | 15/d | ▁▁▁▁▁▁█▁▃▁▅▁▁▂ | 2026-12-08 | [satyaegaatmaja-creator/kling-4-0-prompts](https://github.com/satyaegaatmaja-creator/kling-4-0-prompts) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, demo, pro-tools-audio, audio-effect, audio-dsp, 184 more) | 470 | 470 | 70.7k | 21.4k/d | 20.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▇██ | 2026-12-05 | [loris23-byte/windows-app-volume-mixer](https://github.com/loris23-byte/windows-app-volume-mixer) | flat-stars |
| 2 | **skydive-alternative** (+voice-control, skydive, desktop-agent, clicks, computer-use-agent) | 11 | 11 | 26.6k | 13.4k/d | 8.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | same-day |
| 3 | **software-engineering** (+wondershare, windows-app, setup, install, adjust, 57 more) | 354 | 347 | 77.0k | 11.6k/d | 24.3k/d | ▁▁▁▁▁▁▁▁▁▁▁█▅▁ | 2026-12-04 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **aax** (+audio-plugin, vst, distortion, mixing, saturation, 144 more) | 181 | 181 | 32.0k | 10.0k/d | 9.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-08 | [Light-good2006/devious-machines-texture](https://github.com/Light-good2006/devious-machines-texture) | same-day, flat-stars |
| 5 | **virtual-instrument** (+composers, strings, desktop-tools, orchestral, percussion, 155 more) | 96 | 96 | 12.6k | 4.7k/d | 3.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▆▆█ | 2026-12-14 | [Kowalczykgalih5307/audiobro-la-modern-strings](https://github.com/Kowalczykgalih5307/audiobro-la-modern-strings) | near-duplicate, same-day, flat-stars |
| 6 | **mesher** (+fea, cfd, portable, dassault, catia, 41 more) | 76 | 76 | 13.8k | 4.2k/d | 4.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-13 | [Calmeida2008/eviews](https://github.com/Calmeida2008/eviews) | flat-stars |
| 7 | **beginners** (+tips, tricks, initial, ehancements, flyway, 25 more) | 89 | 89 | 10.4k | 3.8k/d | 2.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▅▅█ | 2026-12-09 | [Spandey399/ansys-sherlock-2024](https://github.com/Spandey399/ansys-sherlock-2024) | near-duplicate, flat-stars |
| 8 | **artists** (+pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, keyer, supercomp, redgiant-knoll-light-factory-demo, 15 more) | 47 | 47 | 6.4k | 2.1k/d | 1.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▆▇█ | 2026-12-04 | [FireFast34/foundry-mari](https://github.com/FireFast34/foundry-mari) | flat-stars |
| 9 | **engineers** (+scientists, siemens-nx) | 40 | 40 | 7.2k | 2.0k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▇█▇ | 2026-12-09 | [kunchenguid/reav](https://github.com/kunchenguid/reav) | flat-stars |
| 10 | **producers** (+native-instruments-komplete, tracktion-biotek-2-tutorial, beginner-biotek-2, reason-studios-reason-13-2026, dawesome, 2 more) | 34 | 34 | 4.1k | 1.5k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▁▁▁▅▆█ | 2026-12-04 | [gianggroup21/telestream-wirecast](https://github.com/gianggroup21/telestream-wirecast) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>designers</b>: 17 repos, 2.4k stars</summary>

- [jacquelinegonzalez09/siemens-solid-edge](https://github.com/jacquelinegonzalez09/siemens-solid-edge) 192★ For mechanical and electrical designers, Siemens Solid Edge is the Windows CAD …
- [ning-trivedi/audio-imperia-jaeger](https://github.com/ning-trivedi/audio-imperia-jaeger) 190★ Audio Imperia Jaeger; orchestral sample library for cinematic scoring; epic str…
- [perryeric91/autodesk-vred-professional-2026](https://github.com/perryeric91/autodesk-vred-professional-2026) 190★ Autodesk Vred Professional 2026 is a real-time rendering and visualization tool…
- [amvolkov2005/fontforge](https://github.com/amvolkov2005/fontforge) 189★ FontForge is an open-source font editor used by type designers and developers t…
- [ikennamitchell1709/lightwright](https://github.com/ikennamitchell1709/lightwright) 189★ Lightwright; entertainment lighting documentation for the Windows desktop; fixt…

</details>

<details><summary><b>larp</b>: 19 repos, 3.4k stars</summary>

- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 722★ Free, open-source mod menu and trainer for GTA VI story mode, built on ViceHook
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 436★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…
- [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) 422★ 
- [nogueiraaaabb/aura](https://github.com/nogueiraaaabb/aura) 300★ AURA - fork of larp for NVIDIA GTX 16 / DXR 1.0 \| Fork do larp para NVIDIA GTX …
- [cgz12345/vodka-legacy](https://github.com/cgz12345/vodka-legacy) 252★ Vodka Legacy — independent legacy-GPU compatibility fork of Vodka/LARP. Compute…

</details>

<details><summary><b>multitrack</b>: 8 repos, 609 stars</summary>

- [santi3215/vegas-pro-23-taralin](https://github.com/santi3215/vegas-pro-23-taralin) 108★ Grade color beside timeline and animate OFX envelopes with Bézier easing.
- [Ultimateplusoul/vegas-pro-free-2026](https://github.com/Ultimateplusoul/vegas-pro-free-2026) 105★ Vegas Pro Free 2026 refers to unauthorized patched installers, keygens, and pre…
- [ethanplusai/tempu](https://github.com/ethanplusai/tempu) 73★ TEMPU for Mac — make music with your own Codex or Claude Code in a multitrack s…
- [azevedoirfan63/magix-movie-studio-2026-suite](https://github.com/azevedoirfan63/magix-movie-studio-2026-suite) 66★ For video editors working on personal projects, Magix Movie Studio 2026 Suite i…
- [irfansystems/mixcraft-10-recording-studio](https://github.com/irfansystems/mixcraft-10-recording-studio) 66★ Mixcraft 10 Recording Studio; multitrack audio recording and mixing workstation…

</details>

<details><summary><b>ensemble</b>: 6 repos, 502 stars</summary>

- [mehmetbarbosa/cinesamples-hollywoodwinds](https://github.com/mehmetbarbosa/cinesamples-hollywoodwinds) 189★ Cinesamples Hollywoodwinds is an orchestral woodwind sample library that layers…
- [slow-app07/presonus-notion-7](https://github.com/slow-app07/presonus-notion-7) 65★ PreSonus Notion 7; music notation and scoring software for Windows desktop; sco…
- [johnsonandres/ujam-symphonic-elements-striiiings](https://github.com/johnsonandres/ujam-symphonic-elements-striiiings) 64★ Ujam Symphonic Elements Striiiings; orchestral string ensemble plugin for Windo…
- [qford1991/reason-studios-friktion](https://github.com/qford1991/reason-studios-friktion) 63★ Reason Studios Friktion models bowed string physical behavior for Windows compo…
- [Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro](https://github.com/Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro) 62★ Vienna Symphonic Library Synchron Strings Pro is a virtual string ensemble libr…

</details>

<details><summary><b>post-quantum</b>: 14 repos, 2.4k stars</summary>

- [zhiran233/bitcoin-quantum-resilience](https://github.com/zhiran233/bitcoin-quantum-resilience) 891★ Post-quantum BTC transaction authorization using P2MR and ML-DSA-65
- [DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe) 329★ Agent skill that migrates any codebase to post-quantum cryptography (hybrid ML-…
- [mogons/post-quantum-cryptography-rs](https://github.com/mogons/post-quantum-cryptography-rs) 213★ Post Quantum Engineer, Developer, Quantum Resistance. Opinionated post-quantum …
- [therandomsecurityguy/aperture](https://github.com/therandomsecurityguy/aperture) 185★ See what your agents are doing. Agentic security observability with PQC-only cr…
- [sortforge/ttsort](https://github.com/sortforge/ttsort) 123★ Fast, formally verified constant-time SIMD sort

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
