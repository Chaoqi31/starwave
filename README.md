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
_recent 2,640 repos  2026-11-15..2026-11-29  stars>=40 · baseline 4,375 repos  2026-09-16..2026-11-14  stars>=150 · generated 2026-11-29 15:36 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **utility** (+desktop-application, swapper, deadlock, clipboard-history) | 54 | 54 | 11.8k | 3.6k/d | 2.8k/d | ▁▁▁▁▂▁▁▁▁▅▁▁██ | 2026-11-15 | [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) |
| 2 | **enhancement** (+upscaler, dlss5) | 12 | 12 | 6.1k | 1.4k/d | 1.5k/d | ▁▁▁▁▁▁▁▁▁▂▃▃█▆ | 2026-11-15 | [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) |
| 3 | **serum** (+desktop-ai, desktop-apps, hyper, desktop-files, desktop-hyper, 17 more) | 24 | 24 | 1.8k | 972/d | 437/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-11-25 | [soulioskostantinos-cloud/xfer-serum-2-helper](https://github.com/soulioskostantinos-cloud/xfer-serum-2-helper) |
| 4 | **modular** | 14 | 14 | 2.4k | 834/d | 749/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-15 | [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) |
| 5 | **mono** (+exposed, clion, goland, ides, jetbrains, 13 more) | 8 | 8 | 1.7k | 748/d | 512/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-11-25 | [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) |
| 6 | **advanced** (+izotope, ozone, izotope-desktop, izotope-rx, izotope-ozone-advanced, 12 more) | 17 | 17 | 2.1k | 620/d | 575/d | ▁▁▁▁▁▁▂▁▁▁▁▁▆█ | 2026-11-16 | [Abdelrahman-H1/photo-imaging-studio](https://github.com/Abdelrahman-H1/photo-imaging-studio) |
| 7 | **streamlined** | 10 | 10 | 1.6k | 577/d | 497/d | ▁▁▁▁▂▁▁▁▁▁▁▁██ | 2026-11-17 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 8 | **agy** | 13 | 12 | 4.1k | 572/d | 585/d | ▁▁▁▁▁▃▂▅▃▆▅▄▆█ | 2026-11-18 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) |
| 9 | **radar** (+overlay, game-overlay, statistics, game-data, game-statistics, 4 more) | 16 | 16 | 1.6k | 503/d | 337/d | ▁▁▁▁▅▁▁▂▁▂▁▂▅█ | 2026-11-17 | [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar) |
| 10 | **macro** | 5 | 5 | 817 | 295/d | 249/d | ▁▁▁▂▁▁▁▁▁▁▁▂██ | 2026-11-18 | [Maurel1902/fxdeck-fivem-controls](https://github.com/Maurel1902/fxdeck-fivem-controls) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, windows-10, setup, download, utilities, 191 more) | 341 | 339 | 28.8k | 18.5k/d | 7.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▄█ | 2026-11-15 | [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | near-duplicate, same-day, flat-stars |
| 2 | **letting** (+drums, shapes, encrypts, audiokit, reverb, 17 more) | 65 | 64 | 3.8k | 3.8k/d | 739/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-11-28 | [watsonswati500/fig-terminal-pro](https://github.com/watsonswati500/fig-terminal-pro) | same-day, flat-stars |
| 3 | **community-driven** (+community) | 29 | 29 | 5.9k | 2.3k/d | 2.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-26 | [Agenord/crypto-ai-trading-bot](https://github.com/Agenord/crypto-ai-trading-bot) | same-day, flat-stars |
| 4 | **hack** | 21 | 21 | 4.3k | 1.6k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-25 | [GameDEV-Developer/elden-ring-shadow-erdtree-trainer](https://github.com/GameDEV-Developer/elden-ring-shadow-erdtree-trainer) | same-day, flat-stars |
| 5 | **coregold** (+vcc, usdt, applepay, visa, avs, 18 more) | 96 | 88 | 8.2k | 1.1k/d | 967/d | ▁▁▁▁▃▃▁▂▆▅█▆▅▄ | 2026-11-16 | [ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc](https://github.com/ivangorbov55-web/virtual-card-usdt-qwen4-max-ernie55-hybrid-router-vcc) | near-duplicate, flat-stars |
| 6 | **shape** | 18 | 18 | 3.2k | 1.1k/d | 1.0k/d | ▁▁▁▁▂▁▁▁▁▁▁▁██ | 2026-11-18 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) | same-day |
| 7 | **rbx** (+rbx-scripts, rbxdev, scripts, confident, aura, 1 more) | 12 | 12 | 2.5k | 878/d | 843/d | ▁▁▁▁▁▁▁▁▁▁▁▁██ | 2026-11-26 | [aliamor1899-maker/bike-for-egg-enhancer](https://github.com/aliamor1899-maker/bike-for-egg-enhancer) | same-day |
| 8 | **aichecker** (+config-checker, gemeni-checker, gemini-config-checker, lim, lim-seo, 11 more) | 21 | 21 | 5.3k | 380/d | 0/d | █▁▁▁▁▁▁▁▁▁▁▁▁▁ | 2026-11-15 | [YellowLaborerMarket/Gemini-Config-Checker-](https://github.com/YellowLaborerMarket/Gemini-Config-Checker-) | near-duplicate, same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>utility</b>: 54 repos, 11.8k stars</summary>

- [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) 1.3k★ Free open-source Windows clipboard manager with searchable history, image previ…
- [solv4626/steam-achievement-manager-windows](https://github.com/solv4626/steam-achievement-manager-windows) 1.2k★ Free open-source Steam Achievement Manager for Windows to manage game achieveme…
- [ghousiadairyfood-svg/warface-desktop-utility](https://github.com/ghousiadairyfood-svg/warface-desktop-utility) 214★ Warface Desktop Utility: Cross-Platform Windows and macOS Companion Tool
- [ibtsaamshahbaz777-art/grand-theft-auto-mod](https://github.com/ibtsaamshahbaz777-art/grand-theft-auto-mod) 214★ Grand Theft Auto Mod: Single-Player Vehicle, Character and Gameplay Toolkit
- [umbra0688/windows-clipboard-manager-sync](https://github.com/umbra0688/windows-clipboard-manager-sync) 214★ Free open-source Windows clipboard manager with searchable history, smart colle…

</details>

<details><summary><b>enhancement</b>: 12 repos, 6.1k stars</summary>

- [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) 2.7k★ Antigravity 2.0 原生界面增强插件：界面汉化、类 Codex 紧凑排版与阶段汇报、上下文与缓存监控、会话分支及本地用量面板
- [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows) 1.1k★ Free AI image upscaler and photo denoiser for Windows powered by Vulkan GPU acc…
- [alztrk/opentaskbar](https://github.com/alztrk/opentaskbar) 481★ Lightweight macOS-inspired floating dock and taskbar replacement for Windows 10…
- [Zero78413/lossless-scaling-fg](https://github.com/Zero78413/lossless-scaling-fg) 213★ Lossless Scaling FG: Adaptive Frame Generation and Sharpening Workflow
- [contactbenkabour-svg/bdo-enhancement-tool](https://github.com/contactbenkabour-svg/bdo-enhancement-tool) 213★ BDO Enhancement Tool: Plan Fail Stacks and Prioritize Your Black Desert Journey

</details>

<details><summary><b>serum</b>: 24 repos, 1.8k stars</summary>

- [soulioskostantinos-cloud/xfer-serum-2-helper](https://github.com/soulioskostantinos-cloud/xfer-serum-2-helper) 212★ Serum 2 Studio Flow: Preset, Sample and Album Helper for Creative Workflows
- [anfarboy/serum-desktop-utility](https://github.com/anfarboy/serum-desktop-utility) 211★ Serum Desktop Utility: Local Project Path, Cache, and Export Folder Manager
- [Md-Ayaz911/serum-vst](https://github.com/Md-Ayaz911/serum-vst) 210★ Serum VST: Professional Wavetable Synthesizer Desktop Plugin for Audio Producti…
- [Rstewart82/xfer-serum-2](https://github.com/Rstewart82/xfer-serum-2) 62★ Xfer Serum 2: wavetable synthesizer plugin for Windows 10/11, with dual wavetab…
- [NetHighSmall01/stackblitz-desktop](https://github.com/NetHighSmall01/stackblitz-desktop) 61★ Stackblitz Desktop for Windows 10/11. Builds and previews full-stack web apps i…

</details>

<details><summary><b>modular</b>: 14 repos, 2.4k stars</summary>

- [kurabachewkebede12-eng/mgu-apps-store](https://github.com/kurabachewkebede12-eng/mgu-apps-store) 215★ MGU Apps Store: Modular Desktop Application Manager with Integrated Package Cat…
- [BoMaseko/youtube-like-bot](https://github.com/BoMaseko/youtube-like-bot) 214★ YouTube Like Bot: Modular Community Toolkit for Safe Like Testing and Growth
- [Abazerin/anka-switch-2-emulator](https://github.com/Abazerin/anka-switch-2-emulator) 213★ Anka: Windows-Based Switch 2 Emulation Engine with Modular Runtime Architecture
- [UtkarshTiwari21/modular-app-manager](https://github.com/UtkarshTiwari21/modular-app-manager) 213★ Modular App Manager: Selective App Installation with Live Builds for Windows
- [jivanjyoteayurved-arch/cat-love2d-engine](https://github.com/jivanjyoteayurved-arch/cat-love2d-engine) 212★ Cat Love2D Engine: Modular Love2D Framework with Three Architectural Tiers

</details>

<details><summary><b>mono</b>: 8 repos, 1.7k stars</summary>

- [Loris-593/notebook-fan-control-windows](https://github.com/Loris-593/notebook-fan-control-windows) 1.3k★ Free open-source Windows laptop fan control software with custom cooling profil…
- [ravimonteiro/unity-hub-6](https://github.com/ravimonteiro/unity-hub-6) 63★ Unity Hub 6: Unity project and editor management tool for Windows 10/11, with e…
- [snowgit4329/jetbrains-mps](https://github.com/snowgit4329/jetbrains-mps) 59★ Jetbrains Mps: language-oriented programming environment for Windows 10/11, wit…
- [OrtizNatal1a4/jetbrains-rustrover](https://github.com/OrtizNatal1a4/jetbrains-rustrover) 58★ Jetbrains Rustrover: Rust IDE for Windows 10/11, with borrow checker integratio…
- [scriptor-pro/luciole-mono](https://github.com/scriptor-pro/luciole-mono) 58★ Monospaced version of the Luciole typeface (for visually impaired readers), for…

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
