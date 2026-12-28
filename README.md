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
_recent 3,815 repos  2026-12-14..2026-12-28  stars>=40 · baseline 5,576 repos  2026-10-15..2026-12-13  stars>=150 · generated 2026-12-28 16:45 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, desktop-agent, freefall, 2 more) | 27 | 27 | 67.5k | 5.7k/d | 2.0k/d | ▁▇█▅▅▃▃▃▃▃▂▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang, systems-programming) | 52 | 49 | 15.8k | 5.1k/d | 4.1k/d | ▁▁▁▁▁▁▁▁▁▂▃▅█▇ | 2026-12-19 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) |
| 3 | **rattle** | 14 | 11 | 42.8k | 4.0k/d | 681/d | ▁▁▁▁█▇▅▃▂▂▂▁▁▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **dchai** (+dchai.in, uncensored-ai-chat, uncensored-ai-image-video-generator, ai-futa-generator, futa, 2 more) | 7 | 7 | 12.9k | 2.1k/d | 885/d | ▁▁▁▁▁▁▂█▁▁▃▁▃▂ | 2026-12-14 | [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) |
| 5 | **lossless** (+lossless-scaling-git-version) | 14 | 14 | 3.3k | 1.3k/d | 365/d | ▁▁▁▅▃▂▃▃▃▄▅▆█▅ | 2026-12-14 | [Lavenderbytreat/Lossless-Scaling-Desktop](https://github.com/Lavenderbytreat/Lossless-Scaling-Desktop) |
| 6 | **modeled** (+obsession) | 17 | 17 | 7.9k | 918/d | 917/d | ▂▃▃▃▃▂▁▁▁▇█▄█▃ | 2026-12-14 | [Star-sand-bear/fuse-audio-labs-flywheel](https://github.com/Star-sand-bear/fuse-audio-labs-flywheel) |
| 7 | **adding** | 16 | 16 | 8.5k | 917/d | 1.0k/d | ▃▃▃▂▂▂▁▁▁▇█▄█▃ | 2026-12-14 | [merge-online/sql-prompt-11](https://github.com/merge-online/sql-prompt-11) |
| 8 | **chaos** (+vray, chaos-vray-6-for-maya-tutorial, chaos-vray, nuke, v-ray) | 19 | 19 | 8.3k | 713/d | 798/d | ▄▄▅▇▇▄▁▁▁▆▇▆█▅ | 2026-12-14 | [PriyaJiang/chaos-scatter](https://github.com/PriyaJiang/chaos-scatter) |
| 9 | **enemies** | 16 | 16 | 3.3k | 671/d | 752/d | ▁▁▁▁▄▁▁▁▁▁▁▁█▁ | 2026-12-18 | [Saifuuu12/pubg-pc-helper-2026](https://github.com/Saifuuu12/pubg-pc-helper-2026) |
| 10 | **gta6-install** (+gta6-release, gta6-x64-build, gta6-console-emulator, gta-vi-for-pc) | 9 | 9 | 2.1k | 647/d | 589/d | ▁▁▁▁▁▁▁▂▁▁▁▁█▂ | 2026-12-20 | [Jeremyw06/zarp-gta6](https://github.com/Jeremyw06/zarp-gta6) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **composers** (+virtual-instrument, orchestral, strings, percussion, brass, 258 more) | 223 | 223 | 115.4k | 9.2k/d | 9.6k/d | ▄▄▅█▇▅▁▁▁▆▇▄█▅ | 2026-12-14 | [seagitbyte1990/steinberg-spectralayers-pro-11](https://github.com/seagitbyte1990/steinberg-spectralayers-pro-11) | near-duplicate, same-day, flat-stars |
| 2 | **wuthering** (+wuthering-waves, sound-waves, decentralized-applications, smart-contracts, waveshare, 58 more) | 113 | 113 | 53.2k | 7.7k/d | 6.7k/d | ▁▁▂▂▂▂▁▁▁▇█▄█▂ | 2026-12-14 | [ruby-gomes/waves-greg-wells-pianocentric](https://github.com/ruby-gomes/waves-greg-wells-pianocentric) | same-day, flat-stars |
| 3 | **arturia** (+dx7, arturia-keylab, keylab, pigments, setup-arturia-v-collection, 34 more) | 73 | 73 | 34.8k | 4.7k/d | 4.0k/d | ▂▂▂▃▃▂▁▁▁▇█▄█▂ | 2026-12-14 | [Redbuildstone21/razorsql-10](https://github.com/Redbuildstone21/razorsql-10) | same-day, flat-stars |
| 4 | **modulation** (+electra, tone2, daw-plugin, fabfilter-pro-bundle, tone2-electra-3-synthesizer-windows, 45 more) | 67 | 67 | 35.4k | 4.2k/d | 4.5k/d | ▂▂▂▂▁▁▁▁▁▇█▄█▃ | 2026-12-14 | [Loricetin07/baby-audio-pitch-drift](https://github.com/Loricetin07/baby-audio-pitch-drift) | flat-stars |
| 5 | **developers** (+server-side-rendering) | 57 | 57 | 23.9k | 3.7k/d | 3.0k/d | ▁▁▁▂▂▂▁▁▁▇█▄█▂ | 2026-12-14 | [opendev50/devart-dbforge-studio-sql-server-7](https://github.com/opendev50/devart-dbforge-studio-sql-server-7) | same-day, flat-stars |
| 6 | **producers** (+mastering-digital-image-alchemy, native-instruments-komplete, baby-audio, audio-driven-talking-face, toontrack, 1 more) | 67 | 67 | 35.0k | 3.5k/d | 3.6k/d | ▃▃▃▄▄▃▁▁▁▆█▄█▄ | 2026-12-14 | [santiagorastogi2008/audiothing-vinyl-strip](https://github.com/santiagorastogi2008/audiothing-vinyl-strip) | flat-stars |
| 7 | **vintage** (+verb, audiothing-speakers-tutorial, vintage-style, directions, routing-engine, 6 more) | 50 | 50 | 24.6k | 3.1k/d | 3.0k/d | ▂▂▂▂▂▂▁▁▁▇█▄█▃ | 2026-12-14 | [Nasserv1999/softube-tube-tech-smps-2b](https://github.com/Nasserv1999/softube-tube-tech-smps-2b) | flat-stars |
| 8 | **langchain** (+indexes, autogen, pydantic, llmops, pydantic-v2, 1 more) | 33 | 33 | 15.1k | 2.5k/d | 2.1k/d | ▁▁▁▁▁▁▁▁▁▇█▄▇▂ | 2026-12-22 | [l0ud-fox03/mastra-ai](https://github.com/l0ud-fox03/mastra-ai) | same-day, flat-stars |
| 9 | **softube** (+softube-plugins, mkii, softube-bundle-install-setup-windows-2026, setup-softube-complete, softube-collection-2026, 21 more) | 30 | 30 | 14.9k | 2.1k/d | 2.0k/d | ▂▂▂▁▁▁▁▁▁▇█▄█▂ | 2026-12-14 | [shengbrooks/softube-vintage-amp-room](https://github.com/shengbrooks/softube-vintage-amp-room) | near-duplicate, same-day, flat-stars |
| 10 | **oscillators** (+beginners, dual, dsp56300, control-systems) | 29 | 29 | 14.0k | 2.1k/d | 1.9k/d | ▁▁▁▁▁▁▁▁▁▇█▄█▂ | 2026-12-14 | [StudioFast5/steinberg-retrologue-2](https://github.com/StudioFast5/steinberg-retrologue-2) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 27 repos, 67.5k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 46.1k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.8k★ Native Rust alternative to OpenAI Skydive (<= 25 MiB) for Linux, macOS & Window…
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) 3.2k★ A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It u…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.3k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>blood</b>: 52 repos, 15.8k stars</summary>

- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 5.5k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 4.0k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 487★ Build native iOS and Android apps in Blood with Expo. Up to 13× faster than Rea…
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 481★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 435★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…

</details>

<details><summary><b>rattle</b>: 14 repos, 42.8k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 34.0k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.6k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.8k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 602★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 400★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>dchai</b>: 7 repos, 12.9k stars</summary>

- [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) 3.0k★ Uncensored AI image & video generator for adults (18+). Design a realistic or a…
- [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) 3.0k★ AI girlfriend photo & video generator: create your own AI girlfriend or boyfrie…
- [User-fpj/-NSFW-AI-Image-Video-Generator](https://github.com/User-fpj/-NSFW-AI-Image-Video-Generator) 2.6k★ 2026 reviews and comparisons of AI companions, NSFW chat, and AI image and AI v…
- [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) 1.9k★ Anime AI image & video generator: create anime characters, chat with them and g…
- [erlansandi76/AI-Futa-Manhwa-Generator](https://github.com/erlansandi76/AI-Futa-Manhwa-Generator) 950★ Uncensored AI futa & manhwa character generator: trans and futa-style adult cha…

</details>

<details><summary><b>lossless</b>: 14 repos, 3.3k stars</summary>

- [Lavenderbytreat/Lossless-Scaling-Desktop](https://github.com/Lavenderbytreat/Lossless-Scaling-Desktop) 699★ Lossless Scaling is a versatile application for resizing images and videos with…
- [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) 504★ WenFeng v1.20.0: Zero-dep Pure Rust + Blackwell sm_121a direct HF Safetensors e…
- [doristeam/lossless-scaling](https://github.com/doristeam/lossless-scaling) 458★ Upscales and frame-generates games and videos in real time on Windows with Loss…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 364★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [knapcio/ds41-fast](https://github.com/knapcio/ds41-fast) 342★ Lossless DeepSeek-V4.1-Flash inference engine for 1 to 4 NVIDIA DGX Sparks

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
