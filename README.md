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
_recent 3,950 repos  2026-12-11..2026-12-25  stars>=40 · baseline 5,152 repos  2026-10-12..2026-12-10  stars>=150 · generated 2026-12-25 13:53 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, skydive, openai-skydive, freefall, desktop-agent, 1 more) | 19 | 19 | 57.5k | 6.0k/d | 2.6k/d | ▁▁▁▁▇█▅▄▃▃▃▃▂▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 14 | 11 | 40.8k | 5.3k/d | 1.6k/d | ▁▁▁▁▁▁▁█▇▅▃▂▂▂ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **designers** (+imperia, polyphonic, areia, audio-imperia, audio-imperia-areia-review, 9 more) | 62 | 62 | 25.3k | 4.8k/d | 4.8k/d | ▁▁▁▂▂▃▄▃▂▁▂▄▇█ | 2026-12-13 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 4 | **extract** (+extract-and-run, audio-converter, audio-extraction, audio-extractor, extract-audio-from-video, 32 more) | 31 | 21 | 2.3k | 1.1k/d | 456/d | ▁▁▁▂▂▁▁▁▁▁▆▁▆█ | 2026-12-11 | [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) |
| 5 | **alternatives** (+uxp) | 14 | 14 | 6.2k | 703/d | 812/d | ▁▁▁▃▄▄▅▅▄▂▂▂▇█ | 2026-12-13 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| 6 | **ai-jailbreak** | 6 | 6 | 2.9k | 698/d | 885/d | ▁▁▁▁▁▁▁▁▁▁▁▅█▇ | 2026-12-11 | [vunokfertoas/codex-jailbreak](https://github.com/vunokfertoas/codex-jailbreak) |
| 7 | **v4.2.0** | 5 | 5 | 1.1k | 558/d | 369/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-23 | [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) |
| 8 | **coregold** (+vcc, usdt, usdt-checkout, builders, visa, 8 more) | 51 | 41 | 4.0k | 349/d | 192/d | ▄▃▁▄▆█▅▄▂▁▇▃▅▁ | 2026-12-11 | [Web-lake/clo-enterprise-2026](https://github.com/Web-lake/clo-enterprise-2026) |
| 9 | **scripting** | 9 | 9 | 3.0k | 306/d | 356/d | ▁▁▁▄▅▅▅▆▃▁▁▁▆█ | 2026-12-13 | [jacquelinerocha24/manifold](https://github.com/jacquelinerocha24/manifold) |
| 10 | **vodka** | 10 | 10 | 2.3k | 287/d | 274/d | ▁▃▃▆▄▄▅▃▄▃▃▅▇█ | 2026-12-11 | [recompdev/tequila](https://github.com/recompdev/tequila) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, beginners, tips, pro-tools-audio, wuthering, 656 more) | 988 | 987 | 325.5k | 55.0k/d | 56.9k/d | ▁▁▁▃▃▃▃▃▂▁▁▁▇█ | 2026-12-11 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, flat-stars |
| 2 | **aax** (+audio-plugin, vst, mastering, vst3, au-plugin, 153 more) | 206 | 206 | 75.4k | 10.1k/d | 13.8k/d | ▁▁▁▃▄▄▂▂▁▁▁▁▇█ | 2026-12-13 | [dmitrygroup/madrona-labs-aalto](https://github.com/dmitrygroup/madrona-labs-aalto) | near-duplicate, same-day, flat-stars |
| 3 | **premium** (+latest, comparison, complete, gpt-3, features, 10 more) | 72 | 72 | 23.1k | 4.5k/d | 5.2k/d | ▁▁▁▂▃▂▂▁▁▁▁▁▇█ | 2026-12-11 | [Bulentchowdhury/netbox](https://github.com/Bulentchowdhury/netbox) | flat-stars |
| 4 | **developers** (+suites, neovim) | 64 | 64 | 19.1k | 3.9k/d | 4.3k/d | ▁▁▁▂▂▂▂▂▁▁▁▁▇█ | 2026-12-11 | [merge-online/sql-prompt-11](https://github.com/merge-online/sql-prompt-11) | flat-stars |
| 5 | **virtual-instrument** (+composers, desktop-tools, portable, percussion, strings, 123 more) | 79 | 79 | 31.2k | 3.1k/d | 3.2k/d | ▁▁▁▄▅▆▇▇▄▁▁▁▇█ | 2026-12-13 | [simsekmason/east-west-voices-of-opera](https://github.com/simsekmason/east-west-voices-of-opera) | near-duplicate, same-day, flat-stars |
| 6 | **autofarm** (+pastebin, scripthub, automates, auto-farm, roblox, 16 more) | 128 | 128 | 6.5k | 3.0k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-18 | [JORZ13/practical-basketball-mod-menu](https://github.com/JORZ13/practical-basketball-mod-menu) | same-day, flat-stars |
| 7 | **mesher** (+demo, fea, cfd, ansys, maya-plugin, 18 more) | 74 | 74 | 29.7k | 2.6k/d | 4.8k/d | ▁▁▁▄▅▅▂▁▁▁▁▁▆█ | 2026-12-13 | [Craftloophill/3df-zephyr](https://github.com/Craftloophill/3df-zephyr) | flat-stars |
| 8 | **arturia** (+dx7, arturia-keylab, keylab, setup-arturia-v-collection, pigments, 19 more) | 36 | 36 | 11.0k | 2.5k/d | 2.3k/d | ▁▁▁▁▁▂▃▃▂▁▁▁▇█ | 2026-12-14 | [studioeastpatch/arturia-analog-lab-pro](https://github.com/studioeastpatch/arturia-analog-lab-pro) | same-day, flat-stars |
| 9 | **vintage** (+vcv, vcv-rack-plugins, softube-collection, arturia-minifuse, minifuse, 2 more) | 34 | 34 | 9.9k | 2.5k/d | 2.4k/d | ▁▁▁▂▂▂▂▂▂▁▁▁▇█ | 2026-12-14 | [p4ulsolutions441/softube-fet-compressor-mkii](https://github.com/p4ulsolutions441/softube-fet-compressor-mkii) | same-day, flat-stars |
| 10 | **saturation** (+analog, softube-tsar-1-reverb-sound-design, grit, windows-app, obsession, 1 more) | 32 | 32 | 9.9k | 2.2k/d | 2.4k/d | ▁▁▁▂▂▂▁▁▁▁▁▁▇█ | 2026-12-13 | [emilymedia/slate-digital-virtual-console-collection](https://github.com/emilymedia/slate-digital-virtual-console-collection) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 19 repos, 57.5k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 43.3k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.3k★ Native Rust alternative to OpenAI Skydive (<= 21 MiB) for Linux, macOS & Window…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.5k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.1k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [starixs/StarDive](https://github.com/starixs/StarDive) 791★ 用中文语音控制 Mac 和 Windows。StarDive 基于字节跳动 Seed 和阿里通义千问，优化了中文语音识别、屏幕理解与桌面操作。你可以让它指出按…

</details>

<details><summary><b>rattle</b>: 14 repos, 40.8k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 33.2k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 4.0k★ A 3D modeling, lighting and rendering engine for AI agents. One 1.25 MB file, n…
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.6k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 515★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 390★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 62 repos, 25.3k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 4.5k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 682★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [pramodsystems255/autodesk-moldflow-insight-2026](https://github.com/pramodsystems255/autodesk-moldflow-insight-2026) 414★ For plastics engineers and mold designers, Autodesk Moldflow Insight 2026 is th…
- [ning-trivedi/audio-imperia-jaeger](https://github.com/ning-trivedi/audio-imperia-jaeger) 411★ Audio Imperia Jaeger; orchestral sample library for cinematic scoring; epic str…
- [ikennamitchell1709/lightwright](https://github.com/ikennamitchell1709/lightwright) 408★ Lightwright; entertainment lighting documentation for the Windows desktop; fixt…

</details>

<details><summary><b>extract</b>: 31 repos, 2.3k stars</summary>

- [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) 335★ A local Python web scraper for your terminal or AI assistant. Extract JSON and …
- [alamrayan626-coder/winzip-pro-utility](https://github.com/alamrayan626-coder/winzip-pro-utility) 223★ Compress folders into AES-256 encrypted archives — preview and batch-extract mu…
- [Holemocompute/gta-5-custom-radio-station](https://github.com/Holemocompute/gta-5-custom-radio-station) 68★ GTA 5 Custom Radio Station toolkit: extract-and-run x64 package, hot-reload con…
- [NinjaSeaBreak/gta-6-texture-pack](https://github.com/NinjaSeaBreak/gta-6-texture-pack) 67★ GTA 6 Texture Pack portable package focused on clean installs, independent prof…
- [Portalauglide/minecraft-mod-pack-installer](https://github.com/Portalauglide/minecraft-mod-pack-installer) 67★ Minecraft Mod Pack Installer toolkit: extract-and-run x64 package, hot-reload c…

</details>

<details><summary><b>alternatives</b>: 14 repos, 6.2k stars</summary>

- [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) 1.6k★ Free, open-source app store and package manager for Rust apps. Includes an MCP …
- [egoryadav/linuxcnc](https://github.com/egoryadav/linuxcnc) 414★ Controls CNC mills, lathes and routers from G-code with real-time motion planni…
- [Birdfreenorth1994/simplify3d](https://github.com/Birdfreenorth1994/simplify3d) 403★ Slices, supports and prepares 3D print jobs with multi-extruder and variable se…
- [diasduc1997/pctex](https://github.com/diasduc1997/pctex) 402★ Pctex is a Windows text editor that opens very large files quickly and lets you…
- [henderson5achin77/solidcam](https://github.com/henderson5achin77/solidcam) 396★ For CNC machinists and CAM programmers, Solidcam is the Windows CAM system that…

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
