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
_recent 3,268 repos  2026-11-21..2026-12-05  stars>=40 · baseline 4,504 repos  2026-09-22..2026-11-20  stars>=150 · generated 2026-12-05 15:40 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+keyless) | 36 | 36 | 7.7k | 2.8k/d | 1.4k/d | ▁▁▁▁▁▁▂▂▃▄▂▄█▂ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **victory** (+gta-vi, gta-6, rdna) | 37 | 35 | 7.2k | 1.4k/d | 785/d | ▁▁▁▂▂▃▆▆▄▄█▆▆▃ | 2026-11-23 | [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) |
| 3 | **hack** (+aimbot, respocket, valorant, hacks, tactical, 12 more) | 46 | 46 | 6.2k | 976/d | 471/d | ▁▁▁▁▁▁▇█▁▇▂▄▂▃ | 2026-11-21 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 4 | **shape** | 17 | 17 | 3.1k | 400/d | 85/d | ▁▁▁▁▁▁█▇▁█▂▁▁▂ | 2026-11-21 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 5 | **blockchain** | 8 | 8 | 2.0k | 346/d | 23/d | ▁▁▁▁▁▁▃▄▂█▃▁▁▁ | 2026-11-24 | [Wangdev0/ebti](https://github.com/Wangdev0/ebti) |
| 6 | **poker-tools** (+holdem, poker, texas, texas-holdem) | 7 | 7 | 1.6k | 244/d | 0/d | ▁▁▁▁▁▁▁▂█▆▁▁▁▁ | 2026-11-28 | [CacheTherapistGrow/poker-stackbook](https://github.com/CacheTherapistGrow/poker-stackbook) |
| 7 | **streamlined** | 9 | 9 | 1.3k | 182/d | 92/d | ▁▁▁▁▁▁▇█▁▁▁▁▁▄ | 2026-11-26 | [nharif0010-debug/tiktok-reporting-bot](https://github.com/nharif0010-debug/tiktok-reporting-bot) |
| 8 | **enhancer** | 9 | 9 | 1.3k | 182/d | 59/d | ▁▁▁▁▁▁▇█▁▃▁▂▁▃ | 2026-11-26 | [permanasyidikf-sys/gta-6-vice-city-ps5-remote-play-60fps-letalan](https://github.com/permanasyidikf-sys/gta-6-vice-city-ps5-remote-play-60fps-letalan) |
| 9 | **whatsapp-bot** | 6 | 6 | 747 | 182/d | 148/d | ▁▁▁▁▁▂▂▂▁▁▄█▃▂ | 2026-11-22 | [matheusmongarde/zapflow](https://github.com/matheusmongarde/zapflow) |
| 10 | **remover** | 6 | 6 | 1.3k | 138/d | 70/d | ▁▁▁▂▂██▅▅▄▄▃▁▄ | 2026-11-22 | [xuliang2024/video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, windows-10, setup, download, installer, 522 more) | 781 | 776 | 141.6k | 25.8k/d | 12.0k/d | ▁▁▁▁▁▁▁▄▇█▇▅▁▅ | 2026-11-21 | [wesmar/wsa-next](https://github.com/wesmar/wsa-next) | near-duplicate, flat-stars |
| 2 | **letting** (+alliance, audiokit, plugin-repo, audio-dsp, audiounit, 13 more) | 57 | 56 | 18.6k | 2.7k/d | 926/d | ▁▁▁▁▁▁▁▄███▅▁▁ | 2026-11-28 | [Sanchezcatherine/hola-vpn-plus](https://github.com/Sanchezcatherine/hola-vpn-plus) | same-day, flat-stars |
| 3 | **utility** (+desktop-utility, desktop-package, swapper, windows-tools, desktop-chatgpt, 9 more) | 81 | 81 | 11.0k | 1.5k/d | 637/d | ▁▁▁▁▁▁▇█▄▃▂▃▁▃ | 2026-11-21 | [serkang913/pnpm-desktop](https://github.com/serkang913/pnpm-desktop) | flat-stars |
| 4 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 19 more) | 131 | 110 | 11.7k | 1.5k/d | 1.1k/d | ▁▁▂▂▄▄▄▅▄▇█▆▆▃ | 2026-11-23 | [keyshadougherty70-dev/coregold-usdt-vcc-openai-evaluation-edge-ai-anti-linkage-guide](https://github.com/keyshadougherty70-dev/coregold-usdt-vcc-openai-evaluation-edge-ai-anti-linkage-guide) | near-duplicate, flat-stars |
| 5 | **roblox-executor** (+executor, windows-x64, script-executor, keyless, script-hub, 19 more) | 30 | 22 | 2.8k | 1.2k/d | 806/d | ▁▁▁▁▁▁▁▁▁▂▁▂█▁ | 2026-11-27 | [funklean2023-byte/bloxstrap-roblox-fflags-2026](https://github.com/funklean2023-byte/bloxstrap-roblox-fflags-2026) | near-duplicate, same-day, flat-stars |
| 6 | **grand-theft-auto-6** (+graphics-optimization, gta6-download, gta6-leonida, gta6-pc, gta6-pc-port, 16 more) | 13 | 11 | 1.2k | 1.0k/d | 410/d | ▁▁▁▁▁▁▁▁▁▁▁▃▂█ | 2026-12-02 | [Centiwithincrucible/GTA6-Vice-City-PC-Port](https://github.com/Centiwithincrucible/GTA6-Vice-City-PC-Port) | near-duplicate, same-day |
| 7 | **rpocket** | 49 | 49 | 2.2k | 728/d | 728/d | ▁▁▁▁▁▁▁▁▁▁▁█▁▁ | 2026-12-02 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | near-duplicate, same-day, flat-stars |
| 8 | **mastering** (+waveshare-lcd, wavesplatform, wavesprotocol, loudness, wavesurfer-js, 8 more) | 23 | 23 | 3.8k | 659/d | 222/d | ▁▁▁▁▁▁▄▇▇██▅▁▄ | 2026-11-25 | [riverblack639/waves-cla-76](https://github.com/riverblack639/waves-cla-76) | flat-stars |
| 9 | **cheat** (+rob, fling, trainer, table, counter-strike) | 31 | 31 | 3.1k | 578/d | 260/d | ▂▁▁▁▁▁▇█▁▂▃▄▃▂ | 2026-11-21 | [williamhiers-hue/1delta-force-overlay-dademar](https://github.com/williamhiers-hue/1delta-force-overlay-dademar) | flat-stars |
| 10 | **boost** (+booster, lag, optimizer, stutter, wardogs, 3 more) | 20 | 20 | 3.1k | 491/d | 134/d | ▁▁▁▁▁▁██▁▆▁▂▁▃ | 2026-11-26 | [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 36 repos, 7.7k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 2.5k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [paulaiyer/logseq-publish](https://github.com/paulaiyer/logseq-publish) 323★ Logseq Publish: static site publishing tool for Windows 10/11, with graph expor…
- [NinjaStation/phonebox-pro](https://github.com/NinjaStation/phonebox-pro) 214★ Community fork of phonebox — turn an old Android phone into a desk panel and to…
- [ForceCarpenterHearth/freellmapi-hub](https://github.com/ForceCarpenterHearth/freellmapi-hub) 213★ Community fork of FreeLLMAPI — 10 billion tokens per month across 87 free LLM p…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 213★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…

</details>

<details><summary><b>victory</b>: 37 repos, 7.2k stars</summary>

- [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) 2.2k★ 
- [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified) 504★ An enhanced fork of VIctory, combining performance optimizations, improved NVID…
- [RParagon/Launcher-do-rafa](https://github.com/RParagon/Launcher-do-rafa) 477★ Launcher open-source que mantém o Victory NVIDIA atualizado (com backup das rel…
- [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE) 476★ VIctory LITE — VIctory fork optimized for 4 GB VRAM GPUs and 16 GB RAM (native …
- [SandBar-developer/VIctory-SandBar](https://github.com/SandBar-developer/VIctory-SandBar) 343★ VIctory continued: a unified-memory / resizable-BAR memory model for running an…

</details>

<details><summary><b>hack</b>: 46 repos, 6.2k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 852★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 176★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 175★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [ramarop/arc-raiders-cheat-vejalen](https://github.com/ramarop/arc-raiders-cheat-vejalen) 175★ Arc Raiders companion: live intel and combat aids in one focused tool.
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 174★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…

</details>

<details><summary><b>shape</b>: 17 repos, 3.1k stars</summary>

- [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) 350★ An offline sound studio for coding agents. Shape a single keypress or layer a c…
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) 283★ A local-first family portal and 1920x1080 kitchen wall dashboard you can run an…
- [Sleiman-Eid/ralor-dlss5-enhancer](https://github.com/Sleiman-Eid/ralor-dlss5-enhancer) 175★ Tune your visual pipeline, swap presets, and shape the look you want.
- [Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven](https://github.com/Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven) 175★ Shape Slay The Spire 2 runs with a modder-first loader console built by Faleven.
- [ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan](https://github.com/ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan) 175★ Explore, mod, and shape your journey with Hollow Knight Silksong Rosary Silk Cr…

</details>

<details><summary><b>blockchain</b>: 8 repos, 2.0k stars</summary>

- [Wangdev0/ebti](https://github.com/Wangdev0/ebti) 1.2k★ Open-source market event engine. Solana, Robinhood Chain, and file imports beco…
- [femboysforever001-svg/etncraft-electroneum-miner](https://github.com/femboysforever001-svg/etncraft-electroneum-miner) 164★ ETNCRAFT Electroneum Miner: CPU Mining Client for ETN Blockchain Contribution
- [apexwukong23-lgtm/blockrazor-docs](https://github.com/apexwukong23-lgtm/blockrazor-docs) 163★ BlockRazor Docs: English Guide to Solana, BNB Smart Chain, and Ethereum Transac…
- [mrakramamir/ethereum-anomaly-detection](https://github.com/mrakramamir/ethereum-anomaly-detection) 163★ Ethereum Anomaly Detection: Behavioral Analysis and Threat Identification
- [gayradam/math-tezos-smartpy-contract](https://github.com/gayradam/math-tezos-smartpy-contract) 162★ MATH Tezos SmartPy Contract: MATH token contract code for Tezos, - /-MATH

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
