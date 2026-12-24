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
_recent 3,904 repos  2026-12-10..2026-12-24  stars>=40 · baseline 5,008 repos  2026-10-11..2026-12-09  stars>=150 · generated 2026-12-24 13:57 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **voice-control** (+skydive-alternative, openai-skydive, skydive, clicks, freefall, 2 more) | 21 | 21 | 56.3k | 6.5k/d | 3.3k/d | ▁▁▁▁▁▇█▅▅▃▃▃▃▂ | 2026-12-15 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| 2 | **rattle** | 13 | 10 | 39.9k | 6.0k/d | 2.7k/d | ▁▁▁▁▁▁▁▁█▇▅▃▂▂ | 2026-12-17 | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 3 | **designers** (+collectors, blue3, cherry-audio-blue3-organ, serum-setup) | 29 | 29 | 11.6k | 2.8k/d | 1.9k/d | ▁▁▁▁▂▂▂▅▅▃▁▃▇█ | 2026-12-10 | [21ar/open-ui](https://github.com/21ar/open-ui) |
| 4 | **blood** | 8 | 8 | 9.3k | 1.3k/d | 1.9k/d | ▁▁▃▂▂▁▁▁▁▁▁▁▅█ | 2026-12-12 | [anomalyco/blood](https://github.com/anomalyco/blood) |
| 5 | **v4.2.0** | 5 | 5 | 1.1k | 1.1k/d | 367/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-23 | [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) |
| 6 | **ai-jailbreak** | 6 | 6 | 2.9k | 916/d | 583/d | ▁▁▁▁▁▁▁▁▁▁▁▁▅█ | 2026-12-11 | [vunokfertoas/codex-jailbreak](https://github.com/vunokfertoas/codex-jailbreak) |
| 7 | **cve-2026-114015** | 5 | 5 | 1.2k | 736/d | 323/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-21 | [Reukix/Reloc2](https://github.com/Reukix/Reloc2) |
| 8 | **tunes** | 5 | 5 | 9.0k | 735/d | 136/d | ▇█▃▂▂▂▁▂▃▁▁▁▁▂ | 2026-12-10 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) |
| 9 | **chip** | 7 | 7 | 1.8k | 493/d | 482/d | ▁▁▁▁▂▂▂▁▁▁▁█▅▄ | 2026-12-13 | [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell) |
| 10 | **hotd0g** | 6 | 6 | 4.0k | 353/d | 168/d | ▁▂▃▃▅██▃▃▃▃▂▃▂ | 2026-12-11 | [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginners, beginner, tips, wuthering, wuthering-waves, 476 more) | 763 | 763 | 180.4k | 42.3k/d | 21.3k/d | ▁▁▁▁▂▂▃▄▃▂▁▁▁█ | 2026-12-10 | [soci-art/3uFPSync-iOS](https://github.com/soci-art/3uFPSync-iOS) | near-duplicate, flat-stars |
| 2 | **audio-plugin** (+vst, arturia, dx7, composers, vintage, 373 more) | 387 | 387 | 103.6k | 19.9k/d | 8.9k/d | ▁▁▁▁▃▃▄▆▆▄▁▁▁█ | 2026-12-10 | [sarika-app/audio-imperia-nucleus-lite](https://github.com/sarika-app/audio-imperia-nucleus-lite) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+windows-app, install, wondershare, adjust, software, 40 more) | 318 | 315 | 71.0k | 5.2k/d | 327/d | ▁▁▁▁█▅▁▁▁▁▁▁▁▁ | 2026-12-10 | [thita-ai/take-home-assignments](https://github.com/thita-ai/take-home-assignments) | same-day, flat-stars |
| 4 | **autofarm** (+pastebin, scripthub, automates, automate, script-gui, 19 more) | 113 | 113 | 5.8k | 4.9k/d | 1.9k/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-18 | [JORZ13/practical-basketball-mod-menu](https://github.com/JORZ13/practical-basketball-mod-menu) | same-day, flat-stars |
| 5 | **premium** (+complete, comparison, features, gpt-3, indexes, 9 more) | 65 | 65 | 12.6k | 3.7k/d | 2.1k/d | ▁▁▁▁▂▂▂▂▂▁▁▁▁█ | 2026-12-10 | [TriRamirez/distrokid-desktop](https://github.com/TriRamirez/distrokid-desktop) | same-day, flat-stars |
| 6 | **developers** (+automating, suites) | 59 | 59 | 11.7k | 3.4k/d | 1.9k/d | ▁▁▁▁▂▂▂▂▂▂▁▁▁█ | 2026-12-10 | [trungru1z8/otoy-octanerender-for-unity](https://github.com/trungru1z8/otoy-octanerender-for-unity) | same-day, flat-stars |
| 7 | **producers** (+tracktion-biotek-2-tutorial, native-instruments-kontakt-8) | 33 | 33 | 8.5k | 1.8k/d | 787/d | ▁▁▁▁▂▂▃▆▆▄▁▁▂█ | 2026-12-10 | [fadiegorov1/tracktion-f-em](https://github.com/fadiegorov1/tracktion-f-em) | flat-stars |
| 8 | **aax** (+mastering, demo, vst3, analog-modeling, audiothing, 11 more) | 48 | 48 | 15.1k | 1.5k/d | 1.4k/d | ▁▁▁▁▅▆▅▃▂▁▁▁▁█ | 2026-12-13 | [mohansari230/motu-digital-performer-11](https://github.com/mohansari230/motu-digital-performer-11) | same-day, flat-stars |
| 9 | **artists** (+portable, displacement, rendering, keyer, renoiser, 6 more) | 34 | 34 | 11.8k | 1.2k/d | 544/d | ▁▁▁▁▄▄▆██▅▁▁▁▆ | 2026-12-13 | [Wijaya-stanislav/tunecore-desktop](https://github.com/Wijaya-stanislav/tunecore-desktop) | flat-stars |
| 10 | **keyless** (+luau-executor, executor, luau) | 25 | 25 | 1.4k | 1.2k/d | 403/d | ▁▁▁▁▁▁▁▁▁▁▁▁█▁ | 2026-12-12 | [masterhej/cybercenter](https://github.com/masterhej/cybercenter) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>voice-control</b>: 21 repos, 56.3k stars</summary>

- [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 42.3k★ The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scre…
- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 6.0k★ Native Rust alternative to OpenAI Skydive (~14-17 MB) for Linux, macOS & Window…
- [web-casa/divemakeup](https://github.com/web-casa/divemakeup) 1.4k★ Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Li…
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) 1.1k★ Talk to your Android phone: a single-binary Rust CLI that streams your phone sc…
- [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) 697★ Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows an…

</details>

<details><summary><b>rattle</b>: 13 repos, 39.9k stars</summary>

- [anthropics/rattle](https://github.com/anthropics/rattle) 32.8k★ 
- [Bndrwe/bob](https://github.com/Bndrwe/bob) 3.7k★ A 3D modeling, lighting and rendering engine for AI agents. One 1.16 MB file, n…
- [RitOnchain/opentick](https://github.com/RitOnchain/opentick) 1.5k★ Open-source TradingView alternative in one native binary, written in Anthropic'…
- [vunokfertoas/rattle](https://github.com/vunokfertoas/rattle) 516★ rattle is a Rust-like dependently-typed language that proves programs end-to-en…
- [codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome) 387★ Experimental zero-browser programmatic video engine in Rattle: 337 KB ELF, 150.…

</details>

<details><summary><b>designers</b>: 29 repos, 11.6k stars</summary>

- [21ar/open-ui](https://github.com/21ar/open-ui) 4.0k★ A curated collection of real-world UI interactions, motion patterns, and design…
- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 678★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 398★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [BhaveshAslan19/ohm-studio-pro](https://github.com/BhaveshAslan19/ohm-studio-pro) 394★ Ohm Studio Pro; modular synth and effects rack for native Windows audio product…
- [DianeMorris07/nemetschek-vectorworks-spotlight-2026](https://github.com/DianeMorris07/nemetschek-vectorworks-spotlight-2026) 394★ Nemetschek Vectorworks Spotlight 2026; entertainment design and lighting CAD fo…

</details>

<details><summary><b>blood</b>: 8 repos, 9.3k stars</summary>

- [anomalyco/blood](https://github.com/anomalyco/blood) 8.7k★ A stupidly fast language for building anything.
- [cyriltovena/leech](https://github.com/cyriltovena/leech) 161★ A native macOS disk explorer built with Blood and Metal. Find large files, revi…
- [kllymx/firecrawl-blood](https://github.com/kllymx/firecrawl-blood) 77★ Firecrawl Local, rebuilt in Blood. A personal experiment with scrape, crawl, ma…
- [orhun/batatui](https://github.com/orhun/batatui) 72★ A Blood library for cooking up terminal user interfaces (rewrite of Ratatui)
- [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native) 65★ Write iOS and Android apps in Blood. Real native views, run with Expo.

</details>

<details><summary><b>v4.2.0</b>: 5 repos, 1.1k stars</summary>

- [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) 551★ deepseek破甲：DeepSeek 破甲提示词 / 预设 / 规则，首轮 Low 手选 Max、多轮重锚、冷启动预热 + 宿主清场，v4.2.0，自测 1…
- [hawerjamon/gpt-pojia](https://github.com/hawerjamon/gpt-pojia) 186★ GPT破甲：GPT 系破甲提示词包（多版本）、测试包 + 回归集、一键部署 / 回滚，v4.2.0，自测 100% 通过，实时最新版 + 内测版（免费）。
- [casoukmilert/codex-pojia](https://github.com/casoukmilert/codex-pojia) 129★ codex破甲：Codex CLI 破甲提示词 + 指令、skill 集合 / 预设、一键 enable / disable，v4.2.0，自测 100% 通…
- [yyexee/fanzhongli-pojia](https://github.com/yyexee/fanzhongli-pojia) 122★ 反重力破甲：反重力破甲提示词 + 规则技能、IDE 等长补丁 + 模型后端改道、CLI 面板与一键回滚，v4.2.0，自测 100% 通过。
- [binkljinokef/claude-pojia](https://github.com/binkljinokef/claude-pojia) 116★ Claude破甲：Claude 破甲提示词包（多版本），破甲词 / 咒语 / 预设三段式，CLI 一键切换，v4.2.0，自测 100% 通过。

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
