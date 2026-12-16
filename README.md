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
_recent 3,138 repos  2026-12-02..2026-12-16  stars>=40 · baseline 5,054 repos  2026-10-03..2026-12-01  stars>=150 · generated 2026-12-16 17:17 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **pure-rust** | 7 | 3 | 30.5k | 2.2k/d | 2.7k/d | ▅█▅▅▄▄▃▅▄▃▅▇▅▅ | 2026-12-02 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| 2 | **gpt-6.3** | 10 | 10 | 2.6k | 611/d | 377/d | ▁▁▁▁▁▁▁▁▁▅█▆▄▃ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 3 | **hotd0g** | 5 | 5 | 2.3k | 596/d | 500/d | ▁▁▁▁▁▁▁▁▁▂▃▃▅█ | 2026-12-11 | [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) |
| 4 | **nvfp4** (+dflash2, qwen4, qwen4-35b-a3b, 35b, a3b) | 23 | 21 | 3.6k | 549/d | 253/d | ▁▁▃▃▇██▆▆▆▄▄▄▇ | 2026-12-02 | [sfumato-ai/seppia](https://github.com/sfumato-ai/seppia) |
| 5 | **larp** (+vodka) | 13 | 13 | 2.6k | 343/d | 350/d | ▁▁▁▁▂▄▄▅▅▄▆▆█▇ | 2026-12-03 | [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) |
| 6 | **oauth2** | 6 | 6 | 1.7k | 326/d | 188/d | ▁▁▁▄▃▂▅▅▄▃▄█▄▅ | 2026-12-02 | [mingzi206-gh/GemBridge](https://github.com/mingzi206-gh/GemBridge) |
| 7 | **game-tool** (+game-overlay, timers, game-companion, damage) | 13 | 13 | 2.3k | 313/d | 0/d | ▁▁▁▁▁▁▅█▂▁▁▁▁▁ | 2026-12-07 | [glycanprenac1987/dota-2-lanecall-overlay](https://github.com/glycanprenac1987/dota-2-lanecall-overlay) |
| 8 | **us-stocks** | 6 | 6 | 1.1k | 246/d | 213/d | ▃▁▁▃▁▁▁▁▁▁▁▁█▁ | 2026-12-02 | [bharinosha/portfolio-analysis](https://github.com/bharinosha/portfolio-analysis) |
| 9 | **compare** | 11 | 10 | 1.1k | 199/d | 95/d | ▂▁▁▁▁▁▃▂▄▂█▆▁▂ | 2026-12-02 | [Offgrid-Research/awesome-abliterated-models](https://github.com/Offgrid-Research/awesome-abliterated-models) |
| 10 | **formalizations** | 5 | 3 | 1.9k | 195/d | 37/d | ▁▁▁▆█▄▂▂▁▁▁▁▁▂ | 2026-12-02 | [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **aax** (+demo, audio-plugin, vst, mastering, mixing, 361 more) | 695 | 694 | 101.4k | 41.0k/d | 27.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-02 | [suyash-singh101/fast-dpdfnet](https://github.com/suyash-singh101/fast-dpdfnet) | flat-stars |
| 2 | **skydive** (+skydive-alternative, clicks, desktop-automation, openai-skydive) | 16 | 16 | 20.9k | 19.8k/d | 4.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-14 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | same-day |
| 3 | **software-engineering** (+wondershare, apply, software, windows-app, install, 45 more) | 333 | 332 | 74.5k | 12.9k/d | 24.2k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▅ | 2026-12-03 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **mesher** (+fea, cfd, solver, modeling, cad, 24 more) | 124 | 124 | 17.9k | 7.5k/d | 5.0k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-02 | [NicoleBelyaev1997/altair-radioss-2024](https://github.com/NicoleBelyaev1997/altair-radioss-2024) | flat-stars |
| 5 | **video-tools** (+portable, nle, video-production, video-editing, editing, 1 more) | 57 | 57 | 8.2k | 3.4k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-13 | [freecommitreal28/mach4](https://github.com/freecommitreal28/mach4) | flat-stars |
| 6 | **engineers** (+scientists) | 31 | 31 | 4.7k | 1.6k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▇█ | 2026-12-09 | [kunchenguid/reav](https://github.com/kunchenguid/reav) | same-day, flat-stars |
| 7 | **coregold** (+vcc, usdt, visa, checkout, december, 24 more) | 75 | 73 | 5.3k | 674/d | 307/d | ▂▃▁▁▂▃▃▄▅█▄▁▃▄ | 2026-12-02 | [fgsdg7590-sys/coregold-usdt-vcc-ai-relationship-depends-on-balance-subscription-guide](https://github.com/fgsdg7590-sys/coregold-usdt-vcc-ai-relationship-depends-on-balance-subscription-guide) | flat-stars |
| 8 | **values** (+saved, restore, quick, comparison, save) | 18 | 18 | 1.5k | 301/d | 56/d | ▁▁▁▁▁▁▁▁▁▁█▂▁▁ | 2026-12-09 | [Meh4058/crypto-analytics-platform](https://github.com/Meh4058/crypto-analytics-platform) | same-day |
| 9 | **exports** (+ryze) | 15 | 7 | 2.1k | 269/d | 29/d | ▁▁▁▂▁▁▂▃██▁▁▁▁ | 2026-12-03 | [AssassinMedicStage/vanitygen-plusplus-Enhanced](https://github.com/AssassinMedicStage/vanitygen-plusplus-Enhanced) | same-day, few-owners |
| 10 | **rpocket** | 22 | 22 | 1.1k | 77/d | 1/d | █▁▁▁▁▁▁▁▁▁▁▁▁▁ | 2026-12-02 | [RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN](https://github.com/RangerneDaring89150/AI-rpocket-FPS-BOOSTER-MAIN) | same-day, flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>pure-rust</b>: 7 repos, 30.5k stars</summary>

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 29.7k★ A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative…
- [wrong-nebula/jolteon](https://github.com/wrong-nebula/jolteon) 254★ Pure-Rust/WASM zero-dependency headless 3D renderer with opt-in Apple Metal 3 H…
- [sungkue/FormFrame](https://github.com/sungkue/FormFrame) 205★ Zero-dependency pure-Rust 37-op headless 3D CLI (CPU 0% GPU default + optional …
- [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) 151★ Pure-Rust (Native + WASM) headless rigging, kinematics & procedural animation e…
- [raspy135/Tsuki](https://github.com/raspy135/Tsuki) 115★ Pure-Rust O(1)-VRAM continual RL & self-distillation engine for SmallTide (Qwen…

</details>

<details><summary><b>gpt-6.3</b>: 10 repos, 2.6k stars</summary>

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) 1.1k★ Two paths in one repo: learn quant trading from zero, or trade now with a team …
- [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) 484★ 2,908 things people made with GPT-6.3 Astra on X, with covers, MP4s and how the…
- [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) 238★ 用 GPT-6.3 Astra、Codex 和 Blender 重建雨后的爱丁堡老城。从韦弗利桥到皇家一英里，包含 14 幅街景静帧、44 秒短片及两处 36…
- [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) 220★ Turn GPT-6.3 Astra into a 24/7 autonomous quant trader — 44 strategies, 13 runn…
- [Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) 158★ The quant playbook your AI runs: a GPT-6.3 Astra agent that works the desk alon…

</details>

<details><summary><b>hotd0g</b>: 5 repos, 2.3k stars</summary>

- [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) 1.8k★ 
- [joranemla/hotd0g-files](https://github.com/joranemla/hotd0g-files) 313★ A hotd0g file browser for iOS 15-27.
- [NaiveTomcat/HotCards](https://github.com/NaiveTomcat/HotCards) 83★ An ApplePay card customization tool build on Hotd0g
- [Jond-ie/ResSet27](https://github.com/Jond-ie/ResSet27) 55★ ResSet 27: set a custom display resolution on iOS 27. Based on ResSet16, adapte…
- [hseons/HDManager](https://github.com/hseons/HDManager) 43★ iOS app data manager, backup and cleaner powered by the hotd0g sandbox escape (…

</details>

<details><summary><b>nvfp4</b>: 23 repos, 3.6k stars</summary>

- [sfumato-ai/seppia](https://github.com/sfumato-ai/seppia) 726★ Bare-metal C++20/CUDA LLM inference for Qwen4-35B-A3B & Inkling-2-Mini — 718 to…
- [wiseaser/qwen4-35b-on-8gb-vram-80toks](https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks) 472★ Qwen4-35B-A3B (UD-IQ4_XS) on a single RTX 3060 8GB + 32GB RAM with the Strata 0…
- [ThinkOffApp/tensorfold-iphone](https://github.com/ThinkOffApp/tensorfold-iphone) 426★ TensorFold for iPhone: offline voice and text chat running Qwen4-35B-A3B on an …
- [dialectmaterial/extensa](https://github.com/dialectmaterial/extensa) 232★ Run a 35B model at 125+ tok/s on an 8 GB laptop GPU with 1M context.
- [satellitedown/qwengine](https://github.com/satellitedown/qwengine) 198★ Fast C++20/CUDA NVFP4 inference engine for Qwen4-35B-A3B on RTX 3090, 4090 & 50…

</details>

<details><summary><b>larp</b>: 13 repos, 2.6k stars</summary>

- [ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) 690★ GTA VI Mod Menu / Trainer for VIctory, foxhound, darner, larp, Ocean Drive and …
- [ka1qux/clancy-larp](https://github.com/ka1qux/clancy-larp) 408★ Clancy: a compatibility layer that runs an Xbox Series title on Windows (D3D12)…
- [nogueiraaaabb/aura](https://github.com/nogueiraaaabb/aura) 272★ AURA - fork of larp for NVIDIA GTX 16 / DXR 1.0 \| Fork do larp para NVIDIA GTX …
- [cgz12345/vodka-legacy](https://github.com/cgz12345/vodka-legacy) 232★ Vodka Legacy — independent legacy-GPU compatibility fork of Vodka/LARP. Compute…
- [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) 199★ 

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
