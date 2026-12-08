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
_recent 2,445 repos  2026-11-24..2026-12-08  stars>=40 · baseline 4,342 repos  2026-09-25..2026-11-23  stars>=150 · generated 2026-12-08 18:33 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** | 29 | 29 | 7.9k | 1.6k/d | 277/d | ▁▁▁▂▃▅▅▃▆█▂▂▂▂ | 2026-11-24 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **hack** (+aimbot, esp, readouts, tactical, valorant, 4 more) | 45 | 45 | 7.2k | 1.6k/d | 366/d | ▁▁▁▇█▁▆▂▁▂▃▁▂▄ | 2026-11-25 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 3 | **cheat** (+trainer, fling, table, counter-strike) | 18 | 18 | 3.0k | 1.1k/d | 31/d | ▁▁▁▇█▁▂▁▁▁▁▁▁▂ | 2026-11-26 | [endpoint527/cs2-external-cheat](https://github.com/endpoint527/cs2-external-cheat) |
| 4 | **victory** | 30 | 28 | 6.6k | 725/d | 309/d | ▂▂▃▄▄▄▄█▆▅▃▂▃▄ | 2026-11-24 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 5 | **ctx** | 5 | 5 | 7.1k | 720/d | 307/d | ▁▆█▅▇▅▄▃▅▄▃▃▃▃ | 2026-11-25 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) |
| 6 | **detector** | 10 | 10 | 1.4k | 569/d | 142/d | ▁▁▁▇█▁▁▁▁▁▃▁▂▇ | 2026-11-26 | [chengqing198-lang/paper-ai-detector](https://github.com/chengqing198-lang/paper-ai-detector) |
| 7 | **blockchain** (+btc, ethereum, wallet, bitcoin, transactions, 3 more) | 14 | 14 | 2.7k | 403/d | 116/d | ▁▁▁▃▄▂█▃▁▁▃▃▁▂ | 2026-11-24 | [Wangdev0/ebti](https://github.com/Wangdev0/ebti) |
| 8 | **gdk** | 5 | 5 | 3.3k | 275/d | 271/d | ▁▂▂▄▂▂▂▃█▇▇▅▅▃ | 2026-11-24 | [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) |
| 9 | **streamlined** | 10 | 10 | 1.5k | 212/d | 1/d | ▁▁▁▇█▁▃▁▁▁▄▁▁▁ | 2026-11-26 | [minaboshra933-stack/capcut-pro-lebelin-video-editor](https://github.com/minaboshra933-stack/capcut-pro-lebelin-video-editor) |
| 10 | **puzzle** | 5 | 5 | 809 | 204/d | 103/d | ▁▁▁▄▇▁█▁▂▃▂▁▇▇ | 2026-11-24 | [d3xvn/pawn](https://github.com/d3xvn/pawn) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+setup, windows-10, windows-app, download, installer, 183 more) | 400 | 395 | 107.6k | 13.4k/d | 315/d | ▁▁▁▁▄▇█▇▅▁▂▁▁▁ | 2026-11-24 | [syncproxybyte/crystaldiskinfo-pro](https://github.com/syncproxybyte/crystaldiskinfo-pro) | near-duplicate, flat-stars |
| 2 | **x64** (+sniper) | 58 | 58 | 7.9k | 3.3k/d | 376/d | ▁▁▁▂▅▇▇█▄▅▁▁▁█ | 2026-11-24 | [Fanch-hui/agy-lab](https://github.com/Fanch-hui/agy-lab) | flat-stars |
| 3 | **letting** (+shapes, encrypts, producers, drums, audiokit, 19 more) | 65 | 64 | 21.2k | 2.1k/d | 0/d | ▁▁▁▁▄███▅▁▁▁▁▁ | 2026-11-25 | [rogersgalih80/plugin-boutique-carbon-electra](https://github.com/rogersgalih80/plugin-boutique-carbon-electra) | same-day, flat-stars |
| 4 | **autofarm** (+pastebin, roblox, scripthub, on-screen, info) | 17 | 17 | 1.3k | 1.3k/d | 417/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-03 | [Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui](https://github.com/Nasirkhan725/illegal-soccer-auto-farm-macro-pc-script-gui) | same-day |
| 5 | **utility** (+swapper, skin, skins) | 54 | 54 | 8.6k | 923/d | 246/d | ▁▁▁▇█▁▂▁▂▁▂▁▂▁ | 2026-11-24 | [sidharthrajaram/walle](https://github.com/sidharthrajaram/walle) | flat-stars |
| 6 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 13 more) | 70 | 68 | 7.5k | 631/d | 164/d | ▂▄▅▅▅▅▇█▆▅▃▁▂▃ | 2026-11-24 | [KenjiIra5580/coregold-usdt-vcc-hybrid-ai-model-stack-checkout-guide](https://github.com/KenjiIra5580/coregold-usdt-vcc-hybrid-ai-model-stack-checkout-guide) | flat-stars |
| 7 | **shape** | 22 | 22 | 3.5k | 418/d | 63/d | ▁▁▁▇█▁▇▂▁▁▂▁▂▂ | 2026-11-24 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) | flat-stars |
| 8 | **modular** | 20 | 20 | 3.6k | 406/d | 47/d | ▁▁▁▇█▃▅▃▄▁▁▁▁▂ | 2026-11-25 | [pandeychloe/arturia-synthi-v](https://github.com/pandeychloe/arturia-synthi-v) | flat-stars |
| 9 | **community-driven** (+community) | 22 | 22 | 3.5k | 297/d | 4/d | ▁▁▁▇█▁▁▁▁▁▁▁▁▁ | 2026-11-26 | [aashiqkhan9568-ctrl/project-leonida-gta-vi-port](https://github.com/aashiqkhan9568-ctrl/project-leonida-gta-vi-port) | same-day, flat-stars |
| 10 | **directx-11** (+multithreading, performance-tuning, configuration, cmake, directx-12, 7 more) | 12 | 12 | 2.1k | 190/d | 0/d | ▁▁▁▁▁▁█▁▁▁▁▁▁▁ | 2026-11-27 | [venkatrice-tech/oringo-client-skyblock-dungeons-2026](https://github.com/venkatrice-tech/oringo-client-skyblock-dungeons-2026) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 29 repos, 7.9k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 3.2k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [sdk-flux-commit143/evernote-pro-2024](https://github.com/sdk-flux-commit143/evernote-pro-2024) 325★ Evernote Pro 2024: cross-platform note-taking workspace for Windows 10/11, with…
- [paulaiyer/logseq-publish](https://github.com/paulaiyer/logseq-publish) 323★ Logseq Publish: static site publishing tool for Windows 10/11, with graph expor…
- [NinjaStation/phonebox-pro](https://github.com/NinjaStation/phonebox-pro) 223★ Community fork of phonebox — turn an old Android phone into a desk panel and to…
- [Boltdiaqueduct/VoiceStudio-Local](https://github.com/Boltdiaqueduct/VoiceStudio-Local) 213★ Community fork of VoiceStudio — the fully-local, open-source ElevenLabs alterna…

</details>

<details><summary><b>hack</b>: 45 repos, 7.2k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 1.2k★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [ramarop/arc-raiders-cheat-vejalen](https://github.com/ramarop/arc-raiders-cheat-vejalen) 175★ Arc Raiders companion: live intel and combat aids in one focused tool.
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…

</details>

<details><summary><b>cheat</b>: 18 repos, 3.0k stars</summary>

- [endpoint527/cs2-external-cheat](https://github.com/endpoint527/cs2-external-cheat) 335★ CS2 Cheat — CS2 Cheat, CS2 External Cheat & Counter-Strike 2 Cheat
- [finchsyscall87/rust-cheat](https://github.com/finchsyscall87/rust-cheat) 177★ Rust Cheat — Rust Cheat, Rust External Cheat, Rust Script & Recoil ESP
- [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) 175★ See live match intel and act on it without leaving your game view.
- [SeoyeonSanders/valorant-colorbot](https://github.com/SeoyeonSanders/valorant-colorbot) 170★ Valorant Colorbot — Valorant Colorbot, Valorant Triggerbot & Valorant Cheat
- [hamidbram81-maker/zenless-zone-zero-mod-menu](https://github.com/hamidbram81-maker/zenless-zone-zero-mod-menu) 165★ Zenless Zone Zero Trainer: Mod Menu & Full Feature Set for Windows

</details>

<details><summary><b>victory</b>: 30 repos, 6.6k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.3k★ 
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 592★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 481★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 328★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…
- [NotHGM/save-garage](https://github.com/NotHGM/save-garage) 274★ Free, open-source save editor for GTA VI story mode: PS5 saves through the cons…

</details>

<details><summary><b>ctx</b>: 5 repos, 7.1k stars</summary>

- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 6.7k★ Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS runn…
- [OrangeOrcaDraws/gemini-chan-antigravity-pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) 178★ Gemini-chan native sidebar & desktop pet plugin for Google Antigravity — 29 VP9…
- [lotar/inkling-2-mini-rtx](https://github.com/lotar/inkling-2-mini-rtx) 59★ Open-source TensorFold v6h + Consensus v5.5/v3.3 local inference recipe for Ink…
- [notwitcheer/hermes-pulse](https://github.com/notwitcheer/hermes-pulse) 58★ Local, low-RAM multi-source community & social intelligence plugin for Hermes A…
- [bonellisystems/DeepSeek-V4.1-Flash-Pico-4x-DGX-Spark](https://github.com/bonellisystems/DeepSeek-V4.1-Flash-Pico-4x-DGX-Spark) 54★ DeepSeek-V4.1-Flash-1017 max-speed recipe for 4x NVIDIA DGX Spark (Pico v2 spar…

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
