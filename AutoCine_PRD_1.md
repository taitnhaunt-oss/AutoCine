---
title: "AutoCine Studio — Product Requirements Document"
subtitle: "AI Director for script-driven, broadcast-grade video production"
author: "Prepared for shohan · abdulhai635a@gmail.com"
date: "v1.1 · 17 August 2026"
---

# 0. Ek Nojore (Banglish Summary)

**Ki banachchi:** Ekta web app. User dibe — (1) script, (2) voice-over audio (ba TTS chaile), (3) ek/kayekta reference video link. App nije nijei script bujhe, dorkari asset (video, image, map, icon, SFX) khuje download korbe, timeline banabe, After Effects-level effect + transition + text animation + sound design boshabe, tarpor final 1080p/4K video render kore debe.

**Sob theke boro rule:** kono ekta video clip ba image screen-e **4 second er beshi** thakbe na. Engine er bhitore eta hard constraint — script er kono beat 4s er beshi holey engine nijei oi beat ke chhoto chhoto sub-shot-e bhenge felbe (notun asset, notun crop, overlay, ba push-in + speed ramp diye).

**Kar jonno:** documentary / history / mystery channel, news-explainer channel, ar general faceless YouTube automation creator.

**Asset kotha theke:** Pexels, Pixabay, Archive.org (public domain), Wikimedia Commons, Openverse, Freesound — sob free ar legal. Protita asset er license record rakha hobe, ar per-project ekta credit/attribution file auto generate hobe.

**Army / war / country documentary er jonno (§12.3):** ei genre-tai asole sob theke bhalo free source ache — karon eisob footage bes ir bhag government banayeche, tai public domain. **DVIDS** (US DoD er sob modern military video — jet, tank, navy, combat, training), **US National Archives** (WWI, WWII, Korea, Vietnam er film ar newsreel), **Library of Congress** (historical photo, propaganda poster), **NASA**, **Wikimedia Commons** (historical figure er portrait, flag, battle map), **Europeana** (European war archive), **Internet Archive** (allowlisted PD collection). Ei source gula theke paid stock er cheye *bhalo* material pawa jay ei niche-e.

**Copyright er jonno ja ja korechi (§12):**

- **Rights Tier system** — protita asset A (public domain) / B (permissive, credit lage) / C (NC, ND, unclear — puro block) / D (user upload) tier pay. **License na thakle mane "allowed" na — direct Tier C, block.** Tier C use korar kono UI-i thakbe na.
- **Watermark:** ingest-e hard reject. Classifier + corner OCR + ekta chalak trick — clip er temporal median frame nile static watermark tikey thake kintu moving content muche jay, tai persistent watermark dhora shob theke sohoj. Ar **watermark crop kore fela hobe na** — crop korle rights problem jay na, tai ei feature banano-i nishedh.
- **Sob theke boro fadh — archival video-r bhitorer music.** Ekta 1950s US government film public domain, kintu tar soundtrack er orchestra recording alada malik er hote pare → Content ID claim khabe. Tai default rule: **archival clip er original audio puro strip kore deoa hobe** (M16.9), shudhu apnar narration + apnar music + apnar SFX thakbe. Eta-i real world-e sob theke boro claim source bondho kore.
- Arekta fadh: **"public domain composition" ≠ "public domain recording"**. Beethoven free, kintu 1998 er ekta performance copyrighted. Tai music shudhu PD/CC0 *recording* theke (Musopen etc.).
- **Dispute Pack** — protita project er jonno ekta PDF: kon asset kothay theke, kon license, kobe download, archive record ID. Claim khele 5 minute-e dispute jeta jabe.

**YouTube guideline (§12.7)** — copyright chara aro duita bipod ache, ar duita-i ei genre-e boro:

1. **"Inauthentic content" policy** (15 July 2025 theke, age "repetitious content" bola hoto). Stock clip jora diye generic video banale monetization jabe. YouTube "significant original commentary, substantive modifications" ar "audio and visual effects... that demonstrates substantive editing" chay. **Apnar app-ta ei policy-r biruddhe na — borong ekdom eitai kore.** Tai app ekta **Transformation Score** dekhabe, ar apnar nijer purono 50 project er sathe similarity check korbe jate duita video ek na dekhay.
2. **Graphic / violent content policy.** War footage-e YouTube "EDSA" (Educational, Documentary, Scientific, Artistic) exception dey — kintu shorto ta khub specific: **context ta video-r image ba audio-r bhitore thakte hobe, title ba description-e likhle hobe na.** Eta software-e enforce kora jay: gore/corpse level asset hard reject; medium band (combat, destruction) shudhu documentary project-e, ar oi shot er narration-e event/date/place bola ache kina check kore — na thakle auto context card boshiye dey.

**Sob free-te chalanor jonno — Zero-Cost Mode (§12.9):** protita paid dependency-r ekta free replacement spec kora ache — TTS → self-hosted Piper/Kokoro, LLM → open-weights, ASR → local Whisper, asset → upore-r free registry, music → Musopen/PD, render → **Remotion 3 jon porjonto free**, map → MapLibre + nijer tile server, compute → nijer machine. Ekjon operator + ekta decent GPU machine = recurring cost zero, shudhu bidyut bill. Trade-off ekta-i: local render distributed er cheye onek slow (10-min video-te 30–90 min).

**Ki diye banano hobe:** Next.js frontend, Remotion (React-based programmatic video) render engine, FFmpeg asset pipeline, WhisperX word-level timing, MapLibre map animation, Python ML workers (depth, CLIP, scene detect), Remotion Lambda distributed rendering.

**Cost:** ekta 10-minute video-r marginal cost prai **$1.50 – $2.50** (TTS + LLM + render + bandwidth). Credit model-e 5–8x margin-e sell kora jabe.

**Timeline:** 4 week spike → 10 week MVP → 12 week V1. Total ~26 week ekta chhoto team niye.

Baki puro document ta English-e — karon eta developer ar AI coding tool (Cursor / Claude Code) ke direct feed korar jonno lekha hoyeche.

\newpage

# 1. Document Control

| Field | Value |
|---|---|
| Product (working title) | **AutoCine Studio** |
| Document type | Product Requirements Document (PRD) |
| Version | 1.1 |
| Date | 17 August 2026 |
| Status | Draft for engineering review |
| Owner | shohan |
| Platform decision | Web application (browser), cloud rendering; full self-hosted Zero-Cost Mode supported (§12.9) |
| Primary verticals | Documentary / history / mystery (incl. military, war, country profiles), news & explainer, faceless YouTube automation |
| Asset policy | **Public domain and permissively licensed sources only.** No watermarked media. No NC/ND licences. Rights recorded per asset at ingest. See §12 |
| Platform policy | Engineered for YouTube monetisation and community-guideline compliance, including the inauthentic-content and graphic-content policies. See §12.7 |

**Change log**

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-08-17 | Initial full specification |
| 1.1 | 2026-08-17 | Added §12 Copyright, Licensing & Platform Safety: Rights Tier system, Free Source Registry for military/war/government archives, watermark rejection pipeline (M16), embedded-rights controls, YouTube monetisation and EDSA graphic-content gate (M17), and Zero-Cost Mode (M18). Renumbered former §12–16 to §13–17. |

\newpage

# 2. Executive Summary

## 2.1 The one-sentence product

AutoCine Studio turns a written script plus a narration track into a finished, publish-ready video with cinematic pacing, motion-graphics-grade effects, animated maps, and layered sound design — without the user ever opening After Effects or Premiere.

## 2.2 Why this can win

Today's AI video tools produce output that is instantly recognisable as AI: a stock clip sits on screen for 8–10 seconds, a single Ken Burns zoom is applied, a generic subtitle burns in, and a royalty-free lo-fi track plays underneath. Viewers scroll past it. Channels that actually retain audiences — the history, mystery and explainer channels that hold 6–10 minute average view durations — do something different: **they change what is on screen every 1.5 to 4 seconds, and every change is motivated.**

AutoCine Studio's core thesis is that this editorial behaviour is *encodable*. Shot rhythm, motivated cuts, effect selection, map reveals, sound-design accents, and B-roll variety are rules, not taste. The product is not "an AI that makes videos" — it is **an AI editor that follows a professional editing rulebook**, with a deterministic rule engine sitting between the LLM and the renderer so the output is consistent, auditable, and never lands a 9-second static shot.

## 2.3 The four defensible components

1. **The Shot Rhythm Engine** — a deterministic planner that guarantees the ≤4-second constraint, snaps cuts to word boundaries and musical downbeats, and enforces visual variety. This is the quality moat.
2. **The Effect & Motion Library** — a parameterised, composable effect library implemented as React/Remotion components (40 effects at MVP, ~85 catalogued in this document, 120+ at maturity) (camera moves, film emulation, kinetic typography, particles, map animation, dossier/archive reveals, data builds), each with a render-cost budget and an auto-selection policy.
3. **Clearance by construction** — a rights-tier system, watermark rejection at ingest, and a YouTube-policy gate that make an unlicensed, watermarked or unmonetisable output structurally unreachable rather than merely discouraged (§12). For a channel built on archival war and military footage this is not compliance overhead; it is the difference between a channel that survives 200 videos and one that gets struck at video 40.
4. **The Asset Graph** — a shared, licence-aware, semantically indexed asset library that caches everything ever fetched from providers. It exists because provider rate limits make naive per-video fetching impossible (see §7.5), and it compounds: every project makes the next project faster, cheaper and better.

## 2.4 What we are explicitly not building

Not a general-purpose NLE competing with Premiere. Not a talking-head avatar tool. Not a stock-media search engine. Not a social scheduler. See §5.2.

\newpage

# 3. Problem Statement

## 3.1 The creator's actual workflow today

A documentary-style faceless channel producing one 10-minute video per week runs roughly this loop:

| Step | Time | Pain |
|---|---|---|
| Write script | 3–5 h | Fine; this is the creator's craft |
| Record / generate narration | 0.5–1 h | Mostly solved by TTS |
| Search and download 150–250 visual assets | 4–8 h | **Brutal.** Tab-switching across 6 sites, licence uncertainty, no memory of what was used before |
| Rough assembly on timeline | 3–5 h | Repetitive; dragging clips, trimming to narration |
| Effects, transitions, titles, maps | 6–12 h | Requires After Effects skill most creators lack |
| Sound design (SFX, ducking, mastering) | 1–3 h | Usually skipped entirely → output sounds amateur |
| Export and fix | 1–2 h | Render waits, re-exports |
| **Total** | **19–36 h** | Only 3–5 h of it is creative |

Roughly **80% of production time is mechanical**. That is the addressable surface.

## 3.2 Why existing tools don't close the gap

| Category | Examples | Where it breaks for this user |
|---|---|---|
| Script-to-video SaaS | InVideo AI, Pictory, Fliki, Steve.ai | Shot durations 6–12 s, one camera move, no map animation, no real sound design, output visually homogeneous |
| Faceless-channel automation | Various "AI shorts" tools | Optimised for 30–60 s vertical clips; falls apart at 10-minute long-form |
| Browser NLEs | Canva Video, Kapwing, Veed, Clipchamp | Manual timelines with AI accessories bolted on; no shot planner, no rhythm enforcement |
| Programmatic video frameworks | Remotion, Motion Canvas, Revideo | Extremely capable, but they are developer libraries, not products — no script understanding, no asset sourcing |
| Pro tools | Premiere + After Effects | Highest ceiling, 100+ hours to learn, no automation |
| Generative video | Runway, Kling, Veo-class models | Great for a 5-second hero shot, wrong economics and wrong control surface for a 10-minute narrated documentary with 200 shots |

The white space is precise: **long-form, narration-locked, high-shot-count video with motion-graphics quality and automated asset sourcing.** No incumbent occupies it.

## 3.3 Problem statements we commit to solving

- **P1** — Asset sourcing takes 4–8 hours per video and produces licence risk. → Automated, licence-filtered, cached asset resolution.
- **P2** — Creators cannot produce After Effects–grade motion without After Effects skills. → Parameterised effect library with automatic selection.
- **P3** — AI-generated edits feel static and repetitive. → Shot Rhythm Engine with the ≤4 s cap and variety constraints.
- **P4** — Sound design is skipped, and it is the single biggest perceived-quality lever. → Automatic SFX placement, music bed selection, ducking and loudness mastering.
- **P5** — Matching a reference channel's look and pacing requires reverse-engineering by hand. → Reference video analysis producing a reusable Style Profile.

\newpage

# 4. Users

## 4.1 Primary persona — "Rafi, the documentary channel operator"

- 24, runs a 180k-subscriber history/mystery channel; publishes weekly.
- Writes his own scripts; buys TTS; hires an editor at $120/video and is unhappy with turnaround.
- Cares about: retention curve, visual variety, sourcing archival-feeling footage, copyright safety.
- Success for Rafi: script in at 9pm, reviewable rough cut by 9:20pm, published video same night, editor cost eliminated.
- Willingness to pay: $50–150/month (currently spending ~$480/month on editing).

## 4.2 Secondary persona — "Nusrat, the news-explainer producer"

- Works at a small digital news desk; needs 2–4 explainer videos per day on breaking topics.
- Needs: fast turnaround, animated maps and charts, lower-thirds, brand-consistent typography, factual overlays.
- Cares about speed and template consistency far more than cinematic texture.
- Success: 90-second explainer from script to export in under 6 minutes, on-brand every time.

## 4.3 Tertiary persona — "Imran, the automation operator"

- Runs 8 faceless channels across niches; volume is the business model.
- Needs: batch/API mode, per-channel style memory so channels don't look identical, predictable unit cost.
- Cares about cost per video and API access. Will be the highest-revenue segment but must not be allowed to degrade output quality into spam.

## 4.4 Anti-persona

Professional editors who want frame-level control of everything. We serve them only as an *export target* (M12.6, EDL/XML export), not as the primary UI.

\newpage

# 5. Goals, Non-Goals, Success Metrics

## 5.1 Goals

| # | Goal | Measured by |
|---|---|---|
| G1 | Cut production time for a 10-minute narrated video from ~25 h to under 60 min of human effort | Median human-touch time per published project |
| G2 | Output quality indistinguishable from a competent $100–200 freelance edit | Blind A/B panel: ≥50% preference vs freelance baseline |
| G3 | AI's first pass is usable, not a starting sketch | **Shot Acceptance Rate ≥ 80%** (shots not swapped, deleted or retimed by the user) |
| G4 | Zero licence surprises and zero watermarked media | 100% of delivered projects carry a complete licence manifest and a Dispute Pack; 0 watermarked assets in delivered renders; 0 substantiated takedowns |
| G7 | Every delivered video is monetisation-ready and policy-compliant on YouTube | Transformation Score above threshold on 100% of exports; 0 exports containing hard-rejected graphic material |
| G5 | Unit economics that support a $29–99 subscription | Marginal cost ≤ $0.25 per rendered minute at Phase-2 scale |
| G6 | The ≤4 s rule is never violated silently | Automated QC gate; 0 unflagged violations in delivered renders |

