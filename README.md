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
_recent 3,934 repos  2026-12-05..2026-12-19  stars>=40 · baseline 5,089 repos  2026-10-06..2026-12-04  stars>=150 · generated 2026-12-19 12:15 UTC_

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor |
|--:|---|--:|--:|--:|--:|--:|---|---|---|
| 1 | **engineers** (+scientists, siemens-nx) | 48 | 47 | 10.2k | 2.3k/d | 1.7k/d | ▁▁▁▁▁▁▁▁▁▇█▇▄▄ | 2026-12-09 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) |
| 2 | **designers** (+luxion-keyshot-animation, luxion-keyshot-pro-2024) | 22 | 22 | 5.8k | 1.4k/d | 1.4k/d | ▁▁▁▁▁▁▁▁▁▄▄▅██ | 2026-12-13 | [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) |
| 3 | **enemies** (+distance, vehicles) | 9 | 9 | 1.1k | 952/d | 310/d | ▁▁▁▁▂▁▁▁▂▁▁▁▁█ | 2026-12-09 | [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) |
| 4 | **nano-banana-3** | 6 | 3 | 6.8k | 892/d | 304/d | ▁▁▁▁▅█▅▂▄▄▂▂▂▂ | 2026-12-09 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) |
| 5 | **ensemble** | 7 | 7 | 2.2k | 541/d | 637/d | ▁▁▁▁▁▁▁▁▁▂▂▃██ | 2026-12-14 | [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) |
| 6 | **gpt-6.3** | 11 | 11 | 3.5k | 472/d | 325/d | ▁▁▁▁▁▁▅█▆▄▃▆▃▃ | 2026-12-10 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |
| 7 | **rob** (+robrun, rob-run-cheat-2026) | 11 | 11 | 1.2k | 398/d | 270/d | ▁▁▁▂▁▁▁▆▁▁▁▅█▅ | 2026-12-07 | [NightingaleCram/robrun-private-tool-mod](https://github.com/NightingaleCram/robrun-private-tool-mod) |
| 8 | **larp** (+vodka) | 18 | 18 | 3.5k | 362/d | 464/d | ▁▁▂▂▃▄▄▄▄▆▅▇█▆ | 2026-12-05 | [larp-more-better/larp-more-better](https://github.com/larp-more-better/larp-more-better) |
| 9 | **simulates** | 8 | 8 | 1.5k | 326/d | 260/d | ▁▁▁▁▁▁▁▁▁▇██▅▄ | 2026-12-13 | [Priyakowalczyk/marvelous-designer-14-enterprise](https://github.com/Priyakowalczyk/marvelous-designer-14-enterprise) |
| 10 | **prime** | 6 | 6 | 962 | 193/d | 214/d | ▁▁▂▂▂▃▁▁▁▁▁▃██ | 2026-12-05 | [Net-corE-dark/otoy-octanerender-enterprise](https://github.com/Net-corE-dark/otoy-octanerender-enterprise) |

**Looks coordinated**

| # | wave | repos | owners | stars | vel/d | 3d/d | last 14 days | first seen | anchor | flags |
|--:|---|--:|--:|--:|--:|--:|---|---|---|---|
| 1 | **basics** (+beginner, pro-tools-audio, demo, audio-effect, audio-dsp, 166 more) | 452 | 452 | 103.9k | 21.6k/d | 20.3k/d | ▁▁▁▁▁▁▁▁▁▇███▇ | 2026-12-13 | [SvetlanaZheng3950/foundry-colorway-2](https://github.com/SvetlanaZheng3950/foundry-colorway-2) | flat-stars |
| 2 | **skydive-alternative** (+voice-control, skydive, desktop-agent, openai-skydive) | 10 | 10 | 44.7k | 11.1k/d | 10.2k/d | ▁▁▁▁▁▁▁▁▁▁▇█▅▄ | 2026-12-14 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | same-day |
| 3 | **software-engineering** (+wondershare, apply, windows-app, setup, adjust, 49 more) | 342 | 339 | 77.4k | 9.1k/d | 1.2k/d | ▁▁▁▁▁▁▁▁▁█▅▁▁▁ | 2026-12-06 | [warpdotdev/open-factory-spec](https://github.com/warpdotdev/open-factory-spec) | same-day, flat-stars |
| 4 | **rule34xxx** (+toggle, nsfw, npcs, adult, nudity, 12 more) | 63 | 63 | 10.8k | 8.3k/d | 3.4k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▂█ | 2026-12-08 | [LightningTruss/Uncensored-AI-Generation](https://github.com/LightningTruss/Uncensored-AI-Generation) | near-duplicate, same-day, flat-stars |
| 5 | **aax** (+audio-plugin, vst, distortion, saturation, mixing, 131 more) | 171 | 171 | 34.2k | 6.8k/d | 4.9k/d | ▁▁▁▁▁▁▁▁▁▇█▇▄▂ | 2026-12-09 | [Leafbranchcore1991/native-instruments-supercharger-gt](https://github.com/Leafbranchcore1991/native-instruments-supercharger-gt) | same-day, flat-stars |
| 6 | **virtual-instrument** (+composers, strings, desktop-tools, orchestral, percussion, 156 more) | 98 | 98 | 24.8k | 5.7k/d | 5.7k/d | ▁▁▁▁▁▁▁▁▁▄▅▆█▇ | 2026-12-09 | [sdk-snow/spitfire-audio-bbc-symphony-orchestra-pro](https://github.com/sdk-snow/spitfire-audio-bbc-symphony-orchestra-pro) | near-duplicate, same-day, flat-stars |
| 7 | **beginners** (+tips, tricks, initial, ehancements, unity-3d, 25 more) | 87 | 87 | 23.2k | 5.3k/d | 5.7k/d | ▁▁▁▁▁▁▁▁▁▃▄▅██ | 2026-12-09 | [Codjua59/vmix-hd](https://github.com/Codjua59/vmix-hd) | flat-stars |
| 8 | **faceonlive** (+identity-verification, sample-code, biometrics, face-sdk, liveness, 19 more) | 83 | 45 | 4.7k | 4.7k/d | 1.6k/d | ▁▁▁▁▁▁▁▁▁▁▁▁▁█ | 2026-12-18 | [4Lexsss/italian-tax-code-checker](https://github.com/4Lexsss/italian-tax-code-checker) | near-duplicate, same-day, flat-stars |
| 9 | **mesher** (+fea, cfd, portable, dassault, catia, 34 more) | 66 | 66 | 12.6k | 2.4k/d | 1.6k/d | ▁▁▁▁▁▁▁▁▁▇█▇▂▁ | 2026-12-13 | [Zeynepm696/terragen-4-creative](https://github.com/Zeynepm696/terragen-4-creative) | flat-stars |
| 10 | **producers** (+beginner-biotek-2, tracktion-biotek-2-tutorial, native-instruments-komplete, dawesome, tracktion-music-production-pc-install, 1 more) | 34 | 34 | 9.0k | 2.1k/d | 2.2k/d | ▁▁▁▁▁▁▁▁▁▃▄▅██ | 2026-12-13 | [Limaramon/reason-studios-reason](https://github.com/Limaramon/reason-studios-reason) | flat-stars |

_vel/d: each repo's stars divided by its age in days, summed. 3d/d: stars per day over the last 3 full days._

<details><summary><b>engineers</b>: 48 repos, 10.2k stars</summary>

- [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) 1.2k★ unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full…
- [kunchenguid/reav](https://github.com/kunchenguid/reav) 350★ Agent skill that reverse engineers any video - its hook, pacing, edit, camera, …
- [frankw8231/magix-sound-forge-pro-18-suite](https://github.com/frankw8231/magix-sound-forge-pro-18-suite) 333★ Magix Sound Forge Pro 18 Suite; audio editing and mastering DAW for the Windows…
- [victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d](https://github.com/victoria-cruz776/vienna-symphonic-library-vienna-mir-pro-3d) 333★ Vienna Mir Pro 3D; 3D room simulation and spatialization engine for Windows; mu…
- [Red-de5ign9847/foundry-hiero-15](https://github.com/Red-de5ign9847/foundry-hiero-15) 323★ For CAD engineers working with 3D printing, Foundry Hiero 15 is the Windows app…

</details>

<details><summary><b>designers</b>: 22 repos, 5.8k stars</summary>

- [facebookincubator/origami-oss](https://github.com/facebookincubator/origami-oss) 581★ Origami Open Source Software repository. Origami Studio is Meta's macOS design …
- [crawal01/adobe-substance-3d-sampler-2026](https://github.com/crawal01/adobe-substance-3d-sampler-2026) 337★ For 3D artists and material designers, Adobe Substance 3D Sampler 2026 is the W…
- [kenneth-bhatt/audio-imperia-chorus](https://github.com/kenneth-bhatt/audio-imperia-chorus) 337★ Audio Imperia Chorus; vocal ensemble sample library for Windows desktop; multi-…
- [juzhang1999/ai-image-enlarger-pro](https://github.com/juzhang1999/ai-image-enlarger-pro) 336★ For photographers and designers, Ai Image Enlarger Pro is the Windows app that …
- [wojcikhao41/keyshot-enterprise-2024](https://github.com/wojcikhao41/keyshot-enterprise-2024) 336★ For product designers and rendering artists, Keyshot Enterprise 2024 is the Win…

</details>

<details><summary><b>enemies</b>: 9 repos, 1.1k stars</summary>

- [Etuk-Jackson/hell-let-loose-radar](https://github.com/Etuk-Jackson/hell-let-loose-radar) 133★ Track enemies and squadmates with distance readouts in a draggable radar overla…
- [NawazHamza/arma4-radar](https://github.com/NawazHamza/arma4-radar) 133★ Mark enemies and vehicles around Arma Reforger with bearings, off-screen arrows…
- [jaedeeabrar/helldivers-2-helper](https://github.com/jaedeeabrar/helldivers-2-helper) 133★ Helldivers 2 Helper triggers Eagle airstrike codes and overlays hidden samples …
- [ogvoid4777-afk/pubg-winter-state](https://github.com/ogvoid4777-afk/pubg-winter-state) 133★ Pubg Winter State marks enemies through walls and plots vehicles on the minimap.
- [shawgaurav62-creator/radamar-fin-helper](https://github.com/shawgaurav62-creator/radamar-fin-helper) 133★ Track cashout distance and status; outline enemies through walls with health ba…

</details>

<details><summary><b>nano-banana-3</b>: 6 repos, 6.8k stars</summary>

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 3.7k★ LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) 1.4k★ Turn ONE flat image into a 60fps 2.5D parallax reel with Nano Banana 3 native R…
- [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) 1.2k★ Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites:…
- [maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) 212★ Turn ONE flat product photo or portrait into a 60fps commercial 3D spatial typo…
- [cayden970207/nb3-pixel-scene-craft](https://github.com/cayden970207/nb3-pixel-scene-craft) 177★ 🏛️ Nano Banana 3 Pixel Scene Craft — Turn 3D orthographic greyboxes or 2D layo…

</details>

<details><summary><b>ensemble</b>: 7 repos, 2.2k stars</summary>

- [Bayusite284/8dio-lacrimosa-choirs](https://github.com/Bayusite284/8dio-lacrimosa-choirs) 341★ Loads syllable-based choir phrases with legato, poly-syllabic and ostinato arti…
- [qford1991/reason-studios-friktion](https://github.com/qford1991/reason-studios-friktion) 339★ Reason Studios Friktion models bowed string physical behavior for Windows compo…
- [slow-app07/presonus-notion-7](https://github.com/slow-app07/presonus-notion-7) 335★ PreSonus Notion 7; music notation and scoring software for Windows desktop; sco…
- [Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro](https://github.com/Suryabarnes4245/vienna-symphonic-library-synchron-strings-pro) 334★ Vienna Symphonic Library Synchron Strings Pro is a virtual string ensemble libr…
- [johnsonandres/ujam-symphonic-elements-striiiings](https://github.com/johnsonandres/ujam-symphonic-elements-striiiings) 334★ Ujam Symphonic Elements Striiiings; orchestral string ensemble plugin for Windo…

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
