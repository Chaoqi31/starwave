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
_recent 3,879 repos  2026-12-12..2026-12-26  stars>=40 · baseline 5,151 repos  2026-10-13..2026-12-11  stars>=150 · generated 2026-12-26 13:11 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **skydive-alternative** (+voice-control, skydive, openai-skydive, desktop-agent, computer-use-agent, 4 more) | 31 | 31 | 58.9k | 5.5k/d | 1.9k/d | ▁▁▁▇█▅▅▃▃▃▃▂▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **blood** (+blood-lang) | 26 | 24 | 18.6k | 5.0k/d | 3.9k/d | ▃▂▁▁▁▁▁▁▁▁▄▆▆█ | 2026-12-12 | [anomalyco/blood](https://github.com/anomalyco/blood) |
| 3 | **rattle** | 13 | 10 | 41.6k | 4.8k/d | 1.2k/d | ▁▁▁▁▁▁█▇▅▃▂▂▂▁ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 4 | **designers** (+imperia, polyphonic, areia, audio-imperia, audio-imperia-areia-review, 9 more) | 63 | 63 | 29.0k | 4.5k/d | 4.9k/d | ▁▁▂▂▃▄▃▂▁▂▄▇█▄ | 2026-12-13 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 5 | **comparison** | 26 | 26 | 10.4k | 1.6k/d | 2.1k/d | ▁▁▃▃▃▂▂▂▁▁▁▆█▆ | 2026-12-13 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| 6 | **pdf-tools** | 12 | 12 | 2.5k | 984/d | 592/d | ▁▁▂▂▂▁▁▁▁▁▁▃▄█ | 2026-12-13 | [cjia703/napa](https://github.com/cjia703/napa) |
| 7 | **addin** | 5 | 5 | 660 | 660/d | 220/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-25 | [panteroficialvzla-byte/revit-bavelin](https://github.com/panteroficialvzla-byte/revit-bavelin) |
| 8 | **scripting** | 9 | 9 | 2.3k | 578/d | 310/d | ▁▁▃▃▄▅▇▃▁▁▁▄▅█ | 2026-12-13 | [brittanycode/bricsys-bricscad](https://github.com/brittanycode/bricsys-bricscad) |
| 9 | **alternatives** (+uxp) | 10 | 10 | 5.1k | 556/d | 625/d | ▁▁▃▃▃▇▇▆▃▃▂▇█▅ | 2026-12-13 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| 10 | **v4.2.0** | 5 | 5 | 1.6k | 543/d | 540/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▄ | 2026-12-23 | [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, beginners, tips, pro-tools-audio, wuthering, 633 more) | 957 | 957 | 359.8k | 55.2k/d | 67.0k/d | ▁▁▂▃▃▃▃▂▁▁▁▇█▄ | 2026-12-12 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, flat-stars |
| 2 | **aax** (+audio-plugin, vst, mastering, vst3, au-plugin, 150 more) | 209 | 209 | 88.9k | 10.5k/d | 16.9k/d | ▁▁▃▄▄▂▂▁▁▁▁▇█▄ | 2026-12-13 | [reynoldsyaw1991/softube-weiss-eq1](https://github.com/reynoldsyaw1991/softube-weiss-eq1) | near-duplicate, same-day, flat-stars |
| 3 | **premium** (+complete, gpt-3, features, debugs, update, 2 more) | 73 | 73 | 27.6k | 4.9k/d | 6.3k/d | ▁▁▂▃▂▂▁▁▁▁▁▇█▄ | 2026-12-13 | [Ann4227/ampl](https://github.com/Ann4227/ampl) | flat-stars |
| 4 | **developers** (+neovim) | 59 | 59 | 22.0k | 3.7k/d | 5.1k/d | ▁▁▂▂▂▂▂▁▁▁▁▇█▄ | 2026-12-13 | [craftdarkred5987/keil-uvision](https://github.com/craftdarkred5987/keil-uvision) | flat-stars |
| 5 | **virtual-instrument** (+composers, desktop-tools, music-production, percussion, portable, 122 more) | 79 | 79 | 34.1k | 3.1k/d | 4.0k/d | ▁▁▄▅▅▇▆▄▁▁▁▇█▄ | 2026-12-13 | [Petersonandrea7/cinesamples-cineperc](https://github.com/Petersonandrea7/cinesamples-cineperc) | near-duplicate, same-day, flat-stars |
| 6 | **mesher** (+demo, fea, cfd, ansys, maya-plugin, 18 more) | 77 | 77 | 34.9k | 3.1k/d | 6.0k/d | ▁▁▄▅▅▂▁▁▁▁▁▆█▄ | 2026-12-13 | [JORDANLAB19/thermo-scientific-amira](https://github.com/JORDANLAB19/thermo-scientific-amira) | flat-stars |
| 7 | **vintage** (+vcv, vcv-rack-plugins, softube-vintage-amp-room-tutorial, softube-collection, arturia-minifuse, 3 more) | 36 | 36 | 12.7k | 2.6k/d | 3.0k/d | ▁▁▂▂▂▂▂▂▁▁▁▇█▄ | 2026-12-14 | [shengbrooks/softube-vintage-amp-room](https://github.com/shengbrooks/softube-vintage-amp-room) | same-day, flat-stars |
| 8 | **arturia** (+dx7, arturia-keylab, keylab, setup-arturia-v-collection, pigments, 18 more) | 36 | 36 | 13.1k | 2.4k/d | 2.7k/d | ▁▁▁▁▂▃▃▂▁▁▁▇█▄ | 2026-12-14 | [studioeastpatch/arturia-analog-lab-pro](https://github.com/studioeastpatch/arturia-analog-lab-pro) | same-day, flat-stars |
| 9 | **saturation** (+analog, softube-tsar-1-reverb-sound-design, grit, obsession, warmth, 1 more) | 33 | 33 | 12.3k | 2.3k/d | 3.0k/d | ▁▁▂▂▂▁▁▁▁▁▁▇█▄ | 2026-12-13 | [shyamplus7185/videocopilot-heat-distortion](https://github.com/shyamplus7185/videocopilot-heat-distortion) | same-day, flat-stars |
| 10 | **compressor** (+commonmark, db2, tmodloader) | 27 | 27 | 10.0k | 1.8k/d | 2.5k/d | ▁▁▂▂▂▁▁▁▁▁▁▇█▄ | 2026-12-12 | [sandfreeapp/analog-obsession-ldc](https://github.com/sandfreeapp/analog-obsession-ldc) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>skydive-alternative</b>: 31 repos, 58.9k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 44.1k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.5k★ Native Rust alternative to OpenAI Skydive (<= 21 MiB) for Linux, macOS & Window…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [starixs/StarDive](https://github.com/starixs/StarDive) 898★ 用中文语音控制 Mac 和 Windows。StarDive 基于字节跳动 Seed 和阿里通义千问，优化了中文语音识别、屏幕理解与桌面操作。你可以让它指出按…
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) 767★ Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows an…

</details>

<details><summary><b>blood</b>: 26 repos, 18.6k stars</summary>

- [anomalyco/blood](https://github.com/anomalyco/blood) 12.8k★ A stupidly fast language for building anything.
- [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) 1.7k★ A code-first film studio written in Blood
- [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) 1.2k★ A headless browser written from scratch in Blood: HTML, Markdown, screenshots, …
- [danielwh2/dormer](https://github.com/danielwh2/dormer) 426★ A deterministic rendering engine in Rust, with WebKit views and hardware media …
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 379★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…

</details>

<details><summary><b>rattle</b>: 13 repos, 41.6k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 33.4k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.2k★ A 3D modeling, lighting and rendering engine for AI agents. One small file, no …
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.7k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 603★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 393★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 63 repos, 29.0k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 4.8k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 684★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [pramodsystems255/autodesk-moldflow-insight-2026](https://github.com/pramodsystems255/autodesk-moldflow-insight-2026) 485★ For plastics engineers and mold designers, Autodesk Moldflow Insight 2026 is th…
- [ning-trivedi/audio-imperia-jaeger](https://github.com/ning-trivedi/audio-imperia-jaeger) 478★ Audio Imperia Jaeger; orchestral sample library for cinematic scoring; epic str…
- [Proxycraft116/baby-audio-transit-2](https://github.com/Proxycraft116/baby-audio-transit-2) 473★ Baby Audio Transit 2; transition effects plugin for the Windows desktop; riser …

</details>

<details><summary><b>comparison</b>: 26 repos, 10.4k stars</summary>

- [xuliang2024/lowb](https://github.com/xuliang2024/lowb) 1.3k★ AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT…
- [sthamann/awesome-open-commerce](https://github.com/sthamann/awesome-open-commerce) 492★ Open-source e-commerce platforms compared in Markdown. Agentic commerce, B2B, m…
- [duhidayat/lightkey](https://github.com/duhidayat/lightkey) 474★ Lightkey is a text prediction tool from Lightkey Implications for Windows users…
- [jacquelinerocha24/manifold](https://github.com/jacquelinerocha24/manifold) 473★ Manifold; interactive theorem proving environment for mathematics; dependent ty…
- [akosuak463/prometheus](https://github.com/akosuak463/prometheus) 472★ For DevOps teams, Prometheus is the open-source monitoring system that scrapes …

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
