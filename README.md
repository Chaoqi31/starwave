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
_recent 3,916 repos  2026-12-09..2026-12-23  stars>=40 · baseline 5,083 repos  2026-10-10..2026-12-08  stars>=150 · generated 2026-12-23 13:53 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, desktop-agent, freefall, 1 more) | 24 | 24 | 54.3k | 7.1k/d | 3.6k/d | ▁▁▁▁▁▁▇█▅▄▃▃▃▃ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 11 | 8 | 38.3k | 6.8k/d | 4.4k/d | ▁▁▁▁▁▁▁▁▁█▇▅▃▂ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 32 | 32 | 11.7k | 2.7k/d | 1.1k/d | ▁▁▁▁▁▃▄▄▇▇▄▁▃█ | 2026-12-10 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 4 | **dchai** (+dchai.in, unrestricted) | 6 | 6 | 8.6k | 1.3k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▃▁▁▂█▁ | 2026-12-15 | [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) |
| 5 | **engineers** (+siemens-nx) | 44 | 43 | 11.3k | 1.3k/d | 288/d | ▁▁▁▁▁▇█▇▄▄▃▂▂▂ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 6 | **cve-2026-142748** (+nemesiis, asp, asp.net, iis, cve-2026-105519) | 11 | 9 | 2.1k | 628/d | 182/d | █▅▃▂▂▁▁▁▁▁▁▃▄▂ | 2026-12-09 | [cicinauramaya/NemesIIS-Mitigation](https://github.com/cicinauramaya/NemesIIS-Mitigation) |
| 7 | **sample** (+identity-verification, faceonlive, sample-code, biometrics, liveness, 15 more) | 33 | 26 | 3.7k | 597/d | 139/d | ▄▁▁▁▁▁▃▃▄█▄▂▃▁ | 2026-12-09 | [tc3lik/tracktion-biotek-3](https://github.com/tc3lik/tracktion-biotek-3) |
| 8 | **ai-jailbreak** | 8 | 8 | 1.2k | 505/d | 285/d | ▁▁▁▁▂▁▁▁▁▁▁▁▂█ | 2026-12-09 | [Carm1ne6/jailbreak-every-ai](https://github.com/Carm1ne6/jailbreak-every-ai) |
| 9 | **gpt-6.3** | 10 | 10 | 3.7k | 417/d | 164/d | ▁▁▆█▆▄▃▆▄▃▄▂▃▃ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 10 | **ensemble** (+symphonic-library, vienna-symphonic-library-vienna-imperial-2026) | 8 | 8 | 2.9k | 366/d | 0/d | ▁▁▁▁▁▁▁▃██▅▁▁▁ | 2026-12-14 | [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 164 more) | 433 | 433 | 107.6k | 12.2k/d | 5/d | ▁▁▁▁▁▇███▆▄▁▁▁ | 2026-12-09 | [mergesun2005/arturia-efx-fragments](https://github.com/mergesun2005/arturia-efx-fragments) | flat-stars |
| 2 | **autofarm** (+pastebin, scripthub, automates, automate, script-gui, 33 more) | 148 | 148 | 8.0k | 7.1k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▂▁▁▁█ | 2026-12-09 | [JORZ13/practical-basketball-mod-menu](https://github.com/JORZ13/practical-basketball-mod-menu) | same-day, flat-stars |
| 3 | **software-engineering** (+wondershare, windows-app, setup, install, apply, 48 more) | 334 | 334 | 75.3k | 6.1k/d | 240/d | ▁▁▁▁▁█▅▁▁▁▁▁▁▁ | 2026-12-09 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **aax** (+audio-plugin, vst, distortion, saturation, vst3, 126 more) | 172 | 172 | 35.5k | 3.9k/d | 55/d | ▁▁▁▁▁▇█▇▃▂▂▁▁▁ | 2026-12-09 | [Leafbranchcore1991/native-instruments-supercharger-gt](https://github.com/Leafbranchcore1991/native-instruments-supercharger-gt) | same-day, flat-stars |
| 5 | **virtual-instrument** (+composers, desktop-tools, orchestral, strings, percussion, 145 more) | 93 | 93 | 26.4k | 3.2k/d | 18/d | ▁▁▁▁▁▄▅▆█▇▅▁▁▁ | 2026-12-14 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 6 | **beginners** (+tips, initial, tricks, ehancements, unity-3d, 24 more) | 84 | 84 | 25.2k | 3.0k/d | 28/d | ▁▁▁▁▁▃▄▅██▅▁▁▁ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | flat-stars |
| 7 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 65 more) | 245 | 187 | 16.3k | 2.4k/d | 193/d | ▁▁▁▁▁▁▄▃▁█▃▂▁▁ | 2026-12-15 | [AndyDufresne422/rut-validator-chile-js](https://github.com/AndyDufresne422/rut-validator-chile-js) | near-duplicate, same-day, flat-stars |
| 8 | **keyless** (+luau-executor, executor) | 31 | 31 | 1.7k | 1.5k/d | 504/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-12 | [masterhej/cybercenter](https://github.com/masterhej/cybercenter) | same-day |
| 9 | **mesher** (+fea, cfd, portable, dassault, catia, 34 more) | 64 | 64 | 12.6k | 1.3k/d | 0/d | ▁▁▁▁▁▇█▇▂▁▁▁▁▁ | 2026-12-13 | [Zeynepm696/terragen-4-creative](https://github.com/Zeynepm696/terragen-4-creative) | flat-stars |
| 10 | **producers** (+beginner-biotek-2, tracktion-biotek-2-tutorial, native-instruments-komplete, dawesome, tracktion-music-production-pc-install, 1 more) | 35 | 35 | 10.3k | 1.2k/d | 53/d | ▁▁▁▁▁▃▄▅██▅▁▁▁ | 2026-12-10 | [Limaramon/reason-studios-reason](https://github.com/Limaramon/reason-studios-reason) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 24 repos, 54.3k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 41.2k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 5.7k★ Native Rust alternative to OpenAI Skydive (~14-17 MB) for Linux, macOS & Window…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.4k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 926★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) 656★ Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows an…

</details>

<details><summary><b>rattle</b>: 11 repos, 38.3k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 32.1k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 3.3k★ A 3D modeling, lighting and rendering engine for AI agents. One 1.16 MB file, n…
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.4k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 378★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 313★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…

</details>

<details><summary><b>designers</b>: 32 repos, 11.7k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 3.3k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 672★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [Crafthub261/output-analog-brass-and-winds](https://github.com/Crafthub261/output-analog-brass-and-winds) 395★ Output Analog Brass And Winds; sample-based brass and wind instrument plugin fo…
- [BhaveshAslan19/ohm-studio-pro](https://github.com/BhaveshAslan19/ohm-studio-pro) 394★ Ohm Studio Pro; modular synth and effects rack for native Windows audio product…

</details>

<details><summary><b>dchai</b>: 6 repos, 8.6k stars</summary>

- [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) 2.2k★ Anime AI image & video generator: create anime characters, chat with them and g…
- [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) 1.7k★ Uncensored AI image & video generator for adults (18+). Design a realistic or a…
- [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) 1.7k★ AI girlfriend photo & video generator: create your own AI girlfriend or boyfrie…
- [erlansandi76/AI-Futa-Manhwa-Generator](https://github.com/erlansandi76/AI-Futa-Manhwa-Generator) 1.3k★ Uncensored AI futa & manhwa character generator: trans and futa-style adult cha…
- [arkanapatrick/AI-Waifu-Generator](https://github.com/arkanapatrick/AI-Waifu-Generator) 1.3k★ AI waifu generator: create an anime girlfriend (or husbando) who chats, remembe…

</details>

<details><summary><b>engineers</b>: 44 repos, 11.3k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.6k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) 895★ PDD Kit makes formal verification practical for software engineers by giving co…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 402★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …
- [victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d](https://github.com/victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d) 395★ Vienna Mir Pro 3D; 3D room simulation and spatialization engine for Windows; mu…
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 392★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…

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