## 5.2 Non-goals (Phase 1 and 2)

- Talking-head or avatar generation.
- Mobile-native apps (responsive web review only).
- Real-time multi-user collaborative editing (single-editor locking is sufficient).
- Frame-level keyframe graph editing / bezier curve UI.
- Paid stock integrations (Storyblocks, Getty, Envato) — deferred to Phase 3.
- Full generative video models as the primary asset source — Phase 3, and only as gap-fill.
- Social publishing scheduler.

## 5.3 Success metrics

**North star:** publish-ready minutes rendered per active user per week.

| Layer | Metric | Target (6 months post-launch) |
|---|---|---|
| Quality | Shot Acceptance Rate | ≥ 80% |
| Quality | Projects exported without a re-render | ≥ 70% |
| Speed | Time-to-first-preview (10-min script) | ≤ 8 min p50, ≤ 15 min p95 |
| Speed | Final 1080p render, 10-min video | ≤ 12 min p50 |
| Engagement | Week-4 retention (paid) | ≥ 55% |
| Engagement | Median projects per paid user per month | ≥ 4 |
| Business | Free → paid conversion | ≥ 5% |
| Business | Gross margin | ≥ 80% |
| Cost | COGS per rendered minute | ≤ $0.25 |
| Trust | Asset-cache hit rate (reduces provider dependence) | ≥ 65% by month 6 |

\newpage

# 6. Product Overview

## 6.1 The mental model we present to users

Three nouns, in this order:

1. **Brief** — what the user provides: script, voice, references, style.
2. **Storyboard** — what the AI produces: an ordered list of shots, each ≤ 4 s, each with an asset, motion, effects and sound. This is the reviewable artefact and the primary editing surface.
3. **Render** — the finished file.

The Storyboard is the product's centre of gravity. Users approve, swap, lock and regenerate at the *shot* level, not the keyframe level. A user who never opens the timeline should still ship a great video.

## 6.2 End-to-end flow

```
BRIEF                    PLAN                         BUILD                    SHIP
─────                    ────                         ─────                    ────
script text        →  audio spine (word-level    →  asset resolution     →  proxy preview
narration audio       timestamps, pauses,           (search → rank →        (480p, fast)
   or TTS voice       beats, downbeats)             download → cache)         ↓
reference links    →  script understanding       →  motion + effect       →  storyboard review
style preset          (beats, entities, intent,      assignment              (swap / lock /
aspect + pacing        emotion, visual need)         ↓                        regenerate)
                   →  style profile             →  audio design              ↓
                      (from reference video)        (music, SFX, duck,    →  final render
                   →  SHOT PLAN                      LUFS master)            (Lambda, 1080p/4K)
                      (Rhythm Engine: ≤4 s cap,   →  EDL assembly            ↓
                       variety, cut snapping)        (Remotion props)     →  QC gate + deliver
                                                                              + licence manifest
```

## 6.3 Module map

| ID | Module | One-line responsibility |
|---|---|---|
| M1 | Intake | Accept script, audio, reference links, style, format |
| M2 | Audio Spine | Word-level timing, pauses, beats, music downbeats |
| M3 | Reference Analyser | Turn reference videos into a Style Profile |
| M4 | Script Understanding | Script → narrative beats + visual intents |
| M5 | Shot Rhythm Engine | Beats → shot list obeying the ≤4 s and variety rules |
| M6 | Asset Resolver | Find, rank, download, normalise, cache assets |
| M7 | Motion & Effect Engine | Assign and parameterise camera moves, transitions, FX |
| M8 | Map Engine | Animated cartography |
| M9 | Data Engine | Charts, counters, comparisons, timelines |
| M10 | Audio Design | Music bed, SFX placement, ducking, mastering |
| M11 | Storyboard & Timeline UI | Human review and correction |
| M12 | Render Farm | Proxy and final rendering, queueing, retries |
| M13 | QC Gate | Automated pre-delivery quality checks |
| M14 | Licence Ledger | Per-asset rights tracking and credit generation |
| M15 | Accounts, Credits, Billing | Auth, entitlements, metering |
| M16 | Rights & Watermark Screening | Rights tiering, watermark/overlay rejection, embedded-rights controls (§12.2–12.6) |
| M17 | Platform Safety Gate | YouTube monetisation readiness and graphic-content/EDSA compliance (§12.7) |
| M18 | Zero-Cost Mode | Free/self-hosted adapter for every pipeline stage (§12.9) |

Modules M1–M5 are "Plan". M6–M10 are "Build". M11–M15 are "Ship and operate". M16–M18 are cross-cutting: they constrain every other module rather than sitting at one pipeline stage.

\newpage
# 7. Functional Requirements

Requirement IDs are stable. `MUST` = Phase 1 (MVP). `SHOULD` = Phase 2 (V1). `MAY` = Phase 3.

## 7.1 M1 — Intake

