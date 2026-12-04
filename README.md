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
_recent 2,310 repos  2026-11-20..2026-12-04  stars>=40 · baseline 4,463 repos  2026-09-21..2026-11-19  stars>=150 · generated 2026-12-04 14:54 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **portable** (+x64, keyless) | 37 | 37 | 7.6k | 3.6k/d | 1.6k/d | ▁▁▁▁▁▁▁▁▁▃▄▃▅█ | 2026-11-23 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) |
| 2 | **utility** (+related) | 18 | 18 | 2.4k | 530/d | 246/d | ▁▁▁▁▁▁▁▄▅▂█▂▆▂ | 2026-11-24 | [TeacherPinpoint/LocalSend](https://github.com/TeacherPinpoint/LocalSend) |
| 3 | **hack** (+cheat, readouts) | 19 | 19 | 2.5k | 529/d | 316/d | ▁▁▁▁▁▁▁▁▁▁█▂▄▂ | 2026-11-20 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) |
| 4 | **cat** | 7 | 6 | 4.9k | 422/d | 213/d | ▁▁▄▆▆▇█▅▅▅▅▄▃▃ | 2026-11-21 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |
| 5 | **shape** | 7 | 7 | 1.5k | 236/d | 84/d | ▁▁▁▁▁▁▁▃▂▁█▂▂▁ | 2026-11-21 | [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) |
| 6 | **holdem** (+poker, texas, texas-holdem, poker-tools) | 6 | 6 | 1.5k | 227/d | 14/d | ▁▁▁▂▂▁▂▁▃█▆▁▁▁ | 2026-11-20 | [jianghao-jianghao-jianghao/newHoldem](https://github.com/jianghao-jianghao-jianghao/newHoldem) |
| 7 | **modular** | 8 | 8 | 1.3k | 161/d | 85/d | ▁▁▂▁▁▁▁▆▆▅█▄▃▂ | 2026-11-22 | [Querydesign/native-instruments-reaktor-6-blocks](https://github.com/Querydesign/native-instruments-reaktor-6-blocks) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **software-engineering** (+windows-app, windows-10, setup, download, installer, 184 more) | 348 | 346 | 106.9k | 16.1k/d | 13.9k/d | ▁▁▁▁▁▁▁▁▄▇█▇▅▁ | 2026-11-20 | [wesmar/wsa-next](https://github.com/wesmar/wsa-next) | near-duplicate, same-day, flat-stars |
| 2 | **letting** (+shapes, producers, audiokit, encrypts, drums, 20 more) | 65 | 64 | 21.2k | 3.5k/d | 2.8k/d | ▁▁▁▁▁▁▁▁▄███▅▁ | 2026-11-25 | [rogersgalih80/plugin-boutique-carbon-electra](https://github.com/rogersgalih80/plugin-boutique-carbon-electra) | same-day, flat-stars |
| 3 | **roblox-executor** (+executor, keyless, windows-x64, script-executor, script-hub, 21 more) | 30 | 22 | 2.8k | 2.2k/d | 806/d | ▁▁▁▁▁▁▁▁▁▁▂▁▂█ | 2026-11-27 | [funklean2023-byte/bloxstrap-roblox-fflags-2026](https://github.com/funklean2023-byte/bloxstrap-roblox-fflags-2026) | near-duplicate, same-day, flat-stars |
| 4 | **rpocket** (+booster, fling, recoil, ammo, smoother, 13 more) | 121 | 121 | 5.1k | 1.3k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-11-20 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | same-day, flat-stars |
| 5 | **coregold** (+vcc, usdt, applepay, visa, googlepay, 21 more) | 98 | 68 | 9.2k | 1.2k/d | 884/d | ▂▁▂▅▅█▆▅▆▄▇█▆▆ | 2026-11-20 | [Henriettepedersen30/Stablecoin-Payment-Gateway](https://github.com/Henriettepedersen30/Stablecoin-Payment-Gateway) | near-duplicate, flat-stars |
| 6 | **cheat** (+hack, trainer) | 16 | 16 | 985 | 938/d | 328/d | ▁▁▁▁▁▁▁▁▁▁▁▁▂█ | 2026-12-02 | [ArcherEsteem/Desktop-Wallet-Heroes-Windows-Trainer](https://github.com/ArcherEsteem/Desktop-Wallet-Heroes-Windows-Trainer) | near-duplicate, same-day |
| 7 | **respocket** (+aio, yet, soft, injector, raiders) | 41 | 41 | 1.8k | 507/d | 590/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-11-20 | [UnderTrial43561/Apex-Respocket-AIO-Soft](https://github.com/UnderTrial43561/Apex-Respocket-AIO-Soft) | flat-stars |
| 8 | **grand-theft-auto-6** (+graphics-optimization, gta6-download, gta6-leonida, gta6-pc, gta6-pc-port, 16 more) | 13 | 11 | 671 | 504/d | 112/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▄ | 2026-12-02 | [ArcherEsteem/GTA6-Vice-City-PC-Port](https://github.com/ArcherEsteem/GTA6-Vice-City-PC-Port) | near-duplicate, same-day |
| 9 | **resp** | 24 | 24 | 1.1k | 479/d | 365/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-11-20 | [Abeaesolar/Albion-Accountant-Client-resp](https://github.com/Abeaesolar/Albion-Accountant-Client-resp) | same-day, flat-stars |
| 10 | **resocket** (+n8n) | 18 | 18 | 910 | 404/d | 303/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-11-20 | [CosmoswynWind/Deadlock-skinmod-resocket](https://github.com/CosmoswynWind/Deadlock-skinmod-resocket) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>portable</b>: 37 repos, 7.6k stars</summary>

- [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) 2.2k★ Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速…
- [sdk-flux-commit143/evernote-pro-2024](https://github.com/sdk-flux-commit143/evernote-pro-2024) 325★ Evernote Pro 2024: cross-platform note-taking workspace for Windows 10/11, with…
- [paulaiyer/logseq-publish](https://github.com/paulaiyer/logseq-publish) 323★ Logseq Publish: static site publishing tool for Windows 10/11, with graph expor…
- [ObsidianPacker/Stirling-PDF](https://github.com/ObsidianPacker/Stirling-PDF) 214★ Privacy-first PDF toolbox with 50+ tools: merge, split, compress, OCR, convert,…
- [BarrierPupa58/Upscayl](https://github.com/BarrierPupa58/Upscayl) 213★ Free AI image upscaler for Windows. Real-ESRGAN models, GPU acceleration and ba…

</details>

<details><summary><b>utility</b>: 18 repos, 2.4k stars</summary>

- [TeacherPinpoint/LocalSend](https://github.com/TeacherPinpoint/LocalSend) 215★ Open-source AirDrop alternative. Encrypted device-to-device transfers over the …
- [SwimmerLadle/TranslucentTB](https://github.com/SwimmerLadle/TranslucentTB) 213★ Lightweight Windows 10/11 utility that makes the taskbar transparent, blurred o…
- [stepn1k/CapyBar](https://github.com/stepn1k/CapyBar) 193★ Lightweight menu bar manager for macOS 27
- [PalaniVenkadesan/rust-hid-mouse-recoil-script-nodarin](https://github.com/PalaniVenkadesan/rust-hid-mouse-recoil-script-nodarin) 176★ Moves your mouse to counter recoil and shows an on-screen info readout.
- [sibiselvan16-commits/robrun-fps-booster-optimizer-lag-fix-tool](https://github.com/sibiselvan16-commits/robrun-fps-booster-optimizer-lag-fix-tool) 176★ Robrun FPS booster: optimizer and lag fix tool for smoother frame delivery.

</details>

<details><summary><b>hack</b>: 19 repos, 2.5k stars</summary>

- [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) 735★ Honeypots that hack the hacking agent back
- [IslamShahin1996/marvel-rivals-cheat-download](https://github.com/IslamShahin1996/marvel-rivals-cheat-download) 177★ Real-time hero intel and aim guidance built for Marvel Rivals matches.
- [amima5867/rust-recoil-script-download](https://github.com/amima5867/rust-recoil-script-download) 176★ Rust Recoil Script access delivers in-game recoil control data and live readout…
- [ramarop/arc-raiders-cheat-vejalen](https://github.com/ramarop/arc-raiders-cheat-vejalen) 176★ Arc Raiders companion: live intel and combat aids in one focused tool.
- [Nauman110/valorantcm-super-overlay-bemalin](https://github.com/Nauman110/valorantcm-super-overlay-bemalin) 175★ Streamlined match intel and on-screen awareness for Valorant, built into one ov…

</details>

<details><summary><b>cat</b>: 7 repos, 4.9k stars</summary>

- [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) 2.7k★ KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI com…
- [chanke17/KuroCat](https://github.com/chanke17/KuroCat) 1.0k★ KuroCat — Free open-source native desktop cat pet & OBS overlay (Bongo Cat alte…
- [Chingyim/Clack-Clack](https://github.com/Chingyim/Clack-Clack) 830★ 你敲键盘，它也敲键盘。三只猫轮流陪你上班的键鼠同步桌宠。
- [7wdn/7paws](https://github.com/7wdn/7paws) 205★ Windows 与 macOS 的 3D 桌面小猫桌宠：响应全局键鼠、敲键追光标、摸猫呼噜；支持照片取色或 AI（内置 MCP）定制专属猫咪，闲置后睡觉。
- [chanke17/KuroCat-Workshop](https://github.com/chanke17/KuroCat-Workshop) 96★ 🎨 Official 2.5D Skin Workshop & Community Plaza for KuroCat desktop pet — desi…

</details>

<details><summary><b>shape</b>: 7 repos, 1.5k stars</summary>

- [LuminaBench/lumina-sfx](https://github.com/LuminaBench/lumina-sfx) 344★ An offline sound studio for coding agents. Shape a single keypress or layer a c…
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) 265★ A local-first family portal and 1920x1080 kitchen wall dashboard you can run an…
- [Sleiman-Eid/ralor-dlss5-enhancer](https://github.com/Sleiman-Eid/ralor-dlss5-enhancer) 176★ Tune your visual pipeline, swap presets, and shape the look you want.
- [Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven](https://github.com/Tkay-stack67/slay-the-spire-2-mod-loader-developer-console-faleven) 176★ Shape Slay The Spire 2 runs with a modder-first loader console built by Faleven.
- [ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan](https://github.com/ahmedhazem10/hollow-knight-silksong-rosary-silk-crest-save-cefalan) 176★ Explore, mod, and shape your journey with Hollow Knight Silksong Rosary Silk Cr…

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
