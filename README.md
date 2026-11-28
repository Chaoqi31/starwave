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
_recent 2,895 repos  2026-11-14..2026-11-28  stars>=40 · baseline 4,707 repos  2026-09-15..2026-11-13  stars>=150 · generated 2026-11-28 15:35 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **desktop-application** | 7 | 7 | 8.2k | 7.0k/d | 1.8k/d | ▁▁▁▁▁▁▁▁▁▁▂▁▁█ | 2026-11-23 | [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) |
| 2 | **utility** (+customizer, organizer, pubg) | 49 | 49 | 11.2k | 5.1k/d | 1.4k/d | ▁▁▁▁▁▂▁▁▁▁▅▁▁█ | 2026-11-15 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) |
| 3 | **streamlined** | 14 | 14 | 2.4k | 1.6k/d | 390/d | ▁▁▁▁▁▂▁▁▁▁▁▁▁█ | 2026-11-17 | [ahmed-bd-noor/monerooceanminer-utility](https://github.com/ahmed-bd-noor/monerooceanminer-utility) |
| 4 | **gta6** (+gta, gta-vi, leonida, gta-6, gtavi, 2 more) | 23 | 22 | 4.5k | 1.1k/d | 730/d | ▁▁▁▁▂▂▂▂▃▅▆▅█▆ | 2026-11-14 | [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) |
| 5 | **video-converter** | 5 | 5 | 3.9k | 938/d | 436/d | ▁▁▁▁▁▁▁▁▁▁█▁▁▅ | 2026-11-23 | [umbradev315/ffmpeg-video-audio-converter](https://github.com/umbradev315/ffmpeg-video-audio-converter) |
| 6 | **community-built** | 6 | 6 | 1.3k | 841/d | 209/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) |
| 7 | **riemann** (+alp, hypothesis) | 10 | 10 | 4.3k | 835/d | 679/d | ▁▁▁▁▁▁▆▄▄▃▃█▆▅ | 2026-11-20 | [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) |
| 8 | **macro** | 8 | 8 | 1.6k | 755/d | 246/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-14 | [gwlf81/dragonwilds-build-blueprints-mod](https://github.com/gwlf81/dragonwilds-build-blueprints-mod) |
| 9 | **modders** | 5 | 5 | 1.1k | 630/d | 175/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [avijieetturjo/bhop-browser-game](https://github.com/avijieetturjo/bhop-browser-game) |
| 10 | **cat** | 7 | 6 | 3.5k | 607/d | 638/d | ▁▁▁▁▁▁▁▁▄▅▆▇█▅ | 2026-11-21 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **patcher** (+windows-10, portable, setup, windows-11, suite, 10 more) | 237 | 234 | 47.8k | 47.6k/d | 15.8k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-17 | [lindawu10389/stable-cascade-stage-a-pro-patcher-installer](https://github.com/lindawu10389/stable-cascade-stage-a-pro-patcher-installer) | same-day, flat-stars |
| 2 | **cheats** (+trainer, cheat, menu, mod, rob, 5 more) | 164 | 162 | 33.3k | 32.3k/d | 10.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-23 | [gigarectorpulse/Universal-Gaming-Hub](https://github.com/gigarectorpulse/Universal-Gaming-Hub) | same-day, flat-stars |
| 3 | **roblox-script** (+farm, roblox, scr, auto, scri, 4 more) | 149 | 143 | 29.8k | 29.8k/d | 9.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-27 | [tylerk9406/forsaken-roblox-script](https://github.com/tylerk9406/forsaken-roblox-script) | near-duplicate, same-day, flat-stars |
| 4 | **roblox-executor** (+executor, luau, roblox) | 30 | 30 | 5.9k | 5.9k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-27 | [ewabennett38892/xeno-luau-ide](https://github.com/ewabennett38892/xeno-luau-ide) | near-duplicate, same-day |
| 5 | **community-driven** | 27 | 27 | 5.7k | 3.4k/d | 948/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-26 | [shravanxx/signal-ai-chatbot](https://github.com/shravanxx/signal-ai-chatbot) | same-day, flat-stars |
| 6 | **enhancement** (+frame-generation, dlss5) | 16 | 16 | 6.4k | 2.8k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▂▂▂█ | 2026-11-15 | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | same-day |
| 7 | **hack** | 16 | 16 | 3.2k | 1.9k/d | 542/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-25 | [sinra77/among-us-offline-source-code](https://github.com/sinra77/among-us-offline-source-code) | same-day |
| 8 | **shape** | 17 | 17 | 3.1k | 1.6k/d | 522/d | ▁▁▁▁▁▂▁▁▁▁▁▁▁█ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | same-day |
| 9 | **modular** | 13 | 13 | 2.3k | 1.3k/d | 376/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-15 | [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) | same-day |
| 10 | **coregold** (+vcc, usdt, applepay, visa, avs, 17 more) | 96 | 88 | 8.5k | 1.3k/d | 1.3k/d | ▁▁▂▁▂▃▃▁▂▆▅█▆▅ | 2026-11-14 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>desktop-application</b>: 7 repos, 8.2k stars</summary>

- [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) 1.4k★ Fast, free Windows image viewer with photo browsing, editing, folder management…
- [quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor) 1.4k★ Free open-source Windows PDF editor to merge, split, rotate, crop, reorder and …
- [peak85-sketch/stardew-valley-mod-manager](https://github.com/peak85-sketch/stardew-valley-mod-manager) 1.4k★ Free open-source Stardew Valley mod manager for Windows with SMAPI support, mod…
- [nocta1554/windows-video-downloader-gui](https://github.com/nocta1554/windows-video-downloader-gui) 1.3k★ Free open-source Windows video downloader GUI for YouTube and 1,000+ websites, …
- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.3k★ Free open-source Windows laptop fan control software with custom cooling profil…

</details>

<details><summary><b>utility</b>: 49 repos, 11.2k stars</summary>

- [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) 1.3k★ Free open-source Windows clipboard manager with searchable history, image previ…
- [solv4626/steam-achievement-manager-windows](https://github.com/solv4626/steam-achievement-manager-windows) 1.2k★ Free open-source Steam Achievement Manager for Windows to manage game achieveme…
- [umbra0688/windows-clipboard-manager-sync](https://github.com/umbra0688/windows-clipboard-manager-sync) 214★ Free open-source Windows clipboard manager with searchable history, smart colle…
- [sumitganiger757-web/genesis-miner](https://github.com/sumitganiger757-web/genesis-miner) 212★ Genesis Miner: Pre-Configured Secure Desktop Utility Deployment Environment
- [Bola123456/fortnite-skin-changer](https://github.com/Bola123456/fortnite-skin-changer) 211★ Fortnite Skin Changer: Customize and Preview Rare Skins Locally

</details>

<details><summary><b>streamlined</b>: 14 repos, 2.4k stars</summary>

- [ahmed-bd-noor/monerooceanminer-utility](https://github.com/ahmed-bd-noor/monerooceanminer-utility) 212★ MoneroOceanMiner Utility: Streamlined Node Configuration Performance Tuning
- [RYukiii/appointease-appointment-system](https://github.com/RYukiii/appointease-appointment-system) 211★ Appointease Appointment System: Streamlined Booking Platform with Admin Dashboa…
- [mmrdaveloper-ui/aion-2-prompt-engineering](https://github.com/mmrdaveloper-ui/aion-2-prompt-engineering) 211★ Aion 2 Prompt Engineering automation script for streamlined setup and prompt wo…
- [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) 211★ Community-friendly TikTok Reporting Bot for streamlined appeals and violation r…
- [i40396379-dotcom/whalefeed-utility](https://github.com/i40396379-dotcom/whalefeed-utility) 210★ Whalefeed Utility: Cross-Platform Desktop Toolkit for Streamlined Workflow Auto…

</details>

<details><summary><b>gta6</b>: 23 repos, 4.5k stars</summary>

- [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) 858★ Curated list of open-source GTA VI (GTA 6) reverse engineering tools, RAGE 9 / …
- [LooperSalty/AnyXboxX](https://github.com/LooperSalty/AnyXboxX) 550★ AnyXboxX — prototype d'émulateur Xbox Series X (HLE du GDK sur Unicorn)
- [HSgod/ps5-fpsunlocker-gta6](https://github.com/HSgod/ps5-fpsunlocker-gta6) 513★ Unlock FPS on Grand Theft Auto VI for jailbroken PS5 [.elf]
- [vuyp/gta6-pc-race](https://github.com/vuyp/gta6-pc-race) 392★ Automatically maintained tracking site for PC ports of the GTA VI Xbox Build. T…
- [pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS) 336★ Attempting to run GTA VI on macOS.

</details>

<details><summary><b>video-converter</b>: 5 repos, 3.9k stars</summary>

- [umbradev315/ffmpeg-video-audio-converter](https://github.com/umbradev315/ffmpeg-video-audio-converter) 1.3k★ Free open-source FFmpeg GUI for Windows to convert video and audio, batch proce…
- [kai415-debug/ffmpeg-video-audio-converter](https://github.com/kai415-debug/ffmpeg-video-audio-converter) 1.1k★ Free Windows FFmpeg GUI for video and audio conversion, batch transcoding, and …
- [Nebula4207/av1-video-encoder-gui](https://github.com/Nebula4207/av1-video-encoder-gui) 1.1k★ Free Windows AV1 video encoder GUI for aomenc, rav1e, SVT-AV1, NVENC, Quick Syn…
- [ArcheonX/youtube-downloader](https://github.com/ArcheonX/youtube-downloader) 207★ YouTube Downloader: Visual Media Workflow for Creators
- [Ehopatoo/capcut-pro-banorin-video-editor](https://github.com/Ehopatoo/capcut-pro-banorin-video-editor) 81★ Capcut Pro Banorin Video Editor provides a video editing workspace for timeline…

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
