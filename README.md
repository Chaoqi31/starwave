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
_recent 3,726 repos  2026-12-08..2026-12-22  stars>=40 · baseline 5,112 repos  2026-10-09..2026-12-07  stars>=150 · generated 2026-12-22 14:07 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, openai-skydive, skydive, desktop-agent, clicks, 1 more) | 17 | 17 | 57.9k | 8.5k/d | 4.1k/d | ▁▁▁▁▁▁▁▇█▅▄▃▃▃ | 2026-12-14 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 8 | 6 | 36.0k | 7.7k/d | 7.5k/d | ▁▁▁▁▁▁▁▁▁▁█▇▅▃ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **engineers** (+nastran, siemens-nx) | 44 | 43 | 10.6k | 1.4k/d | 427/d | ▁▁▁▁▁▁▇█▇▄▄▃▂▂ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 4 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 22 | 22 | 5.9k | 850/d | 275/d | ▁▁▁▁▁▁▄▄▅██▄▁▁ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 5 | **nano-banana-3** | 6 | 3 | 7.4k | 679/d | 188/d | ▁▅█▅▂▄▄▂▂▂▂▂▂▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 6 | **tips** (+vmix-pro-broadcasting-workflow) | 12 | 12 | 3.3k | 432/d | 144/d | ▁▁▁▁▁▁▅▅▆█▇▅▁▁ | 2026-12-13 | [ForgeSkyRiver9440/vmix-pro](https://github.com/ForgeSkyRiver9440/vmix-pro) |
| 7 | **nemesiis** (+cve-2026-142748, asp, iis, asp.net) | 9 | 9 | 1.7k | 329/d | 152/d | ▁█▅▄▂▂▂▂▁▁▁▁▄▅ | 2026-12-08 | [cicinauramaya/NemesIIS-Mitigation](https://github.com/cicinauramaya/NemesIIS-Mitigation) |
| 8 | **saved** (+presets, tarkov, config-optimizer, tweaker, compared) | 29 | 29 | 2.8k | 277/d | 59/d | ▃█▁▁▆▂▁▁▂▂▃▂▁▂ | 2026-12-08 | [Rubydemir33/tidal-desktop](https://github.com/Rubydemir33/tidal-desktop) |
| 9 | **enemies** (+distance, vehicles) | 9 | 9 | 1.1k | 250/d | 0/d | ▁▂▁▁▁▂▁▁▁▁█▁▁▁ | 2026-12-09 | [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) |
| 10 | **maschine** (+native-instruments-maschine-tutorial, native-instruments, native-instruments-polyplex-tutorial, native-instruments-supercharger-tutorial) | 6 | 6 | 1.5k | 205/d | 54/d | ▁▁▁▁▁▁▆▇▇█▇▄▁▁ | 2026-12-14 | [OwlDevSnow2008/native-instruments-maschine-standalone](https://github.com/OwlDevSnow2008/native-instruments-maschine-standalone) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 140 more) | 416 | 416 | 102.6k | 13.1k/d | 3.3k/d | ▁▁▁▁▁▁▇███▇▄▁▁ | 2026-12-13 | [mergesun2005/arturia-efx-fragments](https://github.com/mergesun2005/arturia-efx-fragments) | flat-stars |
| 2 | **audio-plugin** (+virtual-instrument, vst, composers, strings, desktop-tools, 353 more) | 275 | 275 | 72.5k | 9.7k/d | 3.0k/d | ▁▁▁▁▁▁▅▆▇█▇▅▁▁ | 2026-12-09 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+wondershare, windows-app, setup, install, apply, 52 more) | 332 | 330 | 74.0k | 6.5k/d | 458/d | ▁▁▁▁▁▁█▅▁▁▁▁▁▁ | 2026-12-09 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **beginners** (+initial, tricks, ehancements, unity-3d, ansys-fluent, 17 more) | 72 | 72 | 20.4k | 2.8k/d | 1.0k/d | ▁▁▁▁▁▁▄▄▅██▅▁▁ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | flat-stars |
| 5 | **rule34xxx** (+toggle, npcs, nsfw, adult, nudity, 14 more) | 57 | 57 | 12.0k | 2.5k/d | 1.0k/d | ▁▁▁▁▁▁▁▁▁▂█▁▁▃ | 2026-12-08 | [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) | same-day |
| 6 | **aax** (+vst3, saturation, mixing, mastering, au-plugin, 29 more) | 71 | 71 | 13.8k | 1.7k/d | 58/d | ▁▁▁▁▁▁▇█▇▃▁▁▁▁ | 2026-12-13 | [NileshNavarro7528/maxon-red-giant-complete-2026](https://github.com/NileshNavarro7528/maxon-red-giant-complete-2026) | same-day, flat-stars |
| 7 | **mesher** (+fea, cfd, portable, dassault, catia, 31 more) | 63 | 63 | 12.1k | 1.5k/d | 28/d | ▁▁▁▁▁▁▇█▇▂▁▁▁▁ | 2026-12-13 | [Zeynepm696/terragen-4-creative](https://github.com/Zeynepm696/terragen-4-creative) | flat-stars |
| 8 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 19 more) | 83 | 45 | 5.6k | 1.4k/d | 360/d | ▁▁▁▁▁▁▁▁▁▁█▂▁▁ | 2026-12-18 | [AndyDufresne422/rut-validator-chile-js](https://github.com/AndyDufresne422/rut-validator-chile-js) | near-duplicate, same-day, flat-stars |
| 9 | **artists** (+keyer, pluraleyes, redgiant-vfx-chromatic-displacement-tutorial, supercomp, redgiant-knoll-light-factory-demo, 8 more) | 33 | 33 | 8.7k | 1.1k/d | 334/d | ▁▁▁▁▁▁▆▆▇█▇▅▁▁ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **audio-extraction** (+audio-extractor, extract-audio-from-video, video-audio-extractor, local-processing, offline-converter, 27 more) | 21 | 2 | 1.1k | 997/d | 330/d | ▁▂▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-09 | [Shams519/losslesscut-lenoron-video-trim](https://github.com/Shams519/losslesscut-lenoron-video-trim) | same-day, few-owners, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 17 repos, 57.9k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 39.6k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [saadkamal/opensky](https://github.com/saadkamal/opensky) 7.3k★ The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 5.2k★ Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & m…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.3k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 703★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…

</details>

<details><summary><b>rattle</b>: 8 repos, 36.0k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 31.0k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 3.0k★ 3D modeling, animation and photoreal rendering for AI agents. 189x faster than …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.3k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 350★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [Bndrwe/andrewframes](https://github.com/Bndrwe/andrewframes) 209★ HyperFrames rewritten in 100% Rattle. Motion graphics from a text file, rendere…

</details>

<details><summary><b>engineers</b>: 44 repos, 10.6k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.5k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) 780★ PDD Kit makes formal verification practical for software engineers by giving co…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 389★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 389★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …

</details>

<details><summary><b>designers</b>: 22 repos, 5.9k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 662★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [richardyildirim/rpg-maker-unite](https://github.com/richardyildirim/rpg-maker-unite) 393★ For RPG designers building tile-based games, Rpg Maker Unite is the Windows edi…
- [crawal01/adobe-substance-3d-sampler-2026](https://github.com/crawal01/adobe-substance-3d-sampler-2026) 392★ For 3D artists and material designers, Adobe Substance 3D Sampler 2026 is the W…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 392★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …

</details>

<details><summary><b>nano-banana-3</b>: 6 repos, 7.4k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.9k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 1.4k★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) 1.4k★ Turn ONE flat image into a 60fps 2.5D parallax reel with Nano Banana 3 native R…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 271★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 221★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…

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
