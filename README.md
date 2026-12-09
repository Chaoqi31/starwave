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
_recent 2,027 repos  2026-11-25..2026-12-09  stars>=40 · baseline 4,420 repos  2026-09-26..2026-11-24  stars>=150 · generated 2026-12-09 21:07 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **identity-verification** (+kyc, veristack, identity, liveness, passport, 1 more) | 9 | 2 | 1.9k | 1.8k/d | 552/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-07 | [veristack-ai/face-recognition-api-javascript](https://github.com/veristack-ai/face-recognition-api-javascript) |
| 2 | **portable** (+x64, windows-x64, remappable, hotkeys, module-loader, 1 more) | 38 | 38 | 8.1k | 1.6k/d | 368/d | ▁▁▁▁▄▄▃▇█▂▂▂▃▃ | 2026-11-27 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 3 | **ctx** (+nvfp4) | 6 | 6 | 7.4k | 648/d | 307/d | ▆█▅▇▅▄▃▅▄▃▃▃▃▃ | 2026-11-25 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) |
| 4 | **victory** | 23 | 23 | 5.8k | 612/d | 262/d | ▁▂▂▃▃▄█▆▅▃▂▂▃▃ | 2026-11-26 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 5 | **utility** | 22 | 22 | 2.9k | 596/d | 297/d | ▁▁▁▁▁▇▁▅▂█▃▆▅▄ | 2026-11-27 | [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) |
| 6 | **unkernel** | 6 | 6 | 1.3k | 339/d | 266/d | ▁▁▁▁▁▁▂▂▂▃▂▄▅█ | 2026-11-28 | [Aditya1404Sal/wasmdroid](https://github.com/Aditya1404Sal/wasmdroid) |
| 7 | **qwen4** (+dflash2) | 12 | 11 | 1.4k | 307/d | 361/d | ▁▁▁▁▁▁▁▁▁▂▂▆█▇ | 2026-12-02 | [sfumato-ai/seppia](https://github.com/sfumato-ai/seppia) |
| 8 | **quantum** | 6 | 6 | 807 | 179/d | 134/d | ▁▁▁▁▁▁▁▁▄▃█▇▅▃ | 2026-12-03 | [DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe) |
| 9 | **tis** | 5 | 3 | 1.0k | 165/d | 101/d | ▂▂▁▁▁▂▁█▂▂▄▄▃▃ | 2026-11-25 | [matheusmongarde/zapflow](https://github.com/matheusmongarde/zapflow) |
| 10 | **fun** (+game-dev) | 6 | 2 | 516 | 58/d | 4/d | ▁▁▁▁▁▁▁▅█▄▁▁▁▁ | 2026-11-28 | [b8mi/tictactoe](https://github.com/b8mi/tictactoe) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **performance-tuning** (+directx-11, multithreading, win32-api, cmake, directx-12, 20 more) | 47 | 47 | 6.3k | 3.2k/d | 0/d | ▁▁▁▁▁█▁▁▁▁▁▁▁▁ | 2026-11-27 | [1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron](https://github.com/1Deadpool-g1/hyperliquid-perp-market-maker-bot-baveron) | near-duplicate, same-day, flat-stars |
| 2 | **software-engineering** (+windows-10, windows-app, utilities, windows-11, shape, 4 more) | 131 | 131 | 15.8k | 2.7k/d | 12/d | ▁▁▁▁▁▁▁▁▁█▁▁▁▁ | 2026-11-26 | [EnesKeremAYDIN/SeniorMode](https://github.com/EnesKeremAYDIN/SeniorMode) | near-duplicate, same-day, flat-stars |
| 3 | **presets** (+organizer, sensitivity, scenario, stat, playlist, 10 more) | 31 | 31 | 3.5k | 2.3k/d | 440/d | ▁▁▂▁▂▃▁▁▃▂▁▂▁█ | 2026-11-27 | [Eizovoid/gta-vi-ps5-patches](https://github.com/Eizovoid/gta-vi-ps5-patches) | flat-stars |
| 4 | **values** (+saved, save, restore, backup, profiles, 5 more) | 24 | 24 | 2.4k | 2.2k/d | 0/d | ▁▁▁▁▁█▁▁▁▁▁▁▁▁ | 2026-11-27 | [Lightmooon48/moon-sweepers-tajaren](https://github.com/Lightmooon48/moon-sweepers-tajaren) | same-day, flat-stars |
| 5 | **game-tool** (+overlay, game-overlay, raid, mmorpg) | 13 | 13 | 1.5k | 1.3k/d | 399/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-07 | [specenlahi1972/clearspan](https://github.com/specenlahi1972/clearspan) | same-day |
| 6 | **cheat** (+aimbot, rob, recoil, table, wallhack, 3 more) | 37 | 37 | 2.7k | 820/d | 72/d | ▁▁▁▁▁▆▃█▅▃▁▁▁▃ | 2026-11-27 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | near-duplicate, flat-stars |
| 7 | **digital-art** (+image-analysis, image-manipulation, photo-management, graphic-design, color-grading, 4 more) | 10 | 10 | 1.3k | 702/d | 0/d | ▁▁▁▁▁█▁▁▁▁▁▁▁▁ | 2026-11-27 | [Leandrojps7/illustrator-kalin-vector-design](https://github.com/Leandrojps7/illustrator-kalin-vector-design) | near-duplicate, same-day |
| 8 | **drunken** (+drunken-goddess-reflux, pukey, pukey-goddess-shot-trick, reflux, goddess, 2 more) | 6 | 6 | 696 | 696/d | 0/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁ | 2026-12-09 | [RockProduction25/Drunken-Goddess-Reflux-Overlay](https://github.com/RockProduction25/Drunken-Goddess-Reflux-Overlay) | near-duplicate |
| 9 | **coregold** (+vcc, usdt, visa, applepay, ustd, 23 more) | 90 | 82 | 5.4k | 663/d | 394/d | ▁▁▁▂▂▄▆▇█▄▁▃▅▃ | 2026-11-28 | [dhsakilkhan503-a11y/coregold-usdt-vcc-openai-chatgpt-shared-usage-limit-multi-workspace-guide](https://github.com/dhsakilkhan503-a11y/coregold-usdt-vcc-openai-chatgpt-shared-usage-limit-multi-workspace-guide) | flat-stars |
| 10 | **hack** (+respocket, aio, fortnite, glitch, soft) | 19 | 19 | 2.4k | 392/d | 116/d | ▁▁▁▁▁▄▃█▃▄▃▃▂▂ | 2026-11-27 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>identity-verification</b>: 9 repos, 1.9k stars</summary>

- [veristack-ai/face-recognition-api-javascript](https://github.com/veristack-ai/face-recognition-api-javascript) 239★ Node.js client and examples for the Veristack face recognition API: face verifi…
- [veristack-ai/id-document-verification-api-javascript](https://github.com/veristack-ai/id-document-verification-api-javascript) 237★ Node.js client and examples for the Veristack ID document verification API: OCR…
- [veristack-ai/.github](https://github.com/veristack-ai/.github) 236★ Public organization profile, developer documentation, community guidelines, and…
- [veristack-ai/face-recognition-api-python](https://github.com/veristack-ai/face-recognition-api-python) 236★ Python client and scripts for the Veristack face recognition API: face verifica…
- [veristack-ai/id-document-verification-api-python](https://github.com/veristack-ai/id-document-verification-api-python) 236★ Python client and scripts for the Veristack ID document verification API: OCR, …

</details>

<details><summary><b>portable</b>: 38 repos, 8.1k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.4k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [NinjaStation/phonebox-pro](https://github.com/NinjaStation/phonebox-pro) 224★ Community fork of phonebox — turn an old Android phone into a desk panel and to…
- [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) 215★ Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM p…
- [Boltdiaqueduct/VoiceStudio-Local](https://github.com/Boltdiaqueduct/VoiceStudio-Local) 214★ Community fork of VoiceStudio — the fully-local, open-source ElevenLabs alterna…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 209★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…

</details>

<details><summary><b>ctx</b>: 6 repos, 7.4k stars</summary>

- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 6.8k★ Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS runn…
- [OrangeOrcaDraws/gemini-chan-antigravity-pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) 206★ Gemini-chan native sidebar & desktop pet plugin for Google Antigravity — 29 VP9…
- [satellitedown/qwengine](https://github.com/satellitedown/qwengine) 167★ Fast C++20/CUDA NVFP4 inference engine for Qwen4-35B-A3B on Blackwell (RTX 5090…
- [lotar/inkling-2-mini-rtx](https://github.com/lotar/inkling-2-mini-rtx) 63★ Open-source TensorFold v6h + Consensus v5.5/v3.3 local inference recipe for Ink…
- [notwitcheer/hermes-pulse](https://github.com/notwitcheer/hermes-pulse) 61★ Local, low-RAM multi-source community & social intelligence plugin for Hermes A…

</details>

<details><summary><b>victory</b>: 23 repos, 5.8k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.3k★ 
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 638★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 480★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 325★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…
- [bymsec/victory-rx580](https://github.com/bymsec/victory-rx580) 270★ VIctory fork that runs the game on GPUs without mesh shaders, tested on RX 580 …

</details>

<details><summary><b>utility</b>: 22 repos, 2.9k stars</summary>

- [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) 584★ Cleans up after your coding agents like Claude Code and Codex. Entirely local u…
- [TeacherPinpoint/LocalSend](https://github.com/TeacherPinpoint/LocalSend) 212★ Open-source AirDrop alternative. Encrypted device-to-device transfers over the …
- [PalaniVenkadesan/rust-hid-mouse-recoil-script-nodarin](https://github.com/PalaniVenkadesan/rust-hid-mouse-recoil-script-nodarin) 175★ Moves your mouse to counter recoil and shows an on-screen info readout.
- [sibiselvan16-commits/robrun-fps-booster-optimizer-lag-fix-tool](https://github.com/sibiselvan16-commits/robrun-fps-booster-optimizer-lag-fix-tool) 175★ Robrun FPS booster: optimizer and lag fix tool for smoother frame delivery.
- [abderrahmanefrih51-sys/ai-ide-system-utilities-cursor-pro-v0-47-cebalin](https://github.com/abderrahmanefrih51-sys/ai-ide-system-utilities-cursor-pro-v0-47-cebalin) 174★ Modular utility toolkit for AI-assisted IDE workflows and Cursor Pro environmen…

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
