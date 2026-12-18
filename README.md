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
_recent 3,481 repos  2026-12-04..2026-12-18  stars>=40 · baseline 5,079 repos  2026-10-05..2026-12-03  stars>=150 · generated 2026-12-18 12:51 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **engineers** (+software-rendering, scientists) | 29 | 29 | 5.9k | 1.8k/d | 1.3k/d | ▁▁▁▁▁▁▁▁▁▁▆█▇▅ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 2 | **desktop-connector** (+autodesk-revit, autodesk-data-management, autodesk, autodesk-fabrication-cadmep-2026-tutorial, cadmep, 8 more) | 18 | 18 | 3.4k | 982/d | 849/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-10 | [emekanikitin/autodesk-vault-professional-2026](https://github.com/emekanikitin/autodesk-vault-professional-2026) |
| 3 | **designers** | 14 | 14 | 2.7k | 844/d | 691/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 4 | **rob** (+rob-run-cheat-2026, robrun) | 13 | 13 | 1.3k | 631/d | 219/d | ▁▁▁▁▂▃▁▁▅▁▁▁▄█ | 2026-12-07 | [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) |
| 5 | **gpt-6.3** (+quant-trading) | 9 | 9 | 3.1k | 486/d | 333/d | ▁▁▁▁▁▁▁▅█▆▄▃▅▃ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 6 | **mixes** (+multitrack, outputs) | 6 | 6 | 1.2k | 394/d | 339/d | ▁▁▁▁▁▁▁▁▁▁▁▁▃█ | 2026-12-15 | [Rubydemir33/tidal-desktop](https://github.com/Rubydemir33/tidal-desktop) |
| 7 | **larp** (+vodka) | 20 | 20 | 3.3k | 383/d | 472/d | ▁▁▁▂▂▃▄▄▅▄▆▅▇█ | 2026-12-05 | [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) |
| 8 | **analyzes** (+visualizes) | 8 | 8 | 1.4k | 280/d | 306/d | ▁▁▁▁▁▃▁▁▁▁██▇▂ | 2026-12-09 | [chopratomas99/imaris](https://github.com/chopratomas99/imaris) |
| 9 | **simulates** | 6 | 6 | 1.0k | 279/d | 235/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▃ | 2026-12-13 | [highwolf193/gams](https://github.com/highwolf193/gams) |
| 10 | **molecular** | 6 | 6 | 867 | 182/d | 192/d | ▁▁▁▁▁▁▁▁▁▁██▇▃ | 2026-12-05 | [darkbest21/gaussian-16](https://github.com/darkbest21/gaussian-16) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, audio-dsp, pro-audio, audio-effect, 77 more) | 252 | 252 | 48.7k | 13.2k/d | 12.5k/d | ▁▁▁▁▁▁▁▁▁▁▄▅▆█ | 2026-12-13 | [aminaferreira/nemetschek-allplan-2026](https://github.com/aminaferreira/nemetschek-allplan-2026) | flat-stars |
| 2 | **audio-plugin** (+vst, virtual-instrument, composers, strings, music-production, 266 more) | 216 | 216 | 42.1k | 11.9k/d | 10.7k/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-04 | [vovanphuc/HarmoChrono](https://github.com/vovanphuc/HarmoChrono) | near-duplicate, same-day, flat-stars |
| 3 | **software-engineering** (+wondershare, apply, setup, windows-app, install, 63 more) | 360 | 353 | 79.2k | 10.8k/d | 9.5k/d | ▁▁▁▁▁▁▁▁▁▁█▅▁▁ | 2026-12-04 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **beginners** (+tips, tricks, initial, ehancements, unity-3d, 3 more) | 57 | 57 | 11.0k | 3.3k/d | 2.9k/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-09 | [Corisl32/avid-pro-tools-sibelius-ultimate](https://github.com/Corisl32/avid-pro-tools-sibelius-ultimate) | same-day, flat-stars |
| 5 | **aax** (+demo, mixing, mastering, vst3, emulates, 17 more) | 51 | 51 | 9.7k | 2.3k/d | 2.3k/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▃ | 2026-12-13 | [mohansari230/motu-digital-performer-11](https://github.com/mohansari230/motu-digital-performer-11) | same-day, flat-stars |
| 6 | **artists** (+displacement, keyer, redgiant-vfx-chromatic-displacement-tutorial, supercomp, rendering, 9 more) | 33 | 33 | 6.4k | 1.8k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▁▄▄▅█ | 2026-12-13 | [Ramirezthomas/adobe-substance-3d-painter-2026](https://github.com/Ramirezthomas/adobe-substance-3d-painter-2026) | flat-stars |
| 7 | **mesher** (+fea, cfd, solver, cad, modeling, 2 more) | 27 | 27 | 5.1k | 1.1k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▂ | 2026-12-13 | [Calmeida2008/eviews](https://github.com/Calmeida2008/eviews) | flat-stars |
| 8 | **coregold** (+vcc, usdt, visa, december, checkout, 19 more) | 96 | 87 | 7.3k | 916/d | 670/d | ▁▁▁▂▃▄▅█▄▂▅▅▅▂ | 2026-12-04 | [Web-lake/clo-enterprise-2026](https://github.com/Web-lake/clo-enterprise-2026) | near-duplicate, flat-stars |
| 9 | **premium** (+latest, complete, update, gamers) | 22 | 22 | 3.9k | 858/d | 902/d | ▁▁▁▁▁▁▁▁▁▁▇█▇▅ | 2026-12-07 | [TriRamirez/distrokid-desktop](https://github.com/TriRamirez/distrokid-desktop) | same-day, flat-stars |
| 10 | **producers** (+portable, midi, beginner-biotek-2, tracktion-outersect-2026, tracktion-biotek-2-tutorial, 2 more) | 15 | 15 | 2.8k | 813/d | 718/d | ▁▁▁▁▁▁▁▁▁▁▃▃▄█ | 2026-12-04 | [SergeyMenon/ujam-beatmaker-nemesis](https://github.com/SergeyMenon/ujam-beatmaker-nemesis) | same-day |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>engineers</b>: 29 repos, 5.9k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 692★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 340★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …
- [RitOnchain/100x-claude-engineer](https://github.com/RitOnchain/100x-claude-engineer) 199★ Code like a team of 100 senior FAANG engineers.
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 193★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…
- [New-true-node/dassault-abaqus-standard-2024](https://github.com/New-true-node/dassault-abaqus-standard-2024) 192★ Abaqus Standard 2024 is finite element analysis software used by engineers to s…

</details>

<details><summary><b>desktop-connector</b>: 18 repos, 3.4k stars</summary>

- [emekanikitin/autodesk-vault-professional-2026](https://github.com/emekanikitin/autodesk-vault-professional-2026) 202★ Autodesk Vault Professional 2026 is a product data management system for CAD fi…
- [shirley-fisher/autodesk-autocad-map-3d-2026](https://github.com/shirley-fisher/autodesk-autocad-map-3d-2026) 199★ Autodesk AutoCAD Map 3D 2026 is Autodesk's GIS-focused CAD platform for Windows…
- [STAR-SKY-FIRE/autodesk-autocad-architecture-2026](https://github.com/STAR-SKY-FIRE/autodesk-autocad-architecture-2026) 198★ Draws building sections, elevations and schedules from parametric models in the…
- [floresbryan87/autodesk-autocad-plant-3d-2026](https://github.com/floresbryan87/autodesk-autocad-plant-3d-2026) 197★ Autodesk AutoCAD Plant 3D 2026 is plant design software that routes piping, bui…
- [webowlgreen/autodesk-fusion-2026](https://github.com/webowlgreen/autodesk-fusion-2026) 197★ Autodesk Fusion 2026 is a CAD, CAM and CAE design platform for Windows. Include…

</details>

<details><summary><b>designers</b>: 14 repos, 2.7k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 320★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 205★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 199★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …
- [richardyildirim/rpg-maker-unite](https://github.com/richardyildirim/rpg-maker-unite) 199★ For RPG designers building tile-based games, Rpg Maker Unite is the Windows edi…
- [ForgeKernelGit477/native-instruments-komplete-15-ultimate-collectors-edition](https://github.com/ForgeKernelGit477/native-instruments-komplete-15-ultimate-collectors-edition) 197★ For composers and sound designers, Komplete 15 Ultimate Collectors Edition bund…

</details>

<details><summary><b>rob</b>: 13 repos, 1.3k stars</summary>

- [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) 205★ Rob Run PRIVATE Cheat 2026 — Silent Aim, Loot ESP, Instant Money, Fly Speed. Pr…
- [Blockdescreate/rob-run-ghost-mode](https://github.com/Blockdescreate/rob-run-ghost-mode) 176★ Rob Run Cheat 2026 — Aimbot, ESP, Wallhack, Triggerbot, Money Cheat, Speed Hack…
- [coseribiwry6/ROB-RUN-Krolik-Internal](https://github.com/coseribiwry6/ROB-RUN-Krolik-Internal) 176★ Krolik Internal — ROB RUN internal cheat. Aimbot, Player ESP, CHAMS, Loot ESP, …
- [alidmahbub/rob-run-mod-trainer](https://github.com/alidmahbub/rob-run-mod-trainer) 109★ Rob Run Mod Trainer outlines loot through walls and tags heist objects.
- [DaemonSoldier/rob-run-pl-mod-menu](https://github.com/DaemonSoldier/rob-run-pl-mod-menu) 106★ Rob Run Cheat 2026 — Aimbot, ESP, Wallhack, Triggerbot, Nieskończona kasa, Spee…

</details>

<details><summary><b>gpt-6.3</b>: 9 repos, 3.1k stars</summary>

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) 1.2k★ Two paths in one repo: learn quant trading from zero, or trade now with a team …
- [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) 706★ 2,908 things people made with GPT-6.3 Astra on X, with covers, MP4s and how the…
- [Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) 363★ The quant playbook your AI runs: a GPT-6.3 Astra agent that works the desk alon…
- [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) 291★ 用 GPT-6.3 Astra、Codex 和 Blender 重建雨后的爱丁堡老城。从韦弗利桥到皇家一英里，包含 14 幅街景静帧、44 秒短片及两处 36…
- [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) 233★ Turn GPT-6.3 Astra into a 24/7 autonomous quant trader — 44 strategies, 13 runn…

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
