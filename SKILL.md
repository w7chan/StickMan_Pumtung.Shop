---
name: viral-2d
description: >-
  Create viral 2D Flat Vector Puppet / Cutout storytelling videos (16:9 or 9:16)
  with HyperFrames, SVG, and GSAP — modeled after Thai narration / manhwa /
  survival-drama channels (e.g. FoodFlow). Covers lineless semi-chibi SVG
  character rigs, shallow-DOF background blur, radial item glows, diegetic
  phone UI cards, top-left context HUD badges, fast-cut shot-reverse-shot
  pacing, and thick-stroked Thai subtitles.
---

# Viral 2D Storytelling Animation (`viral-2d`)

Build fast-paced, lightweight, code-driven **2D Flat Vector Puppet / Cutout Motion Graphic** storytelling videos using **HyperFrames + SVG + GSAP**. Designed for long-form or short-form narrated stories (apocalypse, reincarnation, drama, mystery, manhwa-style narration) with high visual clarity and minimal render overhead.

---

## 1. Visual Identity & Color System

- **Lineless Flat Vector**: Zero outer strokes (`stroke="none"`) on characters and props. Separate overlapping body parts and layers using **flat color contrast** and **soft geometric shadows** (e.g., curved chin shadow on the neck).
- **Color Palettes**:
  - **Suspense / Magic / Title Card**: Deep navy-purple radial background (`#251E45` center → `#141129` → `#0C0A18` edge) paired with warm amber/orange highlights (`#E87A24`, `#FFBA5C`).
  - **Night Exterior**: Sky gradient (`#101228` → `#262945`), dark building silhouettes (`#23253E`–`#2E314F`), warm lit rectangular windows (`#D4AA66`).
  - **Warm Interior (Mall / Living Room)**: Cream/beige walls (`#DFC8AD`), warm wood furniture (`#A6724C`, `#8C6449`), clean flat shapes.
  - **Flashback (`ชาติก่อน`)**: Apply `filter: sepia(0.75) saturate(0.6) brightness(0.88)` across the scene wrapper + top-left badge `ชาติก่อน`.

---

## 2. Character Design & Modular SVG Rigging

- **Proportions**: Semi-chibi **1:3.5 to 1:4** head-to-body ratio.
- **Modular SVG Layer Hierarchy** (build each character as a `<g>` with named sub-groups so GSAP can animate parts independently):
  1. `back-hair` (if long hair)
  2. `legs` & `torso` (rounded `rect` / `path`, simple clothing details like buttons, vests, belts)
  3. `neck` + curved `chin-shadow` (`path` in darker skin tone)
  4. `head` (`rect` with large `rx`, e.g., `rx="44"` on a `96x108` head)
  5. `front-hair` + accessories (hair clips, glasses, sunglasses)
  6. `face`:
     - `brows`: rounded `rect`s rotated for emotion (angry, worried, happy)
     - `eyes`: dark ovals (`#1E1B18`) with **1 small white highlight dot** (`#FFFFFF`)
     - `blush`: soft pink ovals (`#F29B88`, `opacity: 0.45`)
     - `nose`: subtle curved `path`
     - `mouth`: **Sprite-swapped `<g>` poses** (neutral line, smile arc, open oval for talking/shock). Toggle `opacity` / `display` on talk beats instead of complex phoneme lip-sync.
  7. `arms` (2-segment shoulder + forearm/hand `rect`s with rounded caps) for reusable poses (holding glowing phone, pointing, crossed arms, raised hand).

---

## 3. Depth, Lighting & Compositing

- **Simulated Shallow Depth of Field (DOF)**:
  - On **Medium / Close-up shots**, wrap the background in `#bg-layer` and apply `filter: blur(10px)` to `blur(12px)` so the flat foreground character pops immediately.
  - Use blurred silhouette pedestrians (`filter: blur(6px)`) on left/right edges in crowd/mall scenes.
- **Radial Glows**:
  - Place a `.item-glow` (`radial-gradient(circle, rgba(255,224,140,0.42) 0%, rgba(255,198,92,0) 72%)`) behind magical items, phones, or key props.
- **Vignette**:
  - Always include a subtle `.vignette` overlay (`radial-gradient(ellipse at center, transparent 55%, rgba(0,0,0,0.45) 100%)`) at `z-index: 15`.

---

## 4. UI, HUD & Prop Storytelling

- **Top-Left Context Badge (`.hud-badge`)**:
  - Pill-shaped dark badge (`rgba(24,25,38,0.92)`, `border-radius: 18px`, `top: 38px; left: 42px`) showing time/location/timeline: e.g., `วันศุกร์ 18:00`, `เหลือ 1 ชม.`, `คืนแรก | -30 °C`, `ชาติก่อน`, or CCTV `● REC`.
- **Diegetic Phone UI & Cards**:
  - Show plot-critical info (app screens, money transfers, chat messages, bills) as large, centered, rounded-corner flat UI mockups readable in 1–2 seconds.
- **Thought Bubbles**:
  - White rounded/oval callout bubble next to a character's head to visualize memories or hypothetical actions.

---

## 5. Typography & Subtitles

- **Font**: `Kanit` or `Noto Sans Thai` (weight `700`–`800`, loaded via Google Fonts).
- **Subtitle Style**:
  - Centered at bottom (`bottom: 58px`), `font-size: 54px`, `#FFFFFF` fill.
  - Thick black outline using `-webkit-text-stroke: 12px #111111; paint-order: stroke fill;` and `text-shadow: 0 6px 14px rgba(0,0,0,0.75)`.

---

## 6. Animation & Pacing Rules

- **100% Transform-based**: Animate only `x`, `y`, `scale`, `rotation`, `opacity`, and `filter` via GSAP (`window.__timelines["main"] = tl`).
- **Fast-Cut Rhythm (1.5s – 3.5s per shot)**:
  - Use **Hard Cuts** (`tl.set("#scenePrev", { opacity: 0 }, t); tl.set("#sceneNext", { opacity: 1 }, t);`) aligned with narration beats.
  - Alternate between: **Wide Establishing Shot** → **Close-up (Blurred BG)** → **Prop / Phone UI Insert**.
- **Zero Static Dead Air**:
  - Even on "still" shots, apply a slow camera push-in (`scale: 1.0 -> 1.045`), gentle `sine.inOut` float on items, or `back.out(1.4)` pop-ins on UI/props.

---

## 7. HyperFrames Rendering Workflow

1. Scaffold or open a HyperFrames project (`hyperframes init`).
2. Set `#root` attributes: `data-composition-id="main"`, `data-start="0"`, `data-duration="<seconds>"`, `data-fps="30"`, `data-width="1920"`, `data-height="1080"` (or `1080x1920` for 9:16 Shorts).
3. Attach voiceover/SFX with `<audio src="assets/voiceover.mp3" data-start="0" data-duration="<seconds>" data-track-index="1"></audio>`.
4. Render to MP4:
   ```bash
   hyperframes render . -o output.mp4 --quality looks
   ```
5. Inspect the rendered MP4 frames before delivering to verify character framing, subtitle legibility, and cut timing.