| ID | Requirement | Priority |
|---|---|---|
| M1.1 | Accept script as pasted text, `.txt`, `.md`, `.docx`, or Google Docs URL. Max 20,000 words. | MUST |
| M1.2 | Accept narration audio as `.mp3`, `.wav`, `.m4a`, `.flac` up to 500 MB / 120 min. | MUST |
| M1.3 | If no audio is supplied, generate narration via TTS with voice selection, speed, and per-paragraph emphasis markers. | MUST |
| M1.4 | Accept 1–5 reference video URLs (YouTube, Vimeo, direct file) *or* uploaded reference files. | SHOULD |
| M1.5 | Accept a style preset: `documentary-dark`, `history-archive`, `mystery-tense`, `news-explainer`, `motivational`, `custom`. | MUST |
| M1.6 | Accept output format: aspect ratio (16:9, 9:16, 1:1, 4:5), resolution (1080p / 1440p / 4K), fps (24 / 30 / 60). | MUST |
| M1.7 | Accept pacing profile: `calm` (2.8–4.0 s), `standard` (2.0–3.2 s), `rapid` (1.0–2.0 s). Default `standard`. | MUST |
| M1.8 | Accept a brand kit: logo, 2 fonts, 5-colour palette, lower-third template, intro/outro clips. | SHOULD |
| M1.9 | Detect script/narration mismatch (audio says something the script doesn't) and offer to re-align to the audio transcript as source of truth. | MUST |
| M1.10 | Save any brief as a reusable **Channel Profile** so subsequent projects inherit voice, style, pacing and brand. | SHOULD |
| M1.11 | Batch intake: CSV or API submission of N briefs, each producing an independent project. | MAY |

**Design note on M1.9:** the audio is always the timing authority. If the script and the transcript diverge by more than 8% token-level edit distance, we plan against the transcript and show the user a diff, because a shot plan built on text the narrator never said will desynchronise the entire video.

## 7.2 M2 — Audio Spine

The Audio Spine is the temporal skeleton every downstream decision hangs off. Nothing is planned in "abstract" time.

| ID | Requirement | Priority |
|---|---|---|
| M2.1 | Transcribe narration with **word-level timestamps** and confidence scores (WhisperX-class forced alignment). | MUST |
| M2.2 | Emit sentence and clause segmentation with start/end times. | MUST |
| M2.3 | Detect silence and breath gaps ≥ 120 ms; classify as `micro-pause`, `beat-pause` (≥ 400 ms), `section-break` (≥ 900 ms). | MUST |
| M2.4 | Detect narration emphasis: relative loudness, pitch peaks, and speech-rate spikes per word. | SHOULD |
| M2.5 | If a music bed is chosen, extract tempo (BPM), downbeat grid, and energy envelope. | SHOULD |
| M2.6 | Produce a **Cut Candidate Set**: every timestamp where a cut would be editorially safe, ranked. Ranking: section-break > beat-pause > downbeat coincident with word boundary > word boundary > micro-pause > mid-word (forbidden). | MUST |
| M2.7 | Normalise narration to −16 LUFS integrated before analysis so thresholds are consistent. | MUST |
| M2.8 | Support multi-speaker narration via diarisation, exposing speaker labels to the planner. | MAY |

**Why M2.6 matters:** the Rhythm Engine never chooses arbitrary cut times. It chooses from the Cut Candidate Set. This single design decision is the difference between an edit that feels intentional and one that feels like a slideshow on a timer.

## 7.3 M3 — Reference Analyser

Converts reference videos into a machine-readable **Style Profile**. We extract *editorial statistics and style vectors*, never the reference's pixels or audio.

| ID | Requirement | Priority |
|---|---|---|
| M3.1 | Download / ingest reference video at ≤ 720p for analysis only; delete source media after analysis, retain only derived metrics. | SHOULD |
| M3.2 | Shot boundary detection (content-aware + adaptive threshold) producing shot durations. | SHOULD |
| M3.3 | Compute pacing statistics: mean, median, p10, p90 shot length; cuts per minute; shot-length histogram. | SHOULD |
| M3.4 | Classify transition types at each boundary (hard cut / dissolve / whip / zoom-punch / flash / wipe) and their frequency. | SHOULD |
| M3.5 | Extract colour grade signature: average LUT-space transform, saturation, contrast curve, dominant hue clusters, black-point lift. | SHOULD |
| M3.6 | Extract typography signature: detect on-screen text regions, position zones, approximate weight/size, animation family. | MAY |
| M3.7 | Detect texture/overlay usage: film grain intensity, vignette strength, letterboxing, glow/halation, VHS artefacts. | SHOULD |
| M3.8 | Detect structural rhythm: cold-open length, hook position, chapter card frequency, music-only breathing gaps. | MAY |
| M3.9 | Output a `StyleProfile` JSON (§9.3) with confidence per field; low-confidence fields fall back to preset defaults. | SHOULD |
| M3.10 | Present the derived profile to the user as human-readable sliders ("cuts every 2.4 s", "grain 35%", "cool-teal grade") that they can override. | SHOULD |

**Explicit boundary:** M3 produces *statistics and style parameters*. It does not copy shots, audio, music, or graphics from the reference. The UI must state this, and the analysis job must hard-delete ingested reference media within 24 hours. This keeps the feature clearly on the right side of copyright and is worth saying out loud in the product.

## 7.4 M4 — Script Understanding

| ID | Requirement | Priority |
|---|---|---|
| M4.1 | Segment the script into **narrative beats** — the smallest unit carrying one visual idea (typically one clause to two sentences). | MUST |
| M4.2 | For each beat extract: entities (person, place, organisation, object, date, number), topic, emotional valence and intensity, narrative function (`hook`, `setup`, `evidence`, `turn`, `reveal`, `stat`, `quote`, `transition`, `payoff`, `cta`). | MUST |
| M4.3 | Assign each beat a **visual intent** from a closed vocabulary: `literal-broll`, `abstract-mood`, `location-map`, `portrait`, `document-artifact`, `data-chart`, `archival-footage`, `text-emphasis`, `object-detail`, `crowd-scene`, `nature-scene`, `technology`, `reenactment`. | MUST |
| M4.4 | Generate 3–6 **asset search queries** per beat, ordered from specific to generic, each with a target media type and orientation. | MUST |
| M4.5 | Mark beats that require geographic visualisation (→ M8) or numeric visualisation (→ M9). | MUST |
| M4.6 | Flag beats making claims about **named real people or specific events** so the Asset Resolver never substitutes an unrelated stock face. Such beats must resolve to a verified-identity asset or fall back to `abstract-mood`. | MUST |
| M4.7 | Detect and preserve the hook (first 15 s) as a special high-density section: shorter shots, stronger effects, and the strongest available asset. | MUST |
| M4.8 | Detect chapter boundaries and propose chapter cards. | SHOULD |
| M4.9 | Cache beat analysis keyed by script hash so re-runs are free. | MUST |

**M4.6 is a safety requirement, not a nicety.** Putting a random stock person's face under a narration line about a named criminal, victim, or public figure is defamatory and is the single most likely way this product creates real-world harm and legal exposure. The planner must be structurally unable to do it.

## 7.5 M6 — Asset Resolver

### 7.5.1 Providers

| Provider | Media | Licence model | Documented limit | Role |
|---|---|---|---|---|
| Pexels | photo, video | Free for commercial use under Pexels licence; attribution requested | 200 req/hour, 20,000 req/month (raisable on request) | Primary modern B-roll |
| Pixabay | photo, video, music, SFX | Pixabay Content Licence | 100 req/60 s; responses must be cached 24 h; permanent hotlinking prohibited | Secondary B-roll, volume |
| Internet Archive | film, photo, audio | Varies per item — **allowlisted public-domain collections only** | No hard published quota; must throttle politely | Archival / historical footage |
| Wikimedia Commons | photo, map, diagram | CC0 / CC-BY / PD, per file | Courtesy limits; User-Agent required | Portraits, historical images, maps, flags |
| Openverse | photo, audio | CC / PD aggregated | Documented per-key limits | Long-tail coverage |
| Freesound | SFX, ambience | Per-sound: CC0 / CC-BY / CC-BY-NC — filter to CC0 + CC-BY only | 60 req/min, 2,000 req/day; OAuth2 required for original-file download | Sound effects library |

| ID | Requirement | Priority |
|---|---|---|
| M6.1 | Query providers in parallel per search query, with a per-provider token-bucket rate limiter and exponential backoff on 429. | MUST |
| M6.2 | **Never** hotlink provider URLs in rendered output or persistent UI; download to our own object storage first. | MUST |
| M6.3 | Rank candidates by a composite score (§7.5.3) and select the winner; retain runners-up as one-click alternates in the UI. | MUST |
| M6.4 | Normalise every downloaded asset: transcode video to a common intermediate (H.264 yuv420p, target fps, ≤ 3840 px wide), generate a 480p proxy, extract 3 thumbnails, compute perceptual hash and CLIP embedding. | MUST |
| M6.5 | Store assets in a global **Asset Graph** keyed by content hash, with provider metadata, licence, author, source URL, embedding, tags, and usage counters. | MUST |
| M6.6 | Resolve future searches against the Asset Graph *first* via vector similarity; only call providers when local recall is insufficient. Target ≥ 65% cache hit rate at scale. | MUST |
| M6.7 | Reject assets that fail quality gates: < 1280 px on the long edge for video, < 1600 px for stills, visible watermark (see M16.1–M16.8 for the full screening pipeline), letterboxed-in-source, > 60% static frame similarity (a "still pretending to be video"), or duration < 2 s. | MUST |
| M6.8 | Enforce variety at selection time: never reuse the same asset within 25 s of screen time; never take more than 3 clips from the same source video in one project without a user override. | MUST |
| M6.9 | For every asset, persist licence type, attribution string, and source URL to the Licence Ledger (M14) at download time — not at export time. | MUST |
| M6.10 | Provide manual asset search + upload so the user can drop in their own footage, and pin it to a shot. | MUST |
| M6.11 | Gap-fill with generative image/video models when no acceptable asset is found, clearly labelled as AI-generated in the ledger. | MAY |
| M6.12 | Respect `robots.txt`, send an identifying User-Agent with contact address, and honour provider ToS on automated access; maintain a per-provider compliance document. | MUST |
| M6.13 | Extend the provider set with the public-domain government and heritage archives in §12.3.1 (DVIDS, NARA, Library of Congress, NASA, Europeana) — these are the primary source of military, war and country-documentary material and are Tier A by default. | MUST |
| M6.14 | Every asset must pass M16 rights tiering and watermark screening before it becomes selectable. The Resolver cannot see an unscreened asset. | MUST |

### 7.5.2 The rate-limit problem (critical architecture driver)

A 10-minute video at a 3-second average shot length needs roughly **200 shots**. At 3 search queries per beat plus download calls, a naive implementation issues **600–900 provider requests for one video**. Pexels' documented default is 200 requests per hour. **A single video would exhaust the hourly quota three to four times over.** This is not a tuning problem; it invalidates the naive design.

Mitigations, all required in Phase 1:

1. **Asset Graph first.** Semantic search over already-owned assets, using CLIP embeddings in pgvector. Provider calls become the exception path.
2. **Query batching and deduplication.** Beats sharing near-identical visual intent (cosine similarity > 0.9 on query embedding) share one provider call.
3. **Result over-fetching.** Request 80 results per query, not 15, and bank the surplus in the Asset Graph even if unused now.
4. **Global scheduler.** Provider budgets are an org-wide resource governed by a central token bucket, not per-project. Projects queue against it.
5. **Multi-provider fan-out** with per-provider affinity by intent (archival → Archive.org; portrait/historical → Wikimedia; modern B-roll → Pexels/Pixabay).
6. **Negotiate elevated limits.** Both Pexels and Pixabay grant higher quotas to compliant integrations that demonstrate correct attribution; pursue this before launch as a formal task, not an afterthought.
7. **Pre-warm thematic libraries.** For our three launch verticals, pre-ingest curated corpora (e.g. 40k archival clips, 20k historical portraits, 15k map plates) so cold-start projects hit local cache immediately.

### 7.5.3 Asset ranking score

```
score = 0.34 · semantic_relevance      (CLIP text↔asset similarity vs beat query)
      + 0.16 · technical_quality       (resolution, bitrate, sharpness, noise)
      + 0.14 · motion_suitability      (has usable motion; not a static "video";
                                        motion direction compatible with planned camera move)
      + 0.12 · style_fit               (colour/contrast distance from StyleProfile grade)
      + 0.10 · novelty                 (penalise assets already used by this channel/project)
      + 0.08 · composition_fit         (subject placement leaves room for planned text/overlay;
                                        safe-area clean; aspect crop viability)
      + 0.06 · licence_preference      (CC0/PD > permissive-with-attribution)
      − penalties                      (watermark, face-in-sensitive-context, duplicate pHash,
                                        provider quota pressure)
```

All weights live in config and are A/B testable. `composition_fit` is where a lot of perceived quality hides: an asset with the subject dead-centre is a poor choice for a shot that needs a lower-third.

\newpage

## 7.6 M5 — The Shot Rhythm Engine (the ≤ 4-second rule)

This is the most important section in the document. It is the mechanism behind the user's core requirement: *no single video or image may occupy the screen for more than 4 seconds.*

### 7.6.1 Constraints

| ID | Constraint | Value |
|---|---|---|
| SR.1 | **Hard maximum on-screen duration for any single asset** | **4.00 s** — absolute; violation blocks export |
| SR.2 | Target shot duration | Pacing profile: calm 2.8–4.0 s · standard 2.0–3.2 s · rapid 1.0–2.0 s |
| SR.3 | Absolute minimum shot duration | 0.5 s (0.35 s inside a designated stutter/montage burst) |
| SR.4 | Maximum consecutive sub-shots derived from one source asset | 2 |
| SR.5 | Maximum cumulative screen time for one source asset per project | 8.0 s |
| SR.6 | Minimum gap before an asset may reappear | 25 s |
| SR.7 | Cuts must land on a member of the Cut Candidate Set | Always; mid-word cuts forbidden |
| SR.8 | Beat-sync tolerance when a music bed exists | Snap to downbeat if within ±150 ms of the chosen cut point |
| SR.9 | Hook section (0–15 s) shot duration multiplier | ×0.75 of profile target |
| SR.10 | Maximum consecutive shots using the same effect family | 2 |
| SR.11 | Maximum consecutive shots using the same transition type | 1 (excluding hard cut, capped at 4) |

### 7.6.2 Algorithm

```
INPUT : beats[]          from M4, each with start/end from the Audio Spine
        cutCandidates[]  from M2.6, ranked
        styleProfile     from M3 or preset
        pacing           target range [tmin, tmax]

STEP 1 — SEGMENT
  For each beat, compute duration d.
  If d ≤ tmax and d ≤ 4.0 :  emit one shot spanning the beat.
  Else                     :  n = ceil(d / clamp(target, tmin, 4.0))
                              choose n−1 internal split points from cutCandidates
                              restricted to (beat.start, beat.end), maximising
                              Σ candidateRank while keeping every resulting
                              segment within [tmin, 4.0].
                              (Solved as a shortest-path / DP over candidates —
                               deterministic, no randomness.)

STEP 2 — POPULATE
  For each shot, request an asset from M6 using the parent beat's queries.
  If M6 returns fewer distinct acceptable assets than there are shots in the beat,
  apply the SUB-SHOT LADDER in priority order:
    (a) distinct new asset                      — always preferred
    (b) different framing of the same asset      — a different crop region with
        < 40% area overlap AND a different camera-move vector; counts as a new
        shot only if a transition ≥ "soft" is applied. Subject to SR.4 and SR.5.
    (c) composition change via overlay layer     — map reveal, document/dossier
        overlay, data build, or full-frame kinetic text over a dimmed base
    (d) temporal recomposition                   — speed ramp + push-in, freeze-
        frame punch, or reverse; changes the frame enough to read as a new shot
    (e) generative gap-fill (Phase 3) or graceful degradation: split the beat
        differently and borrow an asset from an adjacent, thematically compatible beat

STEP 3 — ENFORCE VARIETY
  Sweep the shot list; repair violations of SR.4–SR.6 and SR.10–SR.11 by
  swapping in runner-up assets or alternate effects from the candidate pools.
  Repair is iterative with a bounded number of passes (default 4); any residual
  violation is surfaced as a warning, never silently kept.

STEP 4 — REFINE RHYTHM
  Apply a rhythm curve rather than uniform pacing:
    · hook (0–15 s)            → ×0.75 duration (faster)
    · evidence / stat beats     → ×0.9, plus a held emphasis frame
    · reveal / turn beats       → allow a single 4.0 s shot at maximum length
                                  with strong internal motion (motion is what
                                  earns the length)
    · section breaks            → insert a 0.6–1.2 s breathing shot: chapter
                                  card, black frame with SFX tail, or texture plate
  Never allow three consecutive shots of near-identical duration (±5%) — that
  regularity is precisely what makes automated edits feel mechanical. Introduce
  ±12% seeded jitter, deterministic per project seed.

STEP 5 — VALIDATE
  Assert every shot ∈ [SR.3, 4.0]; every asset's cumulative screen time ≤ SR.5;
  every cut ∈ cutCandidates. Emit a machine-readable violation report.
  Any SR.1 violation is a hard export blocker.

OUTPUT : ShotPlan (§9.2)
```

### 7.6.3 Why "motion earns length"

A 4-second shot is only acceptable if the frame is *changing* across those 4 seconds. The engine therefore couples duration to internal motion: any shot longer than 2.5 s must carry at least one continuous transform (camera push ≥ 6% scale change, parallax displacement, particle field, progressive text reveal, or map camera move). A 3.5-second static frame is treated as a rule violation even though it satisfies SR.1. This is encoded as constraint **SR.12**.

### 7.6.4 User overrides

Users can pin a shot (`locked: true`) with a duration above 4 s. The engine respects it, marks it `overrideReason: "user"`, exempts it from QC, and shows a persistent inline note. Automation must be overridable, but never accidentally.

\newpage

## 7.7 M7 — Motion & Effect Engine

### 7.7.1 Structure

Every effect is a **parameterised, composable Remotion component** with a declared descriptor:

```ts
interface EffectDescriptor {
  id: string;                  // "camera.push_in"
  family: EffectFamily;        // camera | transition | text | texture | particle
                               // | map | data | composite | speed | color
  label: string;
  params: JSONSchema;          // typed, with ranges and defaults
  renderCost: 1 | 2 | 3 | 4 | 5;   // relative GPU/CPU cost budget unit
  worksOn: ("video" | "image" | "map" | "chart" | "text" | "any")[];
  styleTags: string[];         // "cinematic", "archival", "news", "tense", "clean"
  minDuration: number;         // seconds
  maxDuration: number | null;
  conflictsWith: string[];     // effects that must not co-occur on one shot
  requiresSfx: string | null;  // suggested SFX category (see M10)
  deterministic: boolean;      // true = seeded, frame-reproducible
}
```

| ID | Requirement | Priority |
|---|---|---|
| M7.1 | Ship ≥ 40 effects at MVP, ≥ 90 at V1, ≥ 120 at Phase 3. | MUST |
| M7.2 | Effects must be deterministic under a project seed — identical inputs produce byte-identical frames. | MUST |
| M7.3 | Auto-select effects per shot from `(visual intent × narrative function × emotion × style profile × variety history)`, using a weighted policy table, not free-form LLM output. | MUST |
| M7.4 | Enforce a per-shot **render cost budget** (default 7 units); the selector drops the lowest-value effect when over budget. | MUST |
| M7.5 | Support effect stacking with a defined compositing order: base asset → camera transform → colour/LUT → composite overlays → particles → texture/grain → text → transition. | MUST |
| M7.6 | Every effect must expose all parameters in the UI for manual adjustment. | MUST |
| M7.7 | Support importing After Effects–authored animations as Lottie JSON for title cards, lower-thirds and icon animation. | SHOULD |
| M7.8 | Cache rendered effect passes by `(assetHash, effectId, params, duration, resolution)` so repeated renders and re-renders are near-free. | MUST |
| M7.9 | Depth-based 2.5D parallax: monocular depth estimation on stills → layer separation → 3D camera move. | SHOULD |
| M7.10 | Per-shot "regenerate look" that reshuffles effect selection with a new sub-seed while keeping the asset and timing. | MUST |

### 7.7.2 Effect library catalogue

**Family A — Camera & Framing** (`worksOn: video, image`)

| Effect | Notes | Cost |
|---|---|---|
| Push in / pull out (Ken Burns) | Eased scale 100→112%, subject-aware anchor | 1 |
| Pan left / right / up / down | Requires headroom in source | 1 |
| Diagonal drift | Subtle combined pan+scale, documentary default | 1 |
| Handheld shake | Seeded 2D noise + micro-rotation; intensity 0–100 | 2 |
| Rack focus | Depth-guided blur pull between two focal planes | 3 |
| 2.5D parallax | Depth map → 3–5 layers → true 3D camera move | 4 |
| Dolly zoom (Vertigo) | Scale + inverse FOV; reveal beats only | 4 |
| Orbit / arc | Depth-based, stills only | 4 |
| Match-frame push | Continues the previous shot's motion vector across the cut | 2 |
| Crop reframe | Wide → medium → detail; the workhorse of sub-shot ladder step (b) | 1 |

**Family B — Transitions**

| Effect | Notes | Cost |
|---|---|---|
| Hard cut | Default; ~65% of all transitions | 0 |
| Cross dissolve | Time passage; 8–20 frames | 1 |
| Film burn / light leak | Archival, chapter changes | 2 |
| Whip pan | Motion-matched; pairs with pan effects | 2 |
| Zoom-blur punch | High-energy; hook and stat beats | 2 |
| Glitch / RGB split / datamosh | Tension, technology, corruption themes | 3 |
| Luma / shape wipe | News and explainer | 1 |
| Flash frame | White or coloured 2–4 frame impact | 1 |
| Ink bleed / paper tear | History and archive style | 3 |
| Roll / projector flicker | 8mm/16mm feel | 2 |
| Morph / smear cut | Adjacent similar frames only | 4 |
| Blur dissolve | Soft, memory/flashback | 1 |

**Family C — Text & Typography**

| Effect | Notes | Cost |
|---|---|---|
| Word-synced kinetic captions | Driven by M2.1 word timestamps; per-word pop/scale/colour | 2 |
| Typewriter reveal | Documents, dates, quotes | 1 |
| Mask slide reveal | Clean, news-safe | 1 |
| Blur / focus-in | Cinematic titles | 1 |
| Character stagger + 3D flip | Titles and chapter cards | 2 |
| Lower third (branded) | Brand kit driven; safe-area aware | 1 |
| Chapter / section card | Full-frame, optional texture plate | 1 |
| Big-number counter | Odometer roll, easing; for stat beats | 2 |
| Pull-quote card | Attribution line, quote marks, source | 1 |
| Redacted / classified reveal | Black bars retracting off text | 2 |
| Headline stack | News: multiple headlines cascading | 2 |
| Subtitle burn-in | Style presets, contrast-checked, WCAG-aware | 1 |

**Family D — Texture, Grade & Optics**

| Effect | Notes | Cost |
|---|---|---|
| Film grain (8mm / 16mm / 35mm) | Seeded, resolution-independent | 2 |
| Dust, hair & scratches | Archival plate overlay | 2 |
| VHS / tracking error | Era-specific | 2 |
| Halation & bloom | Highlight rolloff, cinematic | 2 |
| Vignette | Radial, adjustable falloff | 1 |
| Chromatic aberration | Edge-weighted RGB offset | 1 |
| Lens dirt / flare | Directional, motion-linked | 2 |
| LUT grade presets | Doc-teal, archive-sepia, noir, cold-thriller, warm-nostalgia, news-neutral | 1 |
| Auto shot match | Normalises neighbouring shots' exposure/white balance so the cut doesn't flash | 2 |
| Day-for-night | Luminance remap + blue shift | 2 |
| Letterbox / aspect mask | Cinematic 2.39:1 bars | 0 |

**Family E — Particles, Light & Atmosphere**

| Effect | Notes | Cost |
|---|---|---|
| Dust motes | Depth-parallaxed, god-ray friendly | 2 |
| God rays / volumetric light | Directional, source-aware | 3 |
| Fog / smoke / haze drift | Mystery and tension | 3 |
| Rain / snow / embers | Seasonal and dramatic | 3 |
| Bokeh field | Foreground depth cue | 2 |
| Energy pulse / shockwave | Impact accents on stat beats | 2 |
| Ambient light flicker | Fire, screen, projector | 2 |

**Family F — Composite & Archive**

| Effect | Notes | Cost |
|---|---|---|
| Split screen (2 / 3 / 4 up) | Comparison beats | 1 |
| Picture-in-picture | Inset with border and shadow | 1 |
| Photo collage / stack | Multiple stills as a montage in one shot | 2 |
| Polaroid / photo frame | Physical-object feel with shadow | 1 |
| Newspaper clipping | Auto-generated headline layout, aged paper | 2 |
| Dossier / case-file reveal | Folder open, stamped, paperclip, redactions — the mystery-genre signature | 3 |
| Blueprint / schematic overlay | Technical explainer | 2 |
| Evidence board with red string | Connections between entities | 3 |
| Screen replacement / device mockup | Show a phone or monitor in-frame | 3 |
| Scan lines / X-ray / thermal | Stylised looks | 2 |

**Family G — Speed & Time**

| Effect | Notes | Cost |
|---|---|---|
| Speed ramp | Ease into or out of slow motion | 2 |
| Freeze frame + punch | Emphasis; pairs with impact SFX | 1 |
| Time remap curve | Manual velocity graph | 3 |
| Reverse | Sparingly | 1 |
| Stutter / beat-cut burst | 3–6 micro-cuts on the music grid | 2 |
| Optical-flow slow motion | Frame interpolation for smooth 0.4× | 5 |

**Family H — Map** (see M8) · **Family I — Data** (see M9)

### 7.7.3 Effect auto-selection policy (excerpt)

| Visual intent | Narrative function | Emotion | Typical stack |
|---|---|---|---|
| `archival-footage` | evidence | tense | crop reframe + archive-sepia LUT + 16mm grain + dust/scratches + film-burn out |
| `location-map` | setup | neutral | map flyTo + route draw + label typewriter + soft vignette |
| `data-chart` | stat | assertive | bar build + big-number counter + flash frame in + energy pulse |
| `portrait` | reveal | ominous | 2.5D parallax slow push + cold-thriller LUT + vignette + low rumble bed |
| `document-artifact` | evidence | curious | dossier reveal + typewriter + redacted reveal + paper SFX |
| `abstract-mood` | transition | reflective | slow drift + blur dissolve + fog drift + halation |
| `crowd-scene` | payoff | uplifting | pull-out + warm-nostalgia LUT + handheld 15% + light leak |
| `technology` | setup | neutral | scan lines + blueprint overlay + glitch transition |

The full table is a configuration artefact (~120 rows) maintained in `config/effect-policy.yaml`, versioned, and A/B testable. Crucially, an LLM may *propose* stacks, but only descriptors that exist in the registry and pass the conflict/cost validator ever reach the renderer.

\newpage

## 7.8 M8 — Map Engine

| ID | Requirement | Priority |
|---|---|---|
| M8.1 | Render animated maps from a declarative spec (centre, zoom, bearing, pitch, style, markers, routes, labels). | MUST |
| M8.2 | Camera moves: `flyTo`, `easeTo`, orbit around a point, zoom-to-bounds, sequential multi-stop tours. | MUST |
| M8.3 | Route animation: progressive polyline draw with a moving head marker; great-circle arcs for long distances. | MUST |
| M8.4 | Marker animation: pin drop with bounce and shadow, pulsing radius, numbered sequence reveal. | MUST |
| M8.5 | Region highlight: country/state polygon fill and stroke animation from Natural Earth boundary data. | MUST |
| M8.6 | Map style presets matched to video style: `dark-documentary`, `vintage-parchment`, `satellite`, `terrain`, `minimal-news`, `blueprint`. | MUST |
| M8.7 | Historical/animated borders: interpolate boundary changes across a date range for history content. | MAY |
| M8.8 | Data overlays: choropleth fill, heat layer, proportional bubbles, animated flow lines. | SHOULD |
| M8.9 | **Deterministic rendering:** map animations are pre-rendered by a dedicated worker to a frame sequence or intermediate video, then composited as a normal asset. Live map tile loading inside the render worker is prohibited — network variance would produce missing tiles and non-reproducible frames. | MUST |
| M8.10 | Self-host vector tiles (OpenMapTiles-class) to avoid per-render tile API costs and rate limits at scale; cache rendered map clips by spec hash. | SHOULD |
| M8.11 | Geocode place names extracted by M4 to coordinates, with a disambiguation UI when confidence is low. | MUST |

**M8.9 is a hard architectural rule.** It is the single most common failure mode when combining WebGL maps with programmatic video: a tile that arrives 40 ms late produces a grey rectangle in a delivered frame. Pre-bake, hash, cache, composite.

## 7.9 M9 — Data Engine

| ID | Requirement | Priority |
|---|---|---|
| M9.1 | Parse numeric claims from the script (values, units, percentages, currencies, dates, comparisons) into a structured series. | SHOULD |
| M9.2 | Chart types: animated bar, bar race, line reveal, area build, donut/pie build, stacked bar, scatter, waffle, proportional comparison. | SHOULD |
| M9.3 | Timeline visualisation: horizontal date axis with sequential event reveals synced to narration. | SHOULD |
| M9.4 | Big-stat card: number counter + label + source line. | MUST |
| M9.5 | Comparison split: two values side by side with animated proportional bars. | SHOULD |
| M9.6 | All charts inherit brand-kit typography and palette, and follow accessible categorical-colour rules (colour-blind-safe, ≥ 3:1 contrast against background). | MUST |
| M9.7 | Charts render as timed builds synced to narration word timestamps, not as static images. | SHOULD |
| M9.8 | Accept user-supplied CSV/XLSX to drive a chart. | MAY |
| M9.9 | Every chart carries an optional source attribution line; if the script cites a source, populate it automatically. | SHOULD |

## 7.10 M10 — Audio Design

Sound design is the highest quality-per-engineering-hour lever in this product, and the one competitors neglect most.

| ID | Requirement | Priority |
|---|---|---|
| M10.1 | Select a music bed matched to the Style Profile's mood and the section's energy, from a CC0/PD library; support user upload. | MUST |
| M10.2 | Structure the bed to the video: intro build under the hook, sustained mid-energy under body sections, swell on reveals, tail-out over the outro. Support multi-track stems where available. | SHOULD |
| M10.3 | **Auto-SFX placement** driven by the effect stack — every effect with a non-null `requiresSfx` contributes a cue. | MUST |
| M10.4 | Sidechain duck music by −8 to −12 dB under narration, with 120 ms attack and 400 ms release. | MUST |
| M10.5 | Ambience beds by scene type: room tone, city, forest, wind, crowd, ocean, machinery — cross-faded across scene changes. | SHOULD |
| M10.6 | Master the final mix: narration −16 LUFS, music −26 to −30 LUFS under speech, integrated programme loudness −14 LUFS, true peak ≤ −1.0 dBTP. | MUST |
| M10.7 | Per-cue and per-bus level controls in the UI, plus a global "sound design intensity" slider (0–100%). | MUST |
| M10.8 | Filter Freesound results to CC0 and CC-BY only; never ingest CC-BY-NC into commercial projects; record every SFX in the Licence Ledger. | MUST |
| M10.9 | Suppress SFX density: no more than 3 discrete cues per second, and no cue within 200 ms of another of the same category. | MUST |

**SFX cue mapping (excerpt)**

| Trigger | SFX category | Timing |
|---|---|---|
| Whip pan / zoom punch transition | Whoosh (short, pitched to direction) | Cue starts 4 frames before the cut |
| Flash frame | Impact / sub-drop | On the cut |
| Big-number counter | Tick series + resolve chime | Per digit tick, chime on settle |
| Pin drop (map) | Soft mechanical click + small sub | On the marker landing frame |
| Route draw | Rising airy sweep | Length-matched to the draw |
| Dossier / paper reveal | Paper slide, stamp thud | On the reveal keyframes |
| Freeze frame + punch | Camera shutter or reverse-riser | On the freeze frame |
| Glitch transition | Digital corruption burst | Overlapping the cut ±3 frames |
| Section break / chapter card | Riser into break, tail-out reverb | Riser ends on the card's first frame |
| Reveal beat | Low rumble crescendo | Starts 1.5 s before the reveal cut |

\newpage
# 12. Copyright, Licensing & Platform Safety

This section is a hard specification, not guidance. Every requirement here is a **MUST** unless marked otherwise, and the pipeline is designed so that a non-compliant asset cannot physically reach a render.

## 12.1 Design principle — clearance by construction

The product does not "check for copyright problems at the end". It is built so that unclear rights are *unrepresentable*:

1. An asset cannot enter the Asset Graph without a resolved `rightsTier` and a complete provenance record (§12.2).
2. The Asset Resolver can only select assets whose `rightsTier` is permitted by the project's clearance policy.
3. The QC Gate blocks export if any single frame traces back to an asset with incomplete rights.
4. Watermark screening happens at **ingest**, before an asset is ever offered to the planner (§12.4).

The failure mode we are engineering against is not "we got sued" — it is the much more common and more damaging one: **a channel gets a copyright strike or loses monetisation after 40 videos are already published.** That is an unrecoverable outcome for a creator, so the controls have to be preventive and automatic.

## 12.2 The Rights Tier system

Every asset carries exactly one tier, assigned at ingest, never inferred later.

| Tier | Meaning | Attribution | Commercial use | Default policy |
|---|---|---|---|---|
| **A — Public domain** | US federal government works, expired copyright, CC0/PD dedication | Not legally required; we still credit | Yes | **Allowed** |
| **B — Permissive licence** | CC-BY, CC-BY-SA, Pexels licence, Pixabay Content Licence | Required (auto-generated) | Yes | **Allowed** |
| **C — Restricted** | CC-BY-NC, CC-BY-ND, editorial-only, "personal use", unclear or missing licence statement | n/a | No | **Blocked** |
| **D — User-supplied** | Uploaded by the user; rights asserted by the user | n/a | User's responsibility | Allowed with recorded attestation |

Rules:

- **R1** Default clearance policy for every project is `A + B + D`. Tier C is never selectable, and there is no UI to enable it.
- **R2** An asset with no machine-readable licence statement is Tier C. Absence of information is never treated as permission.
- **R3** Tier is derived from the provider's per-item licence field, not from the provider's general reputation. A CC-BY-NC file on Wikimedia Commons is Tier C even though Commons is mostly Tier A/B.
- **R4** CC-BY-SA carries a share-alike obligation that can propagate to the finished video. It is therefore **excluded by default** and enabled only if the user explicitly opts in per project, with an in-product explanation.
- **R5** Tier D uploads require an explicit checkbox attestation ("I have the rights to use this material"), timestamped and stored in the Licence Ledger.
- **R6** Tier is immutable once recorded. If a provider later changes an item's licence, we keep our recorded licence-at-time-of-download plus a snapshot of the licence page, and flag the asset for review.

## 12.3 Free Source Registry

All sources below are free of charge and, filtered as specified, yield Tier A or B material. This registry is the answer to *"where do we get military, war, and country-documentary footage without copyright risk?"* — the honest answer is that this is the one genre where the free supply is genuinely excellent, because most of it was made by governments.

### 12.3.1 Military, war and government archives (Tier A)

| Source | Content | Licence position | Access | Notes and cautions |
|---|---|---|---|---|
| **DVIDS** (Defense Visual Information Distribution Service) | Modern US military video, photos, combat and training footage, aircraft, naval, ground ops | "All media on the site is produced by U.S. DoD or Federal Agency and is in the public domain unless other copyright status is indicated" | Public API (`api.dvidshub.net`) | **Best single source for modern military footage.** Must not imply DoD endorsement; credit to the producing journalist is requested; must honour per-item "other copyright status" flags |
| **US National Archives (NARA)** | WWI, WWII, Korea, Vietnam film; newsreels; captured enemy footage; still photography | Overwhelmingly public domain; some items carry donor or third-party restrictions | Catalog API; API key required; 10,000 queries/month default, higher on documented request | Must not modify content and still represent it as NARA-sourced; must display "uses the National Archives Catalog API but is not endorsed or certified by the National Archives"; check per-item use restrictions field |
| **Library of Congress** | Historical photography, early film, maps, propaganda posters, wartime recordings | Large curated "free to use and reuse" sets; rights vary per item | `loc.gov` JSON API with published request limits | Rights statement is per item — parse it, never assume |
| **NASA image and video library** | Aerospace, satellite, earth observation, launch footage | NASA content "generally are not subject to copyright in the United States" | Public API | **Important caveat:** the NASA Insignia and logotype are *not* in the public domain and are protected by law; commercial use may require clearance where logos or NASA employees appear, and content must not imply NASA endorsement. NASA also states its Insignia must not appear alongside AI-generated imagery. A monetised channel is commercial use — so detect and avoid insignia-dominant frames (M17.17–M17.18) |
| **Internet Archive** | Prelinger Archives, government film collections, newsreels, historical audio | Varies per item | Public search/download endpoints | **Allowlisted collections only** (M14.6). Never treat "it's on Archive.org" as "it's public domain" |
| **Wikimedia Commons** | Historical portraits, flags, maps, weapon diagrams, battle maps, national symbols | Per file: PD / CC0 / CC-BY / CC-BY-SA | MediaWiki API; descriptive User-Agent required | Per-file licence parsing is mandatory; excellent for named historical figures where stock has nothing |
| **Europeana** | European cultural heritage: WWI/WWII material, archival photography, documents | Mixed; supports a rights/reusability filter | Search API with API key | Query with the open-reuse filter only |
| **Openverse** | Aggregated CC/PD images and audio | CC/PD per item | Public API | Good long-tail coverage; still verify per-item licence |
| **Other national archives** | UK, Australia, Canada, New Zealand, and many national defence and archive services publish open or PD collections | Varies by country and by item | Mostly HTML; some APIs | Phase 3 expansion; each requires its own legal review before being allowlisted |

### 12.3.2 General B-roll and stills (Tier B)

| Source | Content | Licence | Obligations |
|---|---|---|---|
| Pexels | Modern B-roll: landscapes, cities, people, technology, ocean, weather | Pexels licence — free for commercial use | Prominent link to Pexels; credit photographers; do not replicate Pexels' core functionality |
| Pixabay | Photos, video, illustrations, music, SFX | Pixabay Content Licence | Cache responses 24 h; **no permanent hotlinking — download to our own storage**; no automated mass downloading |
| Wikimedia Commons / Openverse | Long tail, diagrams, historical | Per file | Per-file attribution |

### 12.3.3 Audio (Tier A/B)

| Source | Content | Licence filter we apply |
|---|---|---|
| Freesound | SFX, ambience, weapon and vehicle sounds, room tone | **CC0 and CC-BY only** — CC-BY-NC and CC-BY-ND excluded entirely |
| Pixabay Music / SFX | Music beds, stingers, risers | Pixabay Content Licence |
| Musopen | Public-domain classical *recordings* (not just scores) — highly suitable for historical documentary. Non-profit that specifically funds PD recordings; free tier plus an optional paid membership | PD / CC0 recordings only |
| Free Music Archive | Independent music across moods | CC0 and CC-BY only; NC and ND excluded |
| Internet Archive audio | Period music, speeches, radio broadcasts | Allowlisted PD collections only |

## 12.4 Watermark and overlay rejection (M16.1–M16.8)

The user's requirement is absolute: **no watermarked asset ever reaches the video.** A watermark is also a reliable proxy for "this file was taken from somewhere it shouldn't have been", so this check does double duty as a copyright control.

| ID | Requirement |
|---|---|
| M16.1 | Every ingested asset passes a watermark classifier before entering the Asset Graph. Images: full-frame inference. Video: sample at 1 fps plus first/last 10 frames, and evaluate the temporal *median* frame (a static overlay survives median-stacking while moving content does not — this is the highest-signal test for a persistent watermark). |
| M16.2 | Rejection threshold: classifier confidence ≥ 0.30 on any sampled frame, or ≥ 0.15 on the median frame. Deliberately conservative — a false rejection costs one asset; a false acceptance costs a strike. |
| M16.3 | Run OCR over edge and corner regions (outer 12% band) and the frame centre. Reject on hits against a maintained deny-list of stock-agency and platform marks, URLs (`.com`, `.net`, `www.`), "©", "Getty", "Shutterstock", "Alamy", "preview", "sample", "demo", and social-platform handles. |
| M16.4 | Detect logo-shaped persistent regions structurally: per-pixel temporal variance across the clip; a low-variance region with high edge density that persists ≥ 80% of the duration is treated as an overlay and rejected. This catches watermarks the classifier has never seen. |
| M16.5 | Detect burned-in subtitles, timecode, station bugs, "TikTok"/"Shorts"-style captions, and news-channel lower-thirds as overlays. Reject — they are both visual noise and evidence of third-party origin. |
| M16.6 | **Never crop a watermark out.** Cropping does not remove the underlying rights problem and defeats the purpose of the check. Removing or obscuring a watermark is explicitly out of scope for this product and must not be implemented. |
| M16.7 | Log every rejection with the reason, thumbnail and score to a review queue. Sample-audit 200 rejections weekly to tune thresholds; track false-rejection rate as an operational metric. |
| M16.8 | Re-screen the *final rendered output* at 1 fps as part of the QC Gate — a defence-in-depth check that catches watermarks introduced by generated overlays, user uploads, or a pipeline regression. |

## 12.5 The embedded-rights problem (the failure mode nobody plans for)

This is the most important paragraph in the section, because it is where "we only used public domain sources" still produces a copyright claim.

**A public-domain container can hold copyrighted contents.** Concretely:

- **Archival film with licensed music.** A 1950s US government documentary is public domain as a government work, but the orchestral score on its soundtrack may be a separately-owned recording. Using the clip with its original audio can trigger a Content ID match even though the picture is unambiguously PD.
- **Public-domain composition ≠ public-domain recording.** Beethoven's score is free. A 1998 orchestral performance of it is a copyrighted sound recording with its own owner. This trips up an enormous number of documentary channels. Musopen exists specifically because PD *recordings* are scarce.
- **Newsreels containing third-party footage.** Government and archive compilations frequently include licensed agency material, credited only in an on-screen card we may have cut away from.
- **Captured and contributed material.** NARA and other archives hold donated collections where the donor retained rights; the catalogue records this in a use-restrictions field that must be parsed, not skipped.
- **Content ID false positives on PD material.** Even correctly-cleared public-domain audio and video routinely receive automated claims because a third party uploaded the same material and asserted ownership. This is a *disputable* claim, not an infringement, but it still demonetises a video until resolved.

**Requirements**

| ID | Requirement | Priority |
|---|---|---|
| M16.9 | **Strip source audio from all archival video by default.** Archival clips are used mute; narration, our own music bed and our own SFX carry the sound. This single rule eliminates the largest category of claim risk on archival footage. | MUST |
| M16.10 | Original audio from an archival clip may be enabled only per-shot, only by explicit user action, and only after an in-product warning explaining the embedded-recording risk. | MUST |
| M16.11 | Parse and store the per-item use-restriction / rights fields from every archive API (NARA restriction codes, LoC rights statements, Commons licence templates, Europeana rights URIs). Any value not on the allowlist of recognised open statements downgrades the asset to Tier C. | MUST |
| M16.12 | Music is sourced only from PD/CC0 *recordings*, never from "public domain composition" claims. The Ledger records the recording's rights, not the composition's. | MUST |
| M16.13 | Detect on-screen credit or copyright cards inside archival clips via OCR; if a clip contains a third-party rights notice, flag the asset for manual review rather than auto-using it. | SHOULD |
| M16.14 | Pre-publish audio fingerprint check of the final mix against known claim databases, surfacing likely Content ID matches *before* the user uploads. | MAY (Phase 3) |
| M16.15 | Maintain a per-project **Dispute Pack**: for every asset, the source URL, licence snapshot, download timestamp and archive record ID, exported as a single PDF the creator can attach to a Content ID dispute. | SHOULD |

M16.15 deserves emphasis: on a documentary channel using archival material, claims are not an anomaly, they are routine. A creator who can win a dispute in five minutes with a pre-built evidence pack has a fundamentally better experience than one who has to reconstruct provenance from memory. This is a differentiating feature, not a compliance chore.

## 12.6 Jurisdiction note

US federal government works are in the public domain in the United States under US law. Their status in other countries is generally treated as free but is not automatically guaranteed by statute everywhere, and copyright terms for historical material differ by country (life + 70 years in much of the EU, life + 60 in some jurisdictions, different rules for anonymous and corporate works). Requirements:

- **M16.16** Store the asset's country of origin and publication year where available, and expose a project-level "primary audience jurisdiction" setting that tightens the PD-expiry calculation. (SHOULD)
- **M16.17** Product copy must never state "100% copyright free". Approved phrasing is "sourced from public domain and permissively licensed material, with full provenance recorded". Overclaiming legal safety is itself a liability. (MUST)

## 12.7 YouTube platform-safety gate (M17)

Copyright is only one of three ways a video gets taken down or demonetised. For a war and military documentary channel, the other two matter just as much.

### 12.7.1 Monetisation readiness — the inauthentic and reused content policies

YouTube renamed its "repetitious content" policy to **"inauthentic content"** effective 15 July 2025. Monetisation requires that content not be "mass-produced, generic, repetitive, or manipulative", and that reused third-party or stock material be transformed with "significant original commentary, substantive modifications, or educational or entertainment value" — including "audio and visual effects on top of the video's reused content that demonstrates substantive editing", such that "viewers can tell that there's a meaningful difference between the original video and your video".

**This is simultaneously the biggest risk to this product's users and its strongest structural advantage.** A tool that stitches stock clips together with a generic voice is precisely what the policy targets. A tool that applies an original script, original narration, a bespoke shot rhythm, graded and effected footage, animated maps and custom sound design is producing exactly the "substantive editing" the policy asks for. The product must make that difference measurable.

| ID | Requirement | Priority |
|---|---|---|
| M17.1 | Compute a **Transformation Score** per project from measurable signals: original narration coverage (% of runtime with our narration), shot count and median shot length, effect density, share of runtime carrying original graphics (text, maps, charts), share of runtime where source audio is muted, and asset-source diversity. | MUST |
| M17.2 | Warn before export when the Transformation Score falls below threshold, naming the specific weak signal ("62% of runtime is unmodified source footage — add narration or increase effect coverage"). | MUST |
| M17.3 | **Cross-project similarity check.** Compare the project's script embedding, asset set and template against the account's previous 50 projects. Block or warn on near-duplicate output — the exact pattern the inauthentic content policy penalises. This deliberately limits the "mass production" use case, and that is intentional. | MUST |
| M17.4 | Per-channel style and asset novelty memory so an operator running multiple channels does not produce visually interchangeable videos. | SHOULD |
| M17.5 | Auto-populate the altered-or-synthetic-content disclosure state when generative assets or synthetic voice are used, and surface the disclosure text the creator needs at upload. | MUST |
| M17.6 | Never offer a "reupload / compile someone else's video" workflow. There is no product surface for ingesting third-party finished videos as content (reference *analysis* under M3 extracts style statistics only and deletes the media within 24 h). | MUST |

### 12.7.2 Graphic and violent content — the EDSA rule

YouTube's violent or graphic content policy prohibits real-world violence footage and casualty imagery presented "with the intent to shock or disgust viewers", but may permit graphic material documenting warzones, civil unrest and humanitarian crises when it is in the public interest. The decisive mechanism is the EDSA (Educational, Documentary, Scientific, Artistic) exception — and its critical requirement is that **the context must appear in the images or audio of the video itself; putting it in the title or description is insufficient.**

That requirement is directly actionable in software.

| ID | Requirement | Priority |
|---|---|---|
| M17.7 | Run a graphic-content classifier over every candidate asset at ingest, scoring: corpses and severe injury, blood, visible killing, executions, extremist insignia and propaganda markers, distressed identifiable civilians, and child subjects in conflict. | MUST |
| M17.8 | **Hard-reject** assets above the severe threshold — corpses with massive injuries, visible executions, and gore. These have no EDSA path worth taking and are excluded from the Asset Graph entirely. | MUST |
| M17.9 | Assets in the medium band (combat, weapons fire, destruction, distress without gore) are usable **only** in projects flagged `documentaryContext: true`, and only when the beat's narration provides factual framing. | MUST |
| M17.10 | For every medium-band shot, verify that in-video context exists — the narration at that timestamp names the event, participants, time and place, or an on-screen context card supplies it. If not, insert a context card and warn the user. This implements the "context must be in the video or audio" rule mechanically. | MUST |
| M17.11 | Auto-generate a documentary framing package for war content: an opening context card (event, date, location, source archive), a source-attribution lower-third when archival footage appears, and an optional viewer advisory card. | SHOULD |
| M17.12 | Detect and block extremist-organisation propaganda material, insignia-led footage, and recruitment-style content regardless of documentary framing. Sourcing from government and national archives makes this largely moot, but the check is required because Archive.org and Commons contain captured propaganda material. | MUST |
| M17.13 | Flag content about **active or recent conflicts** for stricter handling: no unverified footage, no footage whose provenance is a social-media reupload, and a mandatory in-video sourcing card. Misattributed conflict footage is the top misinformation risk in this genre. | MUST |
| M17.14 | Predict an age-restriction likelihood and show it before export, so the creator can choose to soften the edit rather than discover the restriction after publishing. | SHOULD |
| M17.15 | Prohibited-use policy enforcement: no content glorifying violence, no state or partisan propaganda production, no deceptive attribution of footage to events it does not depict, no defamatory claims about identifiable people (extends M4.6). | MUST |

### 12.7.3 Also-required non-copyright checks

| ID | Requirement | Priority |
|---|---|---|
| M17.16 | **Identifiable persons.** Assets whose licence permits editorial use but not commercial exploitation of a person's likeness are Tier C. Never place a recognisable private individual under narration that implies wrongdoing (extends M4.6). | MUST |
| M17.17 | **Trademarks and insignia.** Detect prominent brand marks; avoid selecting assets where a logo dominates the frame, which creates both trademark and false-endorsement exposure. | SHOULD |
| M17.18 | **No-endorsement compliance.** Government-sourced assets must not be arranged to imply endorsement by DoD, NASA, NARA or any agency; block their use in sponsor segments and promotional inserts. Additionally, detect and down-rank frames where a government insignia or logotype dominates the frame — agency insignia are frequently protected separately from the imagery that contains them (NASA states its Insignia is not in the public domain), and a monetised channel is commercial use. | MUST |
| M17.19 | **Attribution rendering.** Generate the description credit block, the optional in-video credits card, and per-provider required links (e.g. the prominent Pexels link) automatically. | MUST |

## 12.8 What "zero copyright risk" honestly means

The user's goal — *"kheyal rakhba jeno copyright na ase"* — is achievable to a very high degree in this genre, and it is worth being precise about where the residual risk sits, because a product that promises absolute safety will eventually break a creator's trust.

**What this design does eliminate:**

- Using footage you have no licence to use. (Tier system, R2, M16.11)
- Watermarked and scraped media. (M16.1–M16.8)
- Third-party music claims from archival soundtracks — the single largest real-world claim source. (M16.9)
- Missing attribution where a licence requires it. (M14, M17.19)
- NC/ND-licensed material leaking into commercial videos. (R1, R3)
- Loss of provenance, which is what turns a disputable claim into an unwinnable one. (M14.1, M16.15)

**What remains, and is managed rather than eliminated:**

| Residual risk | Why it persists | How the product manages it |
|---|---|---|
| Content ID false claims on PD material | Third parties assert ownership of public-domain works; the system is automated and claim-first | Dispute Pack (M16.15); pre-publish fingerprint check (M16.14) |
| Provider metadata is wrong | An archive can mislabel an item's rights | Licence snapshot at download; immutable tier; review-and-flag on change (R6) |
| Jurisdictional term differences | PD status is territorial | Country/year recorded; audience-jurisdiction setting (M16.16) |
| Personality and publicity rights | Not a copyright question, and not covered by media licences | Tier C for editorial-only; M4.6 and M17.16 |
| Platform policy, not copyright | Demonetisation and age restriction are separate systems | M17 gate in full |

The honest summary to put in front of users: *this eliminates copyright problems you would cause, records evidence for the ones you didn't, and warns you about the platform rules that copyright compliance alone does not cover.*

## 12.9 Zero-Cost Mode

The user wants to run this without paying for anything. That is a real, supportable configuration, and specifying it explicitly prevents paid dependencies from quietly becoming load-bearing.

| Pipeline need | Paid default | Free replacement | Trade-off |
|---|---|---|---|
| Narration (TTS) | Commercial API (~$0.05–0.10 per 1k characters) | Self-hosted open TTS model (Piper / Kokoro-class) | Good quality, noticeably less expressive than premium commercial voices; needs a GPU or a patient CPU |
| Transcription + word alignment | Hosted ASR API | Local Whisper / WhisperX | Free; ~1–3 min of compute per 10 min of audio on a modest GPU |
| Script understanding | Frontier LLM API | Self-hosted open-weights model | Beat segmentation and query generation degrade somewhat; the deterministic Rhythm Engine is unaffected, which is exactly why AD-1 puts the rules in code |
| Visual and audio assets | Paid stock subscriptions | The entire Free Source Registry (§12.3) | For war, military and history content this is genuinely *better* than paid stock, not merely cheaper |
| Music | Licensed library subscription | Musopen PD recordings, Pixabay, CC0 tracks on FMA | Smaller catalogue; PD classical suits historical documentary very well |
| SFX | Paid SFX library | Freesound CC0/CC-BY | Excellent coverage; requires OAuth2 for original-quality downloads |
| Render engine | Remotion company licence | **Remotion is free for individuals and teams of up to 3 people** | No cost at personal scale; a company licence becomes required at 4+ people |
| Rendering compute | Serverless render farm | Local machine, FFmpeg + Remotion CLI | Free but serial: a 10-minute video with heavy effects can take 30–90 min on one consumer machine instead of ~10 min distributed |
| Maps | Commercial tile API | MapLibre GL JS + self-hosted OpenMapTiles | Free and unmetered; requires a one-off tile-server setup and disk space |
| Storage and hosting | Cloud object storage + CDN | Local disk; a free-tier Postgres for metadata | Fine for one operator; the Asset Graph will consume real disk (budget 1–2 TB) |
| Watermark and safety classifiers | Commercial moderation API | Open models (SigLIP/CLIP-based watermark classifiers, open NSFW/gore classifiers) | Adequate with conservative thresholds; needs its own eval set |

**Requirement M18.1 (MUST):** every pipeline stage must be implemented against an interface with at least one free/self-hostable adapter, and a `ZERO_COST=true` configuration must run the entire pipeline end-to-end with no paid API key present. This is enforced by an integration test in CI, not by documentation.

**Requirement M18.2 (MUST):** the two free-tier constraints that most often surprise people are stated in-product: Remotion's free licence covers teams of up to three people, and local rendering is single-machine and therefore much slower than the distributed path.

The realistic personal-use picture: **one operator, one decent GPU machine, zero recurring software cost**, producing publish-ready 10-minute documentaries whose only real input cost is electricity and the operator's own time. The paid tiers exist for speed and scale, not for capability.

<div class="page-break"></div>
## 7.11 M11 — Storyboard & Timeline UI

### 7.11.1 Screen inventory

| Screen | Purpose | Key elements |
|---|---|---|
| S1 Dashboard | Project list and status | Cards with thumbnail, duration, render state, credits used |
| S2 New Project | The Brief | Script editor, audio upload/TTS picker, reference URL fields, style preset gallery, pacing slider, format selector, brand kit |
| S3 Planning | Live progress | Stage-by-stage progress (spine → understanding → assets → effects), partial storyboard streaming in as shots resolve, cancel button |
| S4 **Storyboard** | Primary editing surface | Grid or filmstrip of shot cards; each card shows thumbnail, duration bar with a 4 s reference line, asset source badge, licence badge, effect chips, and actions: **swap asset · alternates · regenerate look · adjust duration · lock · split · delete · add shot after** |
| S5 Timeline | Precision editing | Tracks: V1 base, V2 overlay, TXT, FX, MAP/DATA, MUS, SFX, VO. Waveform with word markers, snap to Cut Candidate Set, ripple/roll trim |
| S6 Asset Drawer | Find and pin media | Unified search across Asset Graph + providers + My Uploads; filters (type, orientation, licence, colour, duration); drag onto a shot |
| S7 Effect Inspector | Tune a shot | Effect stack list with reorder, per-effect parameter controls, live preview scrubber |
| S8 Audio Mixer | Sound control | Bus faders, SFX cue list with mute/level, ducking amount, intensity slider, loudness meter |
| S9 Render & Export | Ship it | Resolution/fps/format, burn-in caption toggle, credits-card toggle, aspect variants, cost estimate, queue position |
| S10 Licence Ledger | Compliance | Table of every asset with licence, author, source link; export as CSV, and a ready-to-paste YouTube description credits block |
| S11 Channel Profiles | Reuse | Saved style/voice/brand/pacing bundles with per-channel asset-novelty memory |
| S12 Settings & Billing | Account | Plan, credits, usage history, API keys, team seats |
| S13 Rights & Safety | Clearance review | Rights-tier breakdown by runtime, watermark-rejection log, graphic-content flags with per-shot context status, Transformation Score with weak-signal callouts, one-click **Dispute Pack** export |

### 7.11.2 UI requirements

| ID | Requirement | Priority |
|---|---|---|
| M11.1 | The storyboard must stream in progressively — the first shots appear within 60 s of submission, not after the whole plan completes. Perceived speed is a retention feature. | MUST |
| M11.2 | Every shot card must display its duration relative to the 4 s cap as a visual bar, with anything over cap flagged red. | MUST |
| M11.3 | Swapping an asset must re-run only that shot's effect selection and proxy render (≤ 6 s round trip). | MUST |
| M11.4 | Live preview via an in-browser player against proxy media, scrub latency ≤ 400 ms. | MUST |
| M11.5 | Undo/redo across all edit operations, minimum 50 steps, persisted per project. | MUST |
| M11.6 | Keyboard shortcuts for the review loop: `J/K/L` transport, `S` swap, `R` regenerate look, `X` delete shot, `L` lock, `Space` play, `[`/`]` trim. | SHOULD |
| M11.7 | Bulk operations: select multiple shots → apply LUT, regenerate looks, set duration, change transition. | SHOULD |
| M11.8 | Non-destructive: all edits are stored as an operation log over the generated plan, so a re-plan can preserve user intent (locked shots and manual assets survive re-planning). | MUST |
| M11.9 | Aspect-ratio variant view: preview 9:16 and 1:1 reframes with auto subject-tracked crops before exporting variants. | SHOULD |
| M11.10 | Accessibility: full keyboard navigation, visible focus states, ARIA on all controls, contrast-checked UI, and a caption contrast checker for output. | MUST |

## 7.12 M12 — Render Farm

| ID | Requirement | Priority |
|---|---|---|
| M12.1 | Two render tiers: **proxy** (480p, draft quality, aggressive effect substitution, target 4× realtime) and **final** (up to 4K, full effects). | MUST |
| M12.2 | Distributed final rendering: split the composition into chunks rendered in parallel across serverless workers, then concatenate losslessly. | MUST |
| M12.3 | Durable, resumable pipeline orchestration — every stage is an idempotent, retryable step with checkpointing; a failure at minute 9 of 10 must not restart from zero. | MUST |
| M12.4 | Effect-pass cache keyed by `(assetHash, effectId, params, duration, resolution)`. | MUST |
| M12.5 | Per-project render cost estimate shown before submission, and actual cost recorded after. | MUST |
| M12.6 | Export formats: MP4 (H.264, H.265), WebM, ProRes 422 (Phase 2), plus sidecar SRT/VTT captions and an EDL/FCPXML for users who want to finish in a pro NLE. | MUST / SHOULD |
| M12.7 | Queue fairness: per-account concurrency caps, priority tiers by plan, transparent queue position. | MUST |
| M12.8 | Hard render timeout and budget ceiling per project; auto-abort with a clear cause and no charge on system-caused failure. | MUST |
| M12.9 | Deterministic seeds recorded per render so a render is exactly reproducible for support and debugging. | MUST |

## 7.13 M13 — QC Gate

Every final render passes automated checks before delivery. Failures either block (hard) or warn (soft).

| Check | Threshold | Severity |
|---|---|---|
| Shot duration cap | No shot > 4.00 s unless user-locked | **Hard** |
| Static-frame check (SR.12) | No shot > 2.5 s without qualifying internal motion | Soft |
| Black / blank frames | No unintended run ≥ 5 frames below 2% luma | **Hard** |
| Frozen output | No identical-frame run ≥ 12 frames outside intentional freezes | **Hard** |
| Audio present and continuous | No unintended silence > 1.5 s | **Hard** |
| Loudness | Integrated −14 ±1 LUFS, true peak ≤ −1.0 dBTP | **Hard** |
| Audio clipping | 0 samples at full scale | **Hard** |
| Caption safe area | Text within 90% title-safe box; no overlap with lower-thirds | Soft |
| Caption contrast | ≥ 4.5:1 against a sampled background | Soft |
| Asset resolution | No upscale factor > 1.6× from source | Soft |
| Duplicate assets | No pHash duplicate within 25 s | Soft |
| Licence completeness | Every asset has licence + author + source | **Hard** |
| Watermark detection | Classifier confidence < 0.3 on all frames sampled at 1 fps | **Hard** |
| Sync drift | Caption/word alignment drift ≤ 80 ms at end of video | **Hard** |
| Effect density | ≤ 3 SFX cues/second; ≤ 2 consecutive same-family effects | Soft |
| Watermark re-screen of final output (M16.8) | 0 detections at 1 fps sampling, incl. median-frame test | **Hard** |
| Rights tier | Every asset is Tier A, B or D; 0 Tier C assets present | **Hard** |
| Archival source audio | Source audio muted on all archival clips unless per-shot user override (M16.9) | **Hard** |
| Graphic content | 0 hard-rejected assets; every medium-band shot has in-video context (M17.10) | **Hard** |
| Transformation Score | Above monetisation-readiness threshold (M17.1) | Soft |
| Cross-project similarity | Not a near-duplicate of the account's last 50 projects (M17.3) | Soft |
| Dispute Pack | Generated and complete for the project | **Hard** |

Hard failures return the project to the storyboard with a precise, per-shot explanation. Soft failures deliver with a warnings panel.

## 7.14 M14 — Licence Ledger

| ID | Requirement | Priority |
|---|---|---|
| M14.1 | Record for every asset used: provider, provider asset ID, source URL, licence identifier, author name, author URL, download timestamp, and content hash. | MUST |
| M14.2 | Generate a ready-to-paste attribution block (plain text and Markdown) for video descriptions, honouring each provider's preferred credit format. | MUST |
| M14.3 | Optional in-video credits card appended to the render. | SHOULD |
| M14.4 | Export the ledger as CSV/JSON per project, retained for the account's lifetime + 7 years. | MUST |
| M14.5 | Block export if any asset lacks complete licence data. | MUST |
| M14.6 | Maintain an allowlist of Internet Archive collections verified as public domain; items outside the allowlist require explicit user confirmation of rights. | MUST |
| M14.7 | Exclude NC-licensed and unknown-licence media from all commercial projects by default. | MUST |
| M14.8 | Optional pre-publish audio fingerprint check against known claim databases for user-uploaded music. | MAY |

## 7.15 M15 — Accounts, Credits, Billing

| ID | Requirement | Priority |
|---|---|---|
| M15.1 | Email + OAuth auth, org/team model with seats and roles (owner, editor, viewer). | MUST |
| M15.2 | Credit metering: 1 credit = 1 minute of final rendered output. Proxy renders and re-planning are free; final re-renders cost 25% of the original. | MUST |
| M15.3 | Show remaining credits and an estimated cost before every final render. | MUST |
| M15.4 | Plans: Free (3 min/month, 720p, watermark), Creator ($29 / 60 min), Pro ($79 / 200 min + 4K + API), Studio ($199 / 600 min + seats + priority queue). | MUST |
| M15.5 | Hard spend cap per account per day to prevent runaway automation cost. | MUST |
| M15.6 | Public REST API with per-key rate limits and webhooks for `plan.ready`, `render.completed`, `render.failed`. | SHOULD |

*Pricing figures above are a starting hypothesis to be validated against the COGS model in §13, not a committed price list.*

\newpage

# 8. Architecture

## 8.1 System diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│  CLIENT · Next.js + React + TypeScript                               │
│  Storyboard · Timeline · Inspector · Mixer · Player (proxy media)     │
└───────────────┬──────────────────────────────────────────────────────┘
                │ tRPC / REST + WebSocket (progress streaming)
┌───────────────▼──────────────────────────────────────────────────────┐
│  API LAYER · Node/TypeScript (Fastify)                               │
│  auth · projects · shots · assets · renders · billing · webhooks      │
└───────────────┬──────────────────────────────────────────────────────┘
                │
┌───────────────▼──────────────────────────────────────────────────────┐
│  ORCHESTRATOR · durable workflow engine (Temporal / Inngest)          │
│  one workflow per project; every stage idempotent + checkpointed      │
└──┬────────┬────────┬─────────┬─────────┬─────────┬─────────┬─────────┘
   │        │        │         │         │         │         │
   ▼        ▼        ▼         ▼         ▼         ▼         ▼
┌──────┐ ┌──────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌──────┐ ┌─────────┐
│Audio │ │Script│ │Ref.   │ │Rhythm │ │Asset  │ │Map / │ │ Render  │
│Spine │ │Under-│ │Analys.│ │Engine │ │Resolv.│ │Data  │ │ Farm    │
│(Py)  │ │stand │ │(Py)   │ │(TS)   │ │(TS+Py)│ │(Node)│ │(Lambda) │
│WhspX │ │(LLM) │ │Scene  │ │determ-│ │CLIP + │ │pre-  │ │Remotion │
│+ TTS │ │      │ │detect │ │inistic│ │pgvector│ │bake  │ │chunked  │
└──────┘ └──────┘ └───────┘ └───────┘ └───────┘ └──────┘ └─────────┘
   │                                      │                    │
   ▼                                      ▼                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│  DATA · Postgres (+pgvector) · Redis (queue, rate-limit buckets)      │
│         S3-compatible object storage · CDN                            │
│         Asset Graph · Effect-pass cache · Licence Ledger              │
└──────────────────────────────────────────────────────────────────────┘
```

## 8.2 Technology choices and rationale

| Layer | Choice | Rationale | Alternatives considered |
|---|---|---|---|
| Render engine | **Remotion** (React → video) | Effects are React components: composable, testable, versionable, deterministic. Ships a distributed Lambda renderer. The single biggest accelerator available for this product. | Motion Canvas / Revideo (elegant but smaller ecosystem); raw FFmpeg filtergraphs (fast, but complex effects become unmaintainable); headless AE via ExtendScript (highest ceiling, operationally fragile, licence-bound, cannot scale serverlessly) |
| Media processing | FFmpeg | Transcode, proxy generation, concat, audio mastering, loudnorm | GStreamer |
| Speech alignment | WhisperX-class forced alignment | Word-level timestamps are a hard requirement for kinetic captions and cut snapping | Vanilla Whisper (segment-level only — insufficient); Montreal Forced Aligner (more accurate, heavier ops) |
| Semantic asset search | CLIP-class embeddings + pgvector | Enables the Asset Graph cache-first strategy | Dedicated vector DB (Qdrant/Pinecone) if scale demands |
| Scene detection | PySceneDetect | Mature, content-aware + adaptive detectors for reference analysis | Custom histogram diff |
| Maps | MapLibre GL JS + self-hosted vector tiles | Open licence, no per-request cost at scale, full camera control | Mapbox GL (better tiles, metered cost and licence constraints) |
| Depth (2.5D parallax) | Monocular depth estimation model (Depth-Anything class) | Turns stills into 3D camera moves — a signature "expensive" look | Manual masking (not automatable) |
| Orchestration | Temporal or Inngest | Long multi-stage jobs with retries and checkpoints; a 40-step pipeline on a bare queue becomes unmaintainable | BullMQ + custom state machine (cheaper, more code) |
| Frontend | Next.js, TypeScript, Zustand, Remotion Player | Shared component code between preview and final render — one source of truth for what an effect looks like | Separate WebGL preview engine (duplicated effect logic = drift) |
| DB | Postgres + pgvector | Relational plan data, JSONB for plans, vectors in the same store | — |
| LLM | Frontier model for M4 understanding; smaller model for query expansion | Understanding quality drives everything downstream; expansion is cheap and high-volume | — |
| TTS | Commercial API with per-character pricing, plus a self-hosted open model tier for cost control at volume | Voice quality is a primary output-quality factor | — |

## 8.3 Critical architectural decisions

**AD-1 — The LLM proposes, the rule engine decides.** LLMs handle understanding (§7.4) and query generation. All timing, duration, variety and effect-legality decisions are made by deterministic code. Reason: reproducibility, testability, and the ability to *guarantee* the 4 s rule. An LLM asked to "keep shots under 4 seconds" will violate it; a validator cannot.

**AD-2 — Preview and final render share one component tree.** Effects are authored once as Remotion components used by both the browser player and the render workers. Any architecture with two effect implementations will drift, and "the preview looked different" is a trust-destroying bug class.

**AD-3 — Everything expensive is content-addressed and cached.** Assets by content hash, effect passes by parameter hash, map clips by spec hash, TTS by text+voice hash, transcriptions by audio hash. Re-renders after small edits must cost near zero — this is both a margin and a UX decision.

**AD-4 — Non-deterministic sources are pre-baked.** Map tiles, particle seeds, generative assets and any network-dependent visual are resolved to concrete media *before* the render stage. Render workers touch only local, hashed inputs.

**AD-5 — The Asset Graph is the company's compounding asset.** It is designed as a shared, org-wide, permanently retained, semantically indexed library from day one — not a per-project temp folder. This is what makes provider rate limits survivable and what makes month-12 output better than month-1 output.

\newpage

# 9. Data Model

## 9.1 Core entities

```
Account ──< ChannelProfile ──< Project ──< Beat ──< Shot ──< EffectInstance
                                  │                  │
                                  │                  └──< AssetUsage >── Asset
                                  ├──< AudioSpine
                                  ├──< StyleProfile
                                  ├──< AudioCue (music | sfx | ambience)
                                  ├──< Render ──< RenderChunk
                                  └──< LicenceLedgerEntry
```

## 9.2 ShotPlan schema (the pipeline's central contract)

```jsonc
{
  "projectId": "prj_8Fk2",
  "seed": 918273,                       // deterministic RNG root
  "format": { "width": 1920, "height": 1080, "fps": 30, "aspect": "16:9" },
  "pacing": { "profile": "standard", "targetMin": 2.0, "targetMax": 3.2, "hardMax": 4.0 },
  "styleProfileId": "sty_docDark_v3",
  "audio": {
    "narrationAssetId": "ast_vo_11",
    "durationSec": 612.4,
    "musicBed": { "assetId": "ast_mus_04", "gainDb": -27, "duckDb": -10 }
  },
  "beats": [
    {
      "id": "beat_014",
      "text": "By the winter of 1943, the convoy route through the North Atlantic had become the most dangerous stretch of water on earth.",
      "startSec": 87.20, "endSec": 94.85,
      "entities": [
        { "type": "date",  "value": "winter 1943" },
        { "type": "place", "value": "North Atlantic", "lat": 50.0, "lon": -30.0, "confidence": 0.91 }
      ],
      "narrativeFunction": "setup",
      "emotion": { "valence": -0.6, "intensity": 0.7, "label": "ominous" },
      "visualIntent": "location-map",
      "secondaryIntent": "archival-footage",
      "searchQueries": [
        { "q": "north atlantic convoy 1943 archival", "type": "video", "provider_hint": "archive" },
        { "q": "stormy ocean waves dark aerial",       "type": "video", "provider_hint": "pexels" },
        { "q": "vintage ship deck black and white",    "type": "video", "provider_hint": "archive" }
      ],
      "needsMap": true,
      "needsData": false
    }
  ],
  "shots": [
    {
      "id": "shot_041",
      "beatId": "beat_014",
      "index": 41,
      "startSec": 87.20, "endSec": 90.05,     // 2.85 s  ✓ ≤ 4.00
      "cutInReason": "beat-pause",
      "cutOutReason": "word-boundary+downbeat",
      "locked": false,
      "asset": {
        "assetId": "ast_arc_7712",
        "sourceProvider": "archive.org",
        "licence": "public-domain",
        "inPointSec": 12.4,
        "cropRegion": { "x": 0.06, "y": 0.00, "w": 0.82, "h": 0.92 },
        "usageRank": 1
      },
      "alternates": ["ast_pex_44120", "ast_pix_9931"],
      "effects": [
        { "id": "camera.push_in",      "params": { "from": 1.00, "to": 1.11, "ease": "inOutCubic", "anchor": "subject" } },
        { "id": "color.lut",           "params": { "preset": "archive-sepia", "mix": 0.72 } },
        { "id": "texture.grain_16mm",  "params": { "intensity": 0.34, "seed": 918273041 } },
        { "id": "texture.dust",        "params": { "density": 0.22, "seed": 918273042 } }
      ],
      "transitionIn":  { "id": "transition.film_burn", "durationFrames": 11 },
      "transitionOut": { "id": "transition.hard_cut",  "durationFrames": 0 },
      "textLayers": [
        { "id": "text.typewriter", "content": "Winter 1943", "position": "lower-left",
          "startSec": 87.45, "endSec": 89.60, "style": "brand.caption" }
      ],
      "sfxCues": [
        { "category": "whoosh_low", "assetId": "ast_sfx_221", "atSec": 87.06, "gainDb": -14 },
        { "category": "ambience_ocean", "assetId": "ast_sfx_508", "atSec": 87.20,
          "durationSec": 2.85, "gainDb": -22, "loop": true }
      ],
      "renderCostUnits": 6,
      "validation": { "durationOk": true, "hasInternalMotion": true, "varietyOk": true }
    }
  ],
  "violations": [],
  "generatedAt": "2026-08-17T14:22:08Z",
  "plannerVersion": "rhythm-engine@1.4.2"
}
```

## 9.3 StyleProfile schema

```jsonc
{
  "id": "sty_docDark_v3",
  "derivedFrom": [
    { "kind": "preset", "value": "documentary-dark" },
    { "kind": "reference", "url": "https://…", "weight": 0.6, "analysedAt": "2026-08-17T13:10:00Z" }
  ],
  "pacing":   { "medianShotSec": 2.4, "p10": 1.2, "p90": 3.9, "cutsPerMinute": 24.6, "confidence": 0.86 },
  "transitions": { "hard_cut": 0.63, "dissolve": 0.11, "whip": 0.08,
                   "zoom_punch": 0.09, "film_burn": 0.06, "glitch": 0.03, "confidence": 0.74 },
  "grade":    { "lut": "archive-sepia", "saturation": 0.78, "contrast": 1.14,
                "blackLift": 0.04, "dominantHues": [28, 196], "confidence": 0.81 },
  "texture":  { "grain": 0.34, "vignette": 0.28, "halation": 0.18, "dustScratches": 0.22, "letterbox": "none" },
  "typography": { "titleFont": "brand.display", "captionFont": "brand.body",
                  "animationFamily": "mask-reveal", "position": "lower-third", "confidence": 0.55 },
  "audio":    { "sfxIntensity": 0.7, "musicEnergyCurve": "build-sustain-swell-tail", "duckDb": -10 },
  "structure":{ "coldOpenSec": 14, "chapterCards": true, "breathingGaps": 0.8 },
  "overrides": { "pacing.medianShotSec": 2.2 }     // user edits recorded separately
}
```

## 9.4 Key tables (abbreviated)

| Table | Notable columns |
|---|---|
| `assets` | `id, content_hash (unique), provider, provider_asset_id, media_type, width, height, duration_sec, fps, storage_key, proxy_key, phash, embedding vector(768), licence, author, author_url, source_url, tags[], quality_score, motion_score, usage_count, first_seen_at` |
| `asset_usages` | `id, project_id, shot_id, asset_id, in_point_sec, duration_sec, crop_region jsonb` |
| `projects` | `id, account_id, channel_profile_id, status, format jsonb, pacing jsonb, style_profile_id, script_hash, audio_asset_id, seed, plan jsonb, ops_log jsonb, created_at` |
| `shots` | `id, project_id, beat_id, index, start_sec, end_sec, asset_id, effects jsonb, transitions jsonb, locked, validation jsonb` |
| `effect_cache` | `cache_key (hash of asset+effect+params+duration+res), storage_key, bytes, created_at, last_hit_at, hit_count` |
| `renders` | `id, project_id, tier, resolution, status, seed, cost_usd, credits_charged, qc_report jsonb, output_key, started_at, finished_at` |
| `licence_ledger` | `id, project_id, asset_id, licence, author, source_url, attribution_text, recorded_at` |
| `provider_budgets` | `provider, window_start, requests_used, requests_limit` |

\newpage

# 10. API Design (external)

```
POST   /v1/projects                       create from a brief
       body: { script | scriptUrl, audioAssetId | tts:{voiceId,speed},
               referenceUrls[], stylePreset | styleProfileId,
               format:{aspect,resolution,fps}, pacing, brandKitId, channelProfileId }
       → 202 { projectId, workflowId }

GET    /v1/projects/:id                   status + summary
GET    /v1/projects/:id/plan              full ShotPlan
POST   /v1/projects/:id/plan/regenerate   re-plan, preserving locked shots
GET    /v1/projects/:id/shots             paginated shot list
PATCH  /v1/shots/:id                      { assetId?, startSec?, endSec?, effects?,
                                            transitionIn?, locked?, textLayers? }
POST   /v1/shots/:id/regenerate           { scope: "asset" | "look" | "both" }
POST   /v1/shots/:id/split                { atSec }
DELETE /v1/shots/:id

GET    /v1/assets/search                  ?q=&type=&orientation=&licence=&minWidth=
POST   /v1/assets/upload                  multipart → asset in the account's library

POST   /v1/projects/:id/renders           { tier:"proxy"|"final", resolution, fps,
                                            burnCaptions, aspectVariants[] }
       → 202 { renderId, estimatedCostUsd, estimatedCredits, queuePosition }
GET    /v1/renders/:id                    status, progress %, qcReport, downloadUrl
GET    /v1/projects/:id/licences          ledger (json | csv)
GET    /v1/projects/:id/captions          srt | vtt
GET    /v1/projects/:id/edl               fcpxml | edl

POST   /v1/webhooks                       subscribe to plan.ready, render.completed,
                                          render.failed, qc.warning
```

All write endpoints accept an `Idempotency-Key`. Errors follow RFC 7807 problem+json with machine-readable `code` values (`RATE_LIMITED_PROVIDER`, `SHOT_DURATION_VIOLATION`, `LICENCE_INCOMPLETE`, `BUDGET_EXCEEDED`, …).

\newpage

# 11. Non-Functional Requirements

## 11.1 Performance

| Operation | p50 | p95 |
|---|---|---|
| Audio spine (10-min narration) | 45 s | 90 s |
| Script understanding (2,000 words) | 40 s | 80 s |
| Reference analysis (per 10-min reference) | 90 s | 180 s |
| Asset resolution (200 shots, warm cache) | 3 min | 7 min |
| Asset resolution (cold cache) | 8 min | 18 min |
| First shots visible in storyboard | 45 s | 75 s |
| Full proxy preview (10-min video) | 4 min | 8 min |
| Final 1080p render (10-min video) | 9 min | 16 min |
| Final 4K render (10-min video) | 22 min | 40 min |
| Single-shot swap round trip | 4 s | 8 s |
| Storyboard scrub latency | 200 ms | 400 ms |

## 11.2 Scale targets (12 months)

10,000 monthly active projects · 60,000 rendered minutes/month · 40 concurrent final renders at peak · Asset Graph of 3–5 M assets / 120–200 TB object storage · 99.5% API availability · 99.0% render success rate excluding user-caused failures.

## 11.3 Security, privacy, compliance

- Encryption in transit (TLS 1.3) and at rest (SSE-KMS). Per-account storage prefix isolation with signed, short-lived URLs.
- Scripts are user IP: never used for model training without explicit opt-in; deleted within 30 days of project deletion.
- Reference media hard-deleted within 24 h of analysis; only derived metrics retained.
- GDPR: export and deletion endpoints; DPA available; documented sub-processor list (LLM, TTS, cloud, stock providers).
- Provider ToS compliance register with a named owner, reviewed quarterly.
- Abuse controls: prohibited-use policy covering deceptive deepfake-adjacent content, defamation, and content sexualising minors; classifier screening on scripts and delivered frames; account-level enforcement.
- Full audit log of plan generation and edits per project, retained 13 months.

## 11.4 Observability

Per-stage duration and cost metrics on every project; provider quota dashboards with alerting at 70%/90% consumption; cache hit-rate dashboards (asset, effect, TTS, map); Shot Acceptance Rate tracked as a first-class product metric per style preset and per effect; render failure taxonomy; cost-per-rendered-minute trend as a standing exec metric.

\newpage

# 13. Cost Model and Unit Economics

## 13.1 Marginal cost of one 10-minute 1080p video

Assumptions: ~1,450 spoken words ≈ 8,500 characters of narration; ~200 shots; warm asset cache at 65%.

| Cost line | Basis | Cold cache | Warm cache |
|---|---|---|---|
| TTS narration | ~8.5k chars; premium tier ≈ $0.10/1k chars, fast tier ≈ $0.05/1k | $0.85 | $0.43 (fast tier / cached voice lines) |
| Transcription + forced alignment | 10 min audio, GPU worker | $0.03 | $0.03 |
| LLM script understanding + query expansion | ~50k in / 25k out tokens | $0.35 | $0.35 |
| Reference analysis | amortised, one-off per channel | $0.10 | $0.01 |
| Asset download + transcode + embed | 200 assets, ~4 GB ingress, CPU transcode | $0.28 | $0.10 |
| Map / data pre-bakes | ~8 clips | $0.06 | $0.02 |
| Proxy render | 480p, cheap | $0.03 | $0.03 |
| Final render, distributed | ~$0.10 baseline for a 10-min HD composition; heavy effect stacks and nested video push this 3–5× | $0.45 | $0.30 (effect cache) |
| Egress + storage | Delivery + 30-day retention | $0.12 | $0.12 |
| Render-framework licence | Automation tier ≈ $0.01/render + $100/month minimum | $0.01 | $0.01 |
| **Total marginal cost** | | **≈ $2.28** | **≈ $1.40** |
| **Cost per rendered minute** | | **$0.23** | **$0.14** |

The §5.3 target of ≤ $0.25 per rendered minute is achievable at launch and improves materially as the Asset Graph and effect cache warm up. Note the fixed $100/month render-licence floor: below ~50 videos/month it dominates unit cost, which argues for launching with a waitlist-driven cohort rather than a trickle of free users.

## 13.2 Sensitivity — what can break the model

| Driver | Risk | Control |
|---|---|---|
| Effect stack depth | 4K + optical-flow slow motion + nested compositions can raise render cost 10× | Per-shot cost budget (M7.4); optical flow gated to Pro plans; 4K priced separately |
| Cache miss rate | Cold cache nearly doubles asset cost and triples resolution latency | Pre-warmed thematic corpora; over-fetching; global scheduler |
| Free-tier abuse | Automation users draining renders | 720p + watermark + 3 min/month; daily spend caps; card required for final renders above 5 min |
| TTS tier choice | Premium voices are 2× fast-tier cost | Default fast tier; premium as a paid upgrade toggle |
| Provider quota exhaustion | Stalled projects, poor experience | Multi-provider fan-out; negotiated limits; queue with honest ETA |

## 13.3 Illustrative margin

At $29/month for 60 rendered minutes and a warm-cache cost of $0.14/minute, fully-used COGS is ~$8.40 → **~71% gross margin**; typical utilisation (~55%) yields **~84%**. The Pro tier at $79/200 minutes is margin-safe only with effect-cost budgets enforced — which is why M7.4 is a MUST, not a nice-to-have.

\newpage

# 14. Roadmap

## Phase 0 — Vertical slice (weeks 1–4)

Prove the thesis end-to-end on a narrow path. **Deliverable:** a 60-second video from a pasted script and an uploaded MP3, with 15–20 shots, all ≤ 4 s, Pexels-only assets, 8 effects, 3 transitions, word-synced captions, one music bed, local render.

Exit criteria: the Rhythm Engine produces zero SR.1 violations across 20 test scripts; the watermark screener rejects 100% of a 200-asset adversarial test set, and 3 of 5 external reviewers rate the output "would publish with minor edits".

## Phase 1 — MVP (weeks 5–14)

Full plan pipeline (M1, M2, M4, M5, M6, M7 at 40 effects, M10 core, M11 storyboard, M12 proxy + Lambda final, M13, M14, M15), plus the full rights and safety stack (M16 watermark and rights tiering, M17 platform-safety gate) — these are Phase-1 blocking, not deferrable, because a single strike on an early user is unrecoverable. Two style presets: `documentary-dark`, `news-explainer`. Asset Graph with CLIP search. Credits billing. Web app, invite-only.

Exit criteria: Shot Acceptance Rate ≥ 70%; 10-min video from submit to final render in ≤ 25 min p50; 50 invited creators, ≥ 20 publishing weekly; **0 watermarked assets and 0 copyright strikes across all published output**; `ZERO_COST=true` pipeline passing in CI.

## Phase 2 — V1 public launch (weeks 15–26)

Reference Analyser (M3), Map Engine (M8), Data Engine (M9), timeline editor (S5), effect library to 90, full sound design with ambience and stems, brand kits, channel profiles, aspect variants, EDL export, public pricing, teams.

Exit criteria: Shot Acceptance Rate ≥ 80%; blind A/B vs freelance edit ≥ 50% preference; COGS ≤ $0.25/min; cache hit rate ≥ 50%.

## Phase 3 — Scale and differentiation (weeks 27–40)

Generative asset gap-fill; 2.5D depth parallax at scale; voice cloning; multi-language dubbing with re-timed captions; public API and batch mode; paid stock provider integrations; ProRes and broadcast delivery; effect marketplace for community-authored Remotion effects; per-channel style memory that learns from each channel's accepted/rejected shots.

## Sequencing rationale

The Rhythm Engine and Asset Graph come first because everything else is decoration on top of them, and because they are the two components that cannot be bought or bolted on later. Maps and data visualisation are deliberately Phase 2 despite being flashy — they affect perhaps 8% of shots, while shot rhythm affects 100%.

\newpage

# 15. Risks and Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | **Stock provider rate limits / ToS friction** make automated sourcing unviable at scale | High | Critical | Asset Graph cache-first (§7.5.2); multi-provider fan-out; pre-warmed corpora; formally negotiate elevated limits pre-launch; strict attribution compliance so we are a provider's model integration, not an abuser |
| R2 | Render cost per video exceeds price at scale | Medium | High | Per-shot cost budgets; effect-pass caching; proxy-first workflow; resolution tiering; monitor cost/minute as a standing metric |
| R3 | Output is technically correct but "feels AI" | Medium | Critical | Rhythm jitter, variety constraints, motion-earns-length rule, style profiles, per-channel novelty memory; Shot Acceptance Rate as the primary quality gate; human review panel every sprint |
| R4 | Copyright claim or takedown on a delivered video | Medium | High | PD/CC0 allowlists; ledger completeness as a hard export gate; NC-licence exclusion; Archive.org collection allowlist; music from CC0 libraries only; optional fingerprint pre-check |
| R5 | Defamation / misidentification (wrong face under a real name) | Medium | Critical | M4.6 structural block; verified-identity assets only for named individuals; abuse policy; human-review flag on all `portrait` shots tied to named living people |
| R6 | Non-deterministic renders (missing map tiles, particle drift) | High initially | Medium | AD-4 pre-baking; seeded RNG everywhere; determinism test suite that renders reference compositions and diffs frames byte-wise in CI |
| R7 | Render-framework licence economics change | Low | Medium | Effects authored against a thin internal abstraction layer so the renderer is replaceable; monitor open alternatives; keep an FFmpeg fallback path for the 20 simplest effects |
| R8 | Long pipeline = poor perceived reliability; one flaky stage ruins the run | High | High | Durable orchestration with checkpointing; per-stage retries; progressive streaming of results; never charge for system-caused failures |
| R9 | LLM cost/latency creep as scripts get longer | Medium | Medium | Beat-level caching by script hash; small model for query expansion; batch beats per request; strict token budgets |
| R10 | Users demand full timeline control, we become a worse Premiere | Medium | Medium | Hold the line on shot-level editing as the primary surface; serve power users via EDL/FCPXML export instead of feature-matching |
| R11 | A single incumbent ships the ≤4 s rhythm engine first | Medium | High | Speed on Phase 0/1; the Asset Graph and effect library are the harder-to-copy compounding assets — invest there, not in UI polish |
| R12 | Provider shuts down or changes licence terms | Low | High | Never single-source; retain downloaded assets with recorded licence-at-time-of-download; six-provider baseline |
| R13 | **Content ID claim on correctly-cleared public-domain material** | High (routine in this genre) | Medium | Archival source audio muted by default (M16.9); PD *recordings* only (M16.12); Dispute Pack for fast resolution (M16.15); pre-publish fingerprint check (M16.14) |
| R14 | **Channel demonetised under the inauthentic-content policy** | Medium | Critical | Transformation Score gate (M17.1–M17.2); cross-project similarity block (M17.3); per-channel novelty memory (M17.4); no reupload/compilation workflow exists (M17.6) |
| R15 | **War footage age-restricted or removed under the graphic-content policy** | Medium-High | High | Gore hard-rejected (M17.8); medium-band assets require in-video EDSA context (M17.10); auto documentary framing package (M17.11); age-restriction prediction before export (M17.14) |
| R16 | Archive metadata mislabels an item's rights | Medium | High | Per-item rights-field parsing with allowlisted statements only (M16.11); licence snapshot at download; immutable tier with review-on-change (R6) |
| R17 | Watermark classifier misses a novel watermark style | Medium | High | Three independent detectors — classifier, corner OCR deny-list, temporal-variance overlay detection (M16.4); final-output re-screen (M16.8); weekly threshold audit (M16.7) |
| R18 | Misattributed footage from an active conflict creates a misinformation incident | Medium | Critical | Provenance restricted to government/archive sources; no social-media-sourced footage; mandatory in-video sourcing card for recent conflicts (M17.13) |
| R19 | Zero-Cost Mode quietly rots as paid adapters become load-bearing | High | Medium | `ZERO_COST=true` end-to-end integration test in CI with no paid keys present (M18.1) |

\newpage

# 16. Open Questions

| # | Question | Owner | Needed by |
|---|---|---|---|
| Q1 | Do we pursue formally elevated Pexels/Pixabay API quotas, or design for a fully self-hosted pre-ingested corpus from day one? This changes Phase-1 scope materially. | Founder | Week 2 |
| Q2 | Is TTS in-scope for MVP or do we require user-supplied narration? In-scope adds voice-selection UX and cost; out-of-scope narrows the funnel. | Product | Week 3 |
| Q3 | Reference-video ingestion: do we accept URLs (terms-of-service exposure on downloading from video platforms) or require uploads only? Legal input required. | Legal | Week 6 |
| Q4 | Credit unit: rendered minute vs. shot count vs. compute-second. Minutes are legible to users; compute-seconds match cost. | Product | Week 8 |
| Q5 | Do we ship 9:16 vertical reframing at MVP? It doubles the review surface but is the largest adjacent market. | Product | Week 9 |
| Q6 | Self-host TTS (open model) at what volume threshold? | Eng | Week 12 |
| Q7 | Does the effect marketplace (Phase 3) create a support burden that outweighs the content velocity it buys? | Product | Week 30 |
| Q8 | Which vertical do we launch publicly first — documentary or news-explainer? Documentary has higher willingness to pay; news has higher frequency. | Founder | Week 14 |
| Q9 | Do we ship the graphic-content classifier and EDSA context gate in Phase 1, or restrict Phase 1 to non-graphic history content? Shipping war footage without M17.7–M17.11 is not acceptable, so this decides Phase-1 scope. | Product | Week 4 |
| Q10 | Which national archives beyond the US do we allowlist first, and who performs the per-archive legal review? | Legal | Week 10 |
| Q11 | Do we offer Zero-Cost Mode as a published, supported self-host distribution, or keep it an internal architectural constraint only? | Founder | Week 12 |
| Q12 | Where is the Transformation Score threshold set? Too low and we ship demonetisable videos; too high and we block legitimate archive-heavy edits. Needs calibration against real monetisation outcomes. | Product | Week 16 |

\newpage

# 17. Appendix

## 17.1 Provider reference (as documented, August 2026)

| Provider | Documented limits | Key obligations |
|---|---|---|
| Pexels API | 200 requests/hour; 20,000 requests/month by default; higher limits on request | Prominent link to Pexels; credit photographers; must not replicate Pexels' core functionality |
| Pixabay API | 100 requests per 60 seconds; `X-RateLimit-*` headers exposed | Responses must be cached 24 h; permanent hotlinking prohibited — download to own server; automated mass downloading prohibited |
| Freesound APIv2 | 60 requests/min, 2,000/day (read); 30/min, 500/day (write) | Token auth for search; **OAuth2 required to download original files**; per-sound licences vary (CC0 / CC-BY / CC-BY-NC) |
| Internet Archive | No published hard quota; polite throttling expected | Rights vary per item; use verified public-domain collections only |
| Wikimedia Commons | Courtesy limits; descriptive User-Agent required | Per-file licence and attribution must be respected |
| Remotion | Company licence required at 4+ people; automation tier ≈ $0.01/render with a $100/month minimum; creator seats ≈ $25/month; enterprise from ≈ $500/month | Licence compliance check in CI |
| Remotion Lambda (published examples) | ~$0.017 for a 1-minute render; ~$0.10 for a 10-minute HD render; ~$0.013 for 10 s of 4K, at 2048 MB in us-east-1 | Nested video and 4K raise cost significantly |
| DVIDS | Public API; polite throttling | Public domain unless otherwise indicated; no implied DoD endorsement; credit producing journalist |
| National Archives (NARA) Catalog API | API key required; 10,000 queries/month default, higher on documented request | Must not modify and still claim NARA as source; must display the "not endorsed or certified by the National Archives" notice; parse per-item use restrictions |
| Library of Congress | Published request limits on the loc.gov JSON API | Rights vary per item; large curated "free to use and reuse" sets |
| Europeana Search API | API key required | Query with the open-reuse rights filter only |
| Commercial TTS (reference tier) | ~$0.05/1k characters (fast models), ~$0.10/1k characters (high-quality multilingual) | Voice-licensing terms for commercial publication |

*Provider limits and prices change. Treat this table as a snapshot to re-verify at implementation time; the architecture assumes limits are tight regardless of the specific numbers.*

## 17.2 Glossary

**Asset Graph** — the global, content-addressed, semantically indexed library of every asset the system has ever acquired, with licence metadata. **Beat** — the smallest narrative unit carrying one visual idea. **Cut Candidate Set** — the ranked list of editorially safe cut timestamps derived from the Audio Spine. **EDL** — edit decision list; an interchange format for pro NLEs. **Effect Descriptor** — the typed registry entry defining an effect's parameters, cost and constraints. **LUFS** — loudness units full scale, the broadcast loudness standard. **pHash** — perceptual hash used for duplicate detection. **Proxy** — low-resolution media used for fast preview. **Shot** — one contiguous span of screen time with a single base asset; hard-capped at 4 s. **Shot Acceptance Rate** — share of AI-planned shots the user does not alter; our primary quality metric. **Sub-shot ladder** — the ordered fallback strategies for splitting a long beat into compliant shots. **Style Profile** — the parameter bundle describing pacing, grade, texture, typography and audio character. **Rights Tier** — the A/B/C/D classification assigned to every asset at ingest, governing whether it may be selected. **Dispute Pack** — the per-project provenance PDF used to contest a Content ID claim. **EDSA** — YouTube's Educational, Documentary, Scientific, Artistic exception framework for otherwise-restricted content. **Transformation Score** — the measured degree of original contribution over source material, used as a monetisation-readiness proxy. **Embedded rights** — copyrighted material (typically a music recording) contained inside an otherwise public-domain asset. **Zero-Cost Mode** — the configuration in which every pipeline stage runs on free or self-hosted components.

## 17.3 Sources consulted

- Pexels API documentation — https://www.pexels.com/api/documentation/
- Pixabay API documentation — https://pixabay.com/api/docs/
- Freesound APIv2 overview — https://freesound.org/docs/api/overview.html
- Internet Archive / Prelinger Archives help — https://help.archive.org/help/prelinger-archive/
- Remotion licensing and pricing — https://www.remotion.pro/license and https://www.remotion.dev/docs/license/pricing
- Remotion Lambda cost examples — https://www.remotion.dev/docs/lambda/cost-example
- WhisperX (word-level timestamps, forced alignment) — https://github.com/m-bain/whisperx
- PySceneDetect — https://www.scenedetect.com/
- MapLibre GL JS camera and animation APIs — https://maplibre.org/maplibre-gl-js/docs/
- Lottie / lottie-web (After Effects → web animation) — https://github.com/airbnb/lottie-web
- ElevenLabs API pricing — https://elevenlabs.io/pricing/api
- DVIDS copyright information — https://api.dvidshub.net/docs/copyright
- National Archives Catalog API — https://www.archives.gov/research/catalog/help/api
- Library of Congress JSON API — https://www.loc.gov/apis/json-and-yaml/
- Europeana Search API — https://pro.europeana.eu/page/search
- Wikimedia Commons free media resources (music) — https://commons.wikimedia.org/wiki/Commons:Free_media_resources/Music
- Musopen — https://musopen.org/
- YouTube channel monetization policies (inauthentic content) — https://support.google.com/youtube/answer/1311392
- YouTube reused content FAQ — https://support.google.com/youtube/community-guide/271248162
- YouTube violent or graphic content policy — https://support.google.com/youtube/answer/2802008
- YouTube EDSA content evaluation — https://support.google.com/youtube/answer/6345162
- Watermark classification models (reference implementations) — https://github.com/LAION-AI/watermark-detection · https://huggingface.co/prithivMLmods/Watermark-Detection-SigLIP2

---

*End of document — AutoCine Studio PRD v1.0*
