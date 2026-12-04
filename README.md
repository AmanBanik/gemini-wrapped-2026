<div align="center">

# ✦ Gemini Wrapped 2026

**Spotify wrapped your music. YouTube wrapped your watch history. GitHub wrapped your commits. So why not Gemini?**

[![License: MIT](https://img.shields.io/badge/License-MIT-4FD1FF?style=for-the-badge&labelColor=0D0E14)](./LICENSE)
[![Zero Backend](https://img.shields.io/badge/Backend-Zero%20API%20%2F%20OAuth-9B72CB?style=for-the-badge&labelColor=0D0E14)](#how-it-works)
[![Gemini Canvas](https://img.shields.io/badge/Runs%20In-Gemini%20Canvas-4285F4?style=for-the-badge&labelColor=0D0E14)](https://gemini.google.com/app)
[![Live Example](https://img.shields.io/badge/Live%20Example-Aman's%20Wrapped-C6FF00?style=for-the-badge&labelColor=0D0E14)](https://gemini-wrapped-2026.vercel.app/aman/aman_banik_2026_wrapped.html)

<br />

[Launch Prompt Studio](https://gemini-wrapped-2026.vercel.app/) · [Experience Live Example](https://gemini-wrapped-2026.vercel.app/aman/aman_banik_2026_wrapped.html) · [Jump to Master Prompts](#the-master-prompts)

</div>

---

## What Is This?

**Gemini Wrapped 2026** is an open-source, zero-backend prompt studio and interactive `9:16` story template that turns a full year of your real Gemini conversation history into a persona-coded, audio-reactive **2026 Wrapped**—running 100% locally inside **Gemini Canvas**.

| Pillar | What You Get |
| :--- | :--- |
| **100% Private** | Zero OAuth, zero API keys, and zero servers. Everything runs directly inside your own Gemini account. |
| **Uniquely Yours** | Variable **10–15 slide pacing**, custom persona-derived color palette, and sculpted inline SVG badges—no two Wrappeds look alike. |
| **Tactile & Audio-Reactive** | Procedural Web Audio soundtrack (with stereo reverb/delay + MP3 upload), metallic scratch-off reveal, 3D flip cards, live canvas sandbox, duality slider, and a tap-to-stamp thermal receipt. |
| **Social-Ready Export** | Built-in **Share Studio** exporting crisp high-DPI PNGs in **Story (`9:16`)**, **Feed (`4:5`)**, and **Wide (`4:3`)** with anti-clipping auto-fit typography. |
| **Works Across Model Tiers** | Includes both a **Pro / Thinking (1-Shot)** prompt and a **Fast / Medium (2-Step Split)** prompt so lighter models never truncate. |

---

## Why & When This Was Built

December 2026 rolled around, **Semester 3 end-sems wrapped up**, and winter break officially kicked off. Every app on my phone was dropping its annual recap—and I realized most of my real late-night curiosity, college arcs, debugging rabbit holes, and side quests actually lived inside my Gemini chats.

I'm **Aman Banik**, an ECE undergrad at **NIT Agartala** building at the intersection of systems, ML, CUDA experiments, audio gear, and visual storytelling. What started as a quick break experiment turned into 8 iterations of UI polish, Web Audio synthesis, anti-clipping Canvas export math, and this lightweight Vercel Prompt Studio so anyone can spin up their own Wrapped in 30 seconds.

---

## How It Works

1. **Copy the prompt** from the [Prompt Studio](https://gemini-wrapped-2026.vercel.app/) (with optional vibe/music/privacy customization) or directly from the section below.
2. Open **[Gemini](https://gemini.google.com/app)** and toggle **Canvas ON**.
3. **Paste & hit Preview**—then export your `9:16`, `4:5`, or `4:3` cards straight from the final Share Studio slide.

---

## The Master Prompts

### Option A — Pro / Thinking Models (1-Shot)
> Turn **Canvas ON** in Gemini, paste this prompt, and hit **Preview**.

```text
Build my personal interactive, Spotify/YouTube-style 2026 Gemini Wrapped as a single self-contained HTML file (HTML + Tailwind CDN + Google Fonts + inline JS) grounded strictly in my real conversation history and memory from 2026 up to today.

NON-NEGOTIABLE RULES:
1. 100% Grounded & Public-Safe: Use ONLY verified facts, milestones, music taste, inside jokes, study/work arcs, hobbies, and projects from my history. NEVER invent numbers, fake stats, or expose anything private/sensitive.
2. Style & Visual Reference (Inspiration ONLY — NEVER 1:1 Copy):
   - You may reference https://gemini-wrapped-2026.vercel.app/aman/aman_banik_2026_wrapped.html strictly for aesthetic polish, background depth, and interactive craft (subtle architectural grid backdrop, giant outlined "2026" desktop watermark, per-slide shifting radial ambient auras, bold display sans + italic serif + monospace typography contrast, and tactile cards).
   - STRICT ANTI-CLONE RULE: Do NOT build a 1:1 copy. Never reuse that reference's exact color palette, slide sequence, topics, badges, widgets, or any personal content/lore from it. Invent a fresh persona-coded color system, custom visual mood, and interactive mechanics tailored uniquely to MY 2026 year.
3. Authentic Narrative (10–15 Slides): Blend personal life, music taste, inside jokes, study/work arcs, and standout projects so it feels warm and human—never like a dry resume.
   Adapt the slide flow and interactive toys to fit my actual year (mixing visual storytelling with 3–4 bespoke tactile moments), covering beats like:
   - Hero Intro + Animated Year Momentum Curve (clickable milestones)
   - Soundtrack & Vibe (my real top tracks/artists + live audio visualizer)
   - Personality DNA (high-contrast Neo-Bento trait matrix with tap-to-inspect details)
   - Plot of the Year Centerpiece (interactive multi-step highlight of my biggest arc)
   - Core Memory / Plot Twist (metallic scratch-off canvas reveal + custom interactive trigger suited to the memory)
   - 3D Flip Cards for standout builds/chapters + a live interactive Canvas sandbox themed specifically to MY interests
   - Off-Duty vs. Locked-In Duality Slider (smoothly blending personal life & focus mode)
   - Collector's Vault (4–5 original sculpted inline SVG badges; ZERO OS emojis anywhere)
   - Serrated Tap-to-Stamp Thermal Receipt logging my year chronologically with multiply ink stamps
   - Next-Chapter Ambitions Quest Board (clickable targets without rigid year lock-ins)
   - Multi-Format Share Studio: 3 distinct card styles (Bento, Poster, OG Glass) × 4 persona colorways + Save Image modal exporting crisp high-DPI PNGs in Story (9:16), Feed (4:5), and Wide (4:3 with architectural "2026" backdrop), plus a mobile long-press preview modal.
4. Responsive Architecture & Anti-Clipping Polish:
   - Center the 9:16 story player on desktop with external ← / → arrows, a subtle grid background, per-slide shifting ambient auras, and a giant outlined architectural "2026" watermark on wide viewports (>= 720px).
   - Enforce a mobile top-left safe zone (padding-left: 60px on <= 540px), white-space: nowrap on all pills/badges, and an auto-fitting drawFittedText() helper on all PNG exports so zero text ever clips.
5. Connected Web Audio Engine (Zero External URLs):
   - Synthesize 3–5 seamless procedural ambient/lo-fi/synth tracks via Web Audio API (with stereo reverb/delay + optional local MP3 upload) plus subtle UI chimes and stamp thuds. Start playback cleanly on the first "Start Experience" tap.
6. Bulletproof Execution:
   - Single runnable HTML file for Gemini Canvas Preview, zero alert()/confirm(), full tap/swipe/keyboard navigation, and clean window.onload initialization.
```

---

### Option B — Fast / Medium Models (2-Step Split)
> Recommended on lighter/faster models so memory auditing and UI generation stay sharp without truncation.

<details>
<summary><strong>Step 1 — Memory Audit & Blueprint (run first)</strong></summary>

```text
[STEP 1 OF 2 — MEMORY AUDIT & STORY BLUEPRINT]
Before writing any code, audit my 2026 conversation history and memory (100% grounded, ZERO fabricated stats, ZERO private/sensitive details) and draft my original, personalized 2026 Wrapped Blueprint (10–12 slides).

Output a concise, structured plan tailored uniquely to me (no generic templates):
1. My 2026 Persona Archetype title + an original 4-color Neo-Bento hex palette & typography mood matching my vibe.
2. My Year Momentum Arc (3 chronological milestones).
3. My Soundtrack & Vibe (real tracks/artists or listening moods).
4. Personality DNA (4 sharp traits).
5. Plot of the Year (my biggest arc broken into 4 stages) & Core Memory / Plot Twist (for a scratch-off reveal + custom interactive trigger).
6. 3 Standout Chapters (for 3D flip cards) + a bespoke interactive Canvas toy theme suited specifically to my interests.
7. Off-Duty vs. Locked-In Duality items (4 each).
8. 4–5 original Collector's Vault Badge concepts + 8–10 chronological Thermal Receipt lines.
9. 4–6 Next-Chapter Ambitions.

Wait for my reply before generating code.
```

</details>

<details>
<summary><strong>Step 2 — Build UI in Gemini Canvas (run right after Step 1)</strong></summary>

```text
[STEP 2 OF 2 — BUILD THE INTERACTIVE 9:16 WRAPPED IN CANVAS]
Using the exact Blueprint above, generate a single self-contained runnable HTML file in Gemini Canvas (HTML + Tailwind CDN + Google Fonts + inline JS).

STYLE REFERENCE (INSPIRATION ONLY — DO NOT 1:1 COPY):
- You may reference https://gemini-wrapped-2026.vercel.app/aman/aman_banik_2026_wrapped.html strictly for visual polish, background depth (subtle architectural grid, giant outlined "2026" desktop watermark, per-slide shifting ambient auras), and tactile craft.
- NEVER clone it 1:1 and NEVER reuse its colors, slide themes, or personal details—style everything exclusively from MY Blueprint above.

ENGINEERING SPEC:
- Vertical 9:16 Story Player centered on desktop with external ← / → arrows, architectural outlined "2026" watermark on wide screens (>= 720px), segmented top progress bars, mobile top-left safe zone (padding-left: 60px on <= 540px), and tap/swipe/keyboard (←, →, Space) navigation.
- Zero OS emojis anywhere — use crisp inline SVG icons and sculpted SVG badges.
- Include tactile interactivity adapted to my Blueprint: clickable momentum arc, metallic scratch-off reveal canvas, 3D flip cards, bespoke interactive canvas toy, duality range slider, and a serrated tap-to-stamp thermal receipt.
- Synthesize 2 clean procedural Web Audio ambient tracks (Lo-Fi & Synth) + subtle UI chimes via Web Audio API (no external audio URLs), starting cleanly on the "Start Experience" tap.
- Final Share Studio slide: high-DPI HTML5 Canvas PNG export (Story 9:16 & Feed 4:5) with a strict drawFittedText() helper so zero text ever clips, plus a mobile long-press preview image modal.
- Zero alert()/confirm() calls, zero placeholders, and clean window.onload initialization.
```

</details>

---

## Repository Structure & Zero-Config Deployment

No `package.json`, no bundler, and zero build steps—just static HTML served instantly on Vercel or GitHub Pages.

```text
gemini-wrapped-2026/
├── index.html                           # Vercel landing page (Gemini Wrapped Prompt Studio)
├── aman/
│   └── aman_banik_2026_wrapped.html     # Creator's live 13-slide interactive Wrapped example
├── LICENSE                              # MIT License
└── README.md                            # Story, deployment guide & Master Prompts
```

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/AmanBanik/gemini-wrapped-2026)

1. Fork or clone [`AmanBanik/gemini-wrapped-2026`](https://github.com/AmanBanik/gemini-wrapped-2026).
2. Import into **Vercel** (Framework Preset: **Other**) and hit **Deploy**.
3. *(Optional)* Update `<link rel="canonical">` and `og:url` in `index.html` if you attach a custom domain.

---

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for full details—feel free to fork, customize, and share your own Wrapped!

---

## Connect

**CuratedWithCompute** • Built by **Aman Banik**

- **Repository:** [github.com/AmanBanik/gemini-wrapped-2026](https://github.com/AmanBanik/gemini-wrapped-2026)
- **GitHub:** [github.com/AmanBanik](https://github.com/AmanBanik)
- **LinkedIn:** [linkedin.com/in/aman-alph-ed](https://www.linkedin.com/in/aman-alph-ed)
- **X:** [x.com/AlphedDotDev](https://x.com/AlphedDotDev)

---

*Disclaimer: This is an independent open-source community project and is not affiliated with, endorsed by, or sponsored by Google LLC.*