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
_recent 2,920 repos  2026-11-23..2026-12-07  stars>=40 · baseline 4,318 repos  2026-09-24..2026-11-22  stars>=150 · generated 2026-12-07 19:40 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+keyless, provided, x64, autofarm, farm, 12 more) | 44 | 44 | 8.8k | 1.7k/d | 298/d | ▁▁▁▁▂▂▄▄▄▅█▂▂▂ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **hack** (+aimbot, respocket, fortnite, valorant, tactical, 10 more) | 48 | 48 | 6.7k | 829/d | 251/d | ▁▁▁▁▇█▁▆▂▄▂▃▂▂ | 2026-11-25 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 3 | **victory** (+mod-menu) | 26 | 25 | 6.0k | 753/d | 289/d | ▁▂▂▂▃▃▃▄█▆▅▃▂▃ | 2026-11-23 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 4 | **scripting** | 6 | 6 | 2.5k | 620/d | 566/d | ▁▁▁▁▃▄▂▂▂▂▁▇█▅ | 2026-11-25 | [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) |
| 5 | **detector** (+nudity) | 11 | 11 | 1.7k | 376/d | 227/d | ▁▁▁▁▇█▁▁▁▁▁▄▄▇ | 2026-11-26 | [GS-ZeroHook/ZeroHook](https://github.com/GS-ZeroHook/ZeroHook) |
| 6 | **modular** | 19 | 19 | 3.3k | 333/d | 68/d | ▁▁▁▁▇█▃▅▃▄▁▂▁▁ | 2026-11-23 | [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) |
| 7 | **mastering** (+mixing, waveshare-lcd, wavesplatform, wavesprotocol, waves-complete, 5 more) | 14 | 14 | 3.4k | 330/d | 40/d | ▁▁▁▁▄▇▇██▅▁▂▁▁ | 2026-11-25 | [riverblack639/waves-cla-76](https://github.com/riverblack639/waves-cla-76) |
| 8 | **shape** | 17 | 17 | 2.9k | 321/d | 80/d | ▁▁▁▁▆▇▁█▂▁▁▂▁▂ | 2026-11-26 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) |
| 9 | **developers** | 8 | 8 | 1.5k | 278/d | 25/d | ▁▁▁▁▁▄███▅▁▁▁▃ | 2026-11-25 | [ravimonteiro/unity-hub-6](https://github.com/ravimonteiro/unity-hub-6) |
| 10 | **poker-tools** (+holdem, poker, texas, texas-holdem) | 7 | 7 | 1.6k | 186/d | 2/d | ▁▁▁▁▁▂█▆▁▁▁▁▁▁ | 2026-11-28 | [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, setup, windows-10, download, installer, 152 more) | 418 | 416 | 107.5k | 12.1k/d | 4.8k/d | ▁▁▁▁▁▄▇█▇▅▁▅▁▁ | 2026-11-23 | [Buggo404/RID-Uninstaller](https://github.com/Buggo404/RID-Uninstaller) | near-duplicate, flat-stars |
| 2 | **windows-x64** (+module-loader, configuration, portable-app, local-settings, script-hub, 53 more) | 94 | 76 | 9.4k | 7.1k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▅▁▆█ | 2026-11-26 | [gwlf81/dragonwilds-build-blueprints-mod](https://github.com/gwlf81/dragonwilds-build-blueprints-mod) | near-duplicate, flat-stars |
| 3 | **letting** (+shapes, producers, encrypts, audiokit, audio-dsp, 24 more) | 65 | 64 | 21.2k | 2.3k/d | 0/d | ▁▁▁▁▁▄███▅▁▁▁▁ | 2026-11-25 | [rogersgalih80/plugin-boutique-carbon-electra](https://github.com/rogersgalih80/plugin-boutique-carbon-electra) | same-day, flat-stars |
| 4 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 25 more) | 143 | 114 | 13.3k | 1.4k/d | 353/d | ▂▂▄▄▄▄▄▇█▇▇▄▁▂ | 2026-11-23 | [alanautofin-a11y/coregold-usdt-vcc-apple-ecosystem-apple-pay-setup-guide](https://github.com/alanautofin-a11y/coregold-usdt-vcc-apple-ecosystem-apple-pay-setup-guide) | near-duplicate, flat-stars |
| 5 | **utility** (+deadlock) | 59 | 59 | 8.5k | 1.1k/d | 398/d | ▁▁▁▁▇█▁▂▁▂▁▂▁▂ | 2026-11-24 | [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) | flat-stars |
| 6 | **roblox-executor** (+keyless, keyless-executor, luau-executor, attach-executor, executor-2026, 14 more) | 17 | 17 | 1.1k | 737/d | 112/d | ▁▁▁▁▁▁▁▁▁██▁▄█ | 2026-12-02 | [HunterBrawler/Matcha-External-Executor-PC](https://github.com/HunterBrawler/Matcha-External-Executor-PC) | near-duplicate |
| 7 | **desktop-ai** (+desktop-apps, desktop-files, desktop-hyper, serum, desktop-serum, 14 more) | 22 | 22 | 6.7k | 720/d | 0/d | ▁▁▁▁▁▄███▅▁▁▁▁ | 2026-11-25 | [script-lab-true-35/bruno-desktop-pro](https://github.com/script-lab-true-35/bruno-desktop-pro) | flat-stars |
| 8 | **cheat** (+trainer, fling, rob, table, assist) | 32 | 32 | 3.2k | 577/d | 78/d | ▁▁▁▁▇█▁▂▂▄▂▂▁▂ | 2026-11-24 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | flat-stars |
| 9 | **rpocket** (+modded) | 49 | 49 | 2.2k | 437/d | 0/d | ▁▁▁▁▁▁▁▁▁█▁▁▁▁ | 2026-12-02 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | near-duplicate, same-day, flat-stars |
| 10 | **grand-theft-auto-6** (+graphics-optimization, gta6-download, gta6-leonida, gta6-pc, gta6-pc-port, 15 more) | 13 | 11 | 1.5k | 411/d | 375/d | ▁▁▁▁▁▁▁▁▁▃▂█▃▁ | 2026-12-02 | [ArcherEsteem/GTA6-Vice-City-PC-Port](https://github.com/ArcherEsteem/GTA6-Vice-City-PC-Port) | near-duplicate, same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 44 repos, 8.8k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.0k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [sdk-flux-commit143/evernote-pro-2024](https://github.com/sdk-flux-commit143/evernote-pro-2024) 325★ Evernote Pro 2024: cross-platform note-taking workspace for Windows 10/11, with…
- [paulaiyer/logseq-publish](https://github.com/paulaiyer/logseq-publish) 323★ Logseq Publish: static site publishing tool for Windows 10/11, with graph expor…
- [NinjaStation/phonebox-pro](https://github.com/NinjaStation/phonebox-pro) 218★ Community fork of phonebox — turn an old Android phone into a desk panel and to…
- [Boltdiaqueduct/VoiceStudio-Local](https://github.com/Boltdiaqueduct/VoiceStudio-Local) 211★ Community fork of VoiceStudio — the fully-local, open-source ElevenLabs alterna…

</details>

<details><summary><b>hack</b>: 48 repos, 6.7k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 1.2k★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [ramarop/arc-raiders-cheat-vejalen](https://github.com/ramarop/arc-raiders-cheat-vejalen) 175★ Arc Raiders companion: live intel and combat aids in one focused tool.
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…

</details>

<details><summary><b>victory</b>: 26 repos, 6.0k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.2k★ 
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 551★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 479★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 332★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…
- [bymsec/victory-rx580](https://github.com/bymsec/victory-rx580) 230★ VIctory fork that runs the game on GPUs without mesh shaders, tested on RX 580 …

</details>

<details><summary><b>scripting</b>: 6 repos, 2.5k stars</summary>

- [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) 1.6k★ AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent …
- [patelnoor8615/unreal-editor-fortnite](https://github.com/patelnoor8615/unreal-editor-fortnite) 328★ Unreal Editor Fortnite: game creation toolkit for Windows 10/11, with Fortnite …
- [dfdbg5/ableton-live-suite](https://github.com/dfdbg5/ableton-live-suite) 165★ Ableton Live Suite: Official Resources and Workflow Guides for Windows PC
- [jhmatts/davinci-resolve-studio](https://github.com/jhmatts/davinci-resolve-studio) 165★ DaVinci Resolve Studio: Professional Editing and Grading Toolkit for Stereoscop…
- [avijieetturjo/bhop-browser-game](https://github.com/avijieetturjo/bhop-browser-game) 164★ Bhop Browser Game: A Movement-Focused Bunny Hop Experience Built for Modders

</details>

<details><summary><b>detector</b>: 11 repos, 1.7k stars</summary>

- [GS-ZeroHook/ZeroHook](https://github.com/GS-ZeroHook/ZeroHook) 538★ Keep your games hook-free: blocks overlay DLLs, telemetry, and vendor bloat for…
- [CristianHilerio25/spam-mail-detector-ml](https://github.com/CristianHilerio25/spam-mail-detector-ml) 164★ Machine Learning Spam Mail Detection Engine for Desktop Deployment
- [vaibhav-shinde07/ai-text-detector](https://github.com/vaibhav-shinde07/ai-text-detector) 163★ Open-Source AI Text Detector for Document and Sentence-Level Content Analysis
- [fahadshaiksmd-sketch/ai-content-detectors-list](https://github.com/fahadshaiksmd-sketch/ai-content-detectors-list) 162★ AI Content Detectors List: A Research-Based Guide to Detection Tools
- [landermartin800-maker/spam-email-url-detector](https://github.com/landermartin800-maker/spam-email-url-detector) 161★ Spam Email URL Detector: Classification-Based Spam URL Detection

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
