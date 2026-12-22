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
_recent 3,967 repos  2026-12-07..2026-12-21  stars>=40 · baseline 5,133 repos  2026-10-08..2026-12-06  stars>=150 · generated 2026-12-21 15:29 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **rattle** | 8 | 6 | 33.1k | 9.1k/d | 10.4k/d | ▁▁▁▁▁▁▁▁▁▁▁█▇▅ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 2 | **voice-control** (+skydive-alternative, skydive, desktop-agent, openai-skydive, clicks) | 14 | 14 | 47.0k | 8.2k/d | 4.5k/d | ▁▁▁▁▁▁▁▁▇█▅▄▃▃ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 3 | **engineers** (+geovia, surpac, dassault-geovia-surpac-windows-11, draftsight) | 33 | 32 | 8.1k | 1.2k/d | 725/d | ▁▁▁▁▁▁▁▆█▇▅▆▄▂ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 4 | **designers** | 14 | 14 | 4.2k | 696/d | 601/d | ▁▁▁▁▁▁▁▃▃▄██▄▁ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 5 | **developers** | 17 | 16 | 3.3k | 461/d | 344/d | ▁▁▁▁▁▂▁▆▇███▆▁ | 2026-12-08 | [trungru1z8/otoy-octanerender-for-unity](https://github.com/trungru1z8/otoy-octanerender-for-unity) |
| 6 | **nemesiis** (+cve-2026-142748, iis, asp, asp.net) | 9 | 9 | 1.4k | 446/d | 65/d | ▁▁█▄▃▂▂▂▂▂▁▁▁▄ | 2026-12-08 | [cicinauramaya/NemesIIS-Mitigation](https://github.com/cicinauramaya/NemesIIS-Mitigation) |
| 7 | **gpt-6.3** | 10 | 10 | 3.4k | 437/d | 191/d | ▁▁▁▁▅█▅▃▃▅▃▃▄▂ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 8 | **terrain** | 9 | 8 | 2.0k | 414/d | 293/d | ▁▁▂▃▁▁▁▄▅▅▆█▇▅ | 2026-12-10 | [felixpy/tailfin](https://github.com/felixpy/tailfin) |
| 9 | **on1** (+on1-2026-windows) | 6 | 6 | 2.4k | 392/d | 447/d | ▁▁▁▁▁▁▁▁▁▃██▅▁ | 2026-12-15 | [ifeanyiward/on1-sky-swap-ai](https://github.com/ifeanyiward/on1-sky-swap-ai) |
| 10 | **applies** (+photographers) | 9 | 9 | 2.4k | 375/d | 374/d | ▁▁▄▁▁▁▁▂▂▃██▅▁ | 2026-12-09 | [pandeyfeng7/alien-skin-exposure-x7](https://github.com/pandeyfeng7/alien-skin-exposure-x7) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **cursorrules** (+windsurf, cursor-rules, cline, production, kit, 20 more) | 296 | 296 | 76.0k | 76.0k/d | 0/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 2026-12-21 | [falconer1340/vector-search-rag-kit](https://github.com/falconer1340/vector-search-rag-kit) | near-duplicate, same-day, flat-stars |
| 2 | **basics** (+beginner, pro-tools-audio, demo, audio-dsp, pro-audio, 78 more) | 273 | 273 | 74.2k | 11.3k/d | 8.2k/d | ▁▁▁▁▁▁▁▅▅▆█▇▅▁ | 2026-12-13 | [mergesun2005/arturia-efx-fragments](https://github.com/mergesun2005/arturia-efx-fragments) | flat-stars |
| 3 | **audio-plugin** (+vst, composers, virtual-instrument, strings, desktop-tools, 242 more) | 209 | 209 | 61.2k | 9.7k/d | 8.0k/d | ▁▁▁▁▁▁▁▃▄▅██▅▁ | 2026-12-07 | [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) | near-duplicate, same-day, flat-stars |
| 4 | **software-engineering** (+wondershare, apply, windows-app, adjust, setup, 54 more) | 343 | 336 | 77.1k | 7.6k/d | 1.1k/d | ▁▁▁▁▁▁▁█▅▁▁▁▁▁ | 2026-12-07 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 5 | **rule34xxx** (+toggle, npcs, nsfw, adult, nudity, 12 more) | 60 | 60 | 12.5k | 3.6k/d | 3.0k/d | ▁▁▁▁▁▁▁▁▁▁▂█▁▁ | 2026-12-08 | [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) | near-duplicate, same-day |
| 6 | **beginners** (+tips, tricks, initial, ehancements, unity-3d, 4 more) | 51 | 51 | 16.5k | 2.7k/d | 2.5k/d | ▁▁▁▁▁▁▁▂▃▄██▅▁ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | same-day, flat-stars |
| 7 | **identity-verification** (+kyc, liveness, veristack, anti-spoofing, liveness-detection, 31 more) | 103 | 48 | 7.5k | 2.2k/d | 2.2k/d | ▁▁▂▁▁▁▁▁▁▁▁█▂▂ | 2026-12-09 | [QazSmartVision-AI/FaceSDK-Windows-Linux](https://github.com/QazSmartVision-AI/FaceSDK-Windows-Linux) | near-duplicate, same-day, flat-stars, few-owners |
| 8 | **artists** (+portable, rendering, uxp, displacement, extendscript, 7 more) | 31 | 31 | 8.9k | 1.4k/d | 1.1k/d | ▁▁▁▁▁▁▁▄▄▅██▅▁ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 9 | **aax** (+mixing, mastering, vst3, analog-modeling, giant, 14 more) | 45 | 45 | 9.2k | 1.3k/d | 224/d | ▁▁▁▁▁▁▁██▇▃▂▂▁ | 2026-12-13 | [mohansari230/motu-digital-performer-11](https://github.com/mohansari230/motu-digital-performer-11) | same-day, flat-stars |
| 10 | **producers** (+midi, beginner-biotek-2, tracktion-outersect-2026, tracktion-biotek-2-tutorial, tracktion-music-production-pc-install, 1 more) | 16 | 16 | 5.3k | 846/d | 824/d | ▁▁▁▁▁▁▁▂▃▄██▅▁ | 2026-12-13 | [fadiegorov1/tracktion-f-em](https://github.com/fadiegorov1/tracktion-f-em) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>rattle</b>: 8 repos, 33.1k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 28.5k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 2.7k★ 3D modeling, lighting and path tracing for AI agents. One 1.11 MB file, no depe…
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.2k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 240★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [Bndrwe/andrewframes](https://github.com/Bndrwe/andrewframes) 204★ HyperFrames rewritten in 100% Rattle. Motion graphics from a text file, rendere…

</details>

<details><summary><b>voice-control</b>: 14 repos, 47.0k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 37.9k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 4.8k★ Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & m…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.3k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) 576★ Open-source alternative to OpenAI Skydive: voice-first, local-first computer-us…
- [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) 552★ The #1 fully local, free and open source alternative to OpenAI Skydive. Talk to…

</details>

<details><summary><b>engineers</b>: 33 repos, 8.1k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.5k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) 577★ PDD Kit makes formal verification practical for software engineers by giving co…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 389★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 384★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …

</details>

<details><summary><b>designers</b>: 14 repos, 4.2k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 650★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [richardyildirim/rpg-maker-unite](https://github.com/richardyildirim/rpg-maker-unite) 393★ For RPG designers building tile-based games, Rpg Maker Unite is the Windows edi…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 392★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …
- [UcheKulkarni94/cinema-4d-2025](https://github.com/UcheKulkarni94/cinema-4d-2025) 391★ Cinema 4D 2025 is 3D modeling and animation software used by motion designers t…

</details>

<details><summary><b>developers</b>: 17 repos, 3.3k stars</summary>

- [trungru1z8/otoy-octanerender-for-unity](https://github.com/trungru1z8/otoy-octanerender-for-unity) 394★ For Unity developers, Otoy OctaneRender for Unity renders scenes on the GPU and…
- [Blu3Plus87/godot-4-4](https://github.com/Blu3Plus87/godot-4-4) 390★ Godot 4 4 is a free open source game engine for 2D and 3D projects, giving deve…
- [Teresav74/lumberyard](https://github.com/Teresav74/lumberyard) 389★ For game developers building 3D titles, Lumberyard is the Windows engine that p…
- [MaxoPerf/miniperf](https://github.com/MaxoPerf/miniperf) 259★ AI deterministic performance and functional tests for developers and agents
- [antonaraujo28/gap](https://github.com/antonaraujo28/gap) 193★ For developers comparing package versions, Gap is a Windows tool that diffs two…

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
