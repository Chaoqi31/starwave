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
_recent 4,083 repos  2026-12-06..2026-12-20  stars>=40 · baseline 5,114 repos  2026-10-07..2026-12-05  stars>=150 · generated 2026-12-20 12:23 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, desktop-agent, openai-skydive, computer-use-agent) | 12 | 12 | 42.9k | 8.8k/d | 6.0k/d | ▁▁▁▁▁▁▁▁▁▇█▅▄▃ | 2026-12-06 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **engineers** (+scientists, siemens-nx) | 47 | 46 | 10.8k | 1.9k/d | 1.1k/d | ▁▁▁▁▁▁▁▁▇█▇▄▄▃ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 3 | **sample** (+identity-verification, faceonlive, sample-code, liveness, biometrics, 6 more) | 34 | 29 | 4.7k | 928/d | 788/d | ▁▂▁▄▂▂▁▁▂▄▄▄█▄ | 2026-12-06 | [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) |
| 4 | **nano-banana-3** | 6 | 4 | 5.7k | 682/d | 276/d | ▁▁▁▆█▅▃▄▄▃▂▃▃▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 5 | **ensemble** (+symphonic-library, vienna-symphonic-library-vienna-imperial-2026) | 8 | 8 | 2.9k | 582/d | 842/d | ▁▁▁▁▁▁▁▁▁▁▃██▅ | 2026-12-14 | [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) |
| 6 | **gpt-6.3** | 7 | 7 | 3.1k | 526/d | 228/d | ▁▁▁▁▁▆█▆▄▃▅▃▃▄ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 7 | **enemies** (+distance, vehicles) | 9 | 9 | 1.1k | 485/d | 310/d | ▁▁▁▂▁▁▁▂▁▁▁▁█▁ | 2026-12-09 | [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) |
| 8 | **larp** (+vodka) | 18 | 18 | 3.5k | 333/d | 366/d | ▁▂▂▃▄▃▄▄▆▅▇█▆▄ | 2026-12-06 | [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) |
| 9 | **simulates** | 8 | 8 | 1.6k | 277/d | 164/d | ▁▁▁▁▁▁▁▁▇██▅▄▃ | 2026-12-13 | [Priyakowalczyk/marvelous-designer-14-enterprise](https://github.com/Priyakowalczyk/marvelous-designer-14-enterprise) |
| 10 | **rob** | 8 | 8 | 957 | 255/d | 223/d | ▁▁▂▁▁▁▁▁▁▁▅█▅▂ | 2026-12-07 | [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 158 more) | 434 | 434 | 106.8k | 18.5k/d | 15.8k/d | ▁▁▁▁▁▁▁▁▇███▇▄ | 2026-12-13 | [Laur403/ujam-virtual-bassist-rowdy-2](https://github.com/Laur403/ujam-virtual-bassist-rowdy-2) | flat-stars |
| 2 | **software-engineering** (+wondershare, apply, adjust, windows-app, setup, 54 more) | 347 | 342 | 78.4k | 8.3k/d | 1.2k/d | ▁▁▁▁▁▁▁▁█▅▁▁▁▁ | 2026-12-06 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 3 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 121 more) | 370 | 305 | 25.4k | 6.8k/d | 4.8k/d | ▁▁▁▁▁▁▁▁▁▅▄▁█▄ | 2026-12-15 | [AndyDufresne422/rut-validator-chile-js](https://github.com/AndyDufresne422/rut-validator-chile-js) | near-duplicate, same-day, flat-stars |
| 4 | **aax** (+audio-plugin, vst, distortion, saturation, mixing, 132 more) | 171 | 171 | 35.0k | 5.8k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▇█▇▄▂▂ | 2026-12-08 | [Leafbranchcore1991/native-instruments-supercharger-gt](https://github.com/Leafbranchcore1991/native-instruments-supercharger-gt) | same-day, flat-stars |
| 5 | **virtual-instrument** (+composers, strings, desktop-tools, orchestral, percussion, 145 more) | 93 | 93 | 26.0k | 4.9k/d | 5.2k/d | ▁▁▁▁▁▁▁▁▄▅▆█▇▅ | 2026-12-14 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 6 | **beginners** (+tips, initial, tricks, ehancements, unity-3d, 25 more) | 85 | 85 | 25.1k | 4.7k/d | 5.6k/d | ▁▁▁▁▁▁▁▁▃▄▅██▅ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | flat-stars |
| 7 | **rule34xxx** (+toggle, npcs, nsfw, adult, nudity, 11 more) | 61 | 61 | 10.1k | 4.5k/d | 3.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▂█▁ | 2026-12-08 | [aisite209-dev/ai-model](https://github.com/aisite209-dev/ai-model) | near-duplicate, same-day, flat-stars |
| 8 | **producers** (+beginner-biotek-2, tracktion-biotek-2-tutorial, native-instruments-komplete, dawesome, tracktion-music-production-pc-install, 1 more) | 34 | 34 | 10.1k | 1.9k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▃▄▅██▅ | 2026-12-13 | [Limaramon/reason-studios-reason](https://github.com/Limaramon/reason-studios-reason) | flat-stars |
| 9 | **artists** (+keyer, pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, supercomp, redgiant-knoll-light-factory-demo, 10 more) | 35 | 35 | 9.1k | 1.6k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▆▆▇█▇▅ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 27 | 27 | 7.9k | 1.5k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▄▄▅██▅ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 12 repos, 42.9k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 35.1k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 4.3k★ Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & m…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.1k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) 568★ Open-source alternative to OpenAI Skydive: voice-first, local-first computer-us…
- [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) 518★ The #1 fully local, free and open source alternative to OpenAI Skydive. Talk to…

</details>

<details><summary><b>engineers</b>: 47 repos, 10.8k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.4k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d](https://github.com/victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d) 395★ Vienna Mir Pro 3D; 3D room simulation and spatialization engine for Windows; mu…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 389★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 369★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …

</details>

<details><summary><b>sample</b>: 34 repos, 4.7k stars</summary>

- [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) 762★ Reduce background noise, separate vocals from music, and use a voice sample to …
- [tc3lik/tracktion-biotek-3](https://github.com/tc3lik/tracktion-biotek-3) 399★ Tracktion Biotek 3 is a software synthesizer that combines sample playback with…
- [WindLabs66/vienna-symphonic-library-vienna-instruments-pro](https://github.com/WindLabs66/vienna-symphonic-library-vienna-instruments-pro) 397★ Vienna Instruments Pro is a sample player and virtual instrument engine for Win…
- [shan-sanchez/eastwest-voices-of-soul](https://github.com/shan-sanchez/eastwest-voices-of-soul) 396★ Eastwest Voices Of Soul is a soul and gospel vocal sample library for music pro…
- [QazSmartVision-AI/FaceSDK-Windows-Linux](https://github.com/QazSmartVision-AI/FaceSDK-Windows-Linux) 271★ Face recognition SDK(CPU/GPU) for Windows and Linux with sample applications in…

</details>

<details><summary><b>nano-banana-3</b>: 6 repos, 5.7k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.7k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 1.3k★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 219★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 214★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…
- [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) 169★ ☕ Pixel Barista — Curated compilation of independent studio-grade pixel-art gam…

</details>

<details><summary><b>ensemble</b>: 8 repos, 2.9k stars</summary>

- [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) 397★ Loads syllable-based choir phrases with legato, poly-syllabic and ostinato arti…
- [qford1991/reason-studios-friktion](https://github.com/qford1991/reason-studios-friktion) 397★ Reason Studios Friktion models bowed string physical behavior for Windows compo…
- [prpetrov5435/vienna-symphonic-library-vienna-ensemble-pro-7](https://github.com/prpetrov5435/vienna-symphonic-library-vienna-ensemble-pro-7) 396★ Hosts and routes multi-instrument sample libraries over a network for orchestra…
- [johnsonandres/ujam-symphonic-elements-striiiings](https://github.com/johnsonandres/ujam-symphonic-elements-striiiings) 393★ Ujam Symphonic Elements Striiiings; orchestral string ensemble plugin for Windo…
- [slow-app07/presonus-notion-7](https://github.com/slow-app07/presonus-notion-7) 393★ PreSonus Notion 7; music notation and scoring software for Windows desktop; sco…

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
