---
name: hyperframes
description: Create video compositions, animations, title cards, overlays, captions, voiceovers, audio-reactive visuals, and scene transitions in HyperFrames HTML. Use when asked to build any HTML-based video content, add captions or subtitles synced to audio, generate text-to-speech narration, create audio-reactive animation (beat sync, glow, pulse driven by music), add animated text highlighting (marker sweeps, hand-drawn circles, burst lines, scribble, sketchout), or add transitions between scenes (crossfades, wipes, reveals, shader transitions). Covers composition authoring, timing, media, and the full video production workflow. For CLI commands (init, lint, preview, render, transcribe, tts) see the hyperframes-cli skill.
---

# HyperFrames

HTML is the source of truth for video. A composition is an HTML file with `data-*` attributes for timing, a GSAP timeline for animation, and CSS for appearance.

## Approach (5-Step Workflow)

1. **What** — narrative arc, key moments, emotional beats
2. **Structure** — compositions, sub-compositions, track assignment
3. **Timing** — clip durations, transition placement, pacing
4. **Layout** — build end-state first (CSS positioning before animation)
5. **Animate** — add motion using GSAP

## Visual Identity Gate (Mandatory)

Before writing any composition HTML, follow this priority:

1. Read `DESIGN.md` if it exists
2. Read `visual-style.md` if it exists
3. If user named a style (e.g., "Swiss Pulse"), read `visual-styles.md` for 8 presets, generate minimal `DESIGN.md`
4. If none above: ask 3 questions (mood, light/dark, brand colors/fonts), then generate `DESIGN.md`

Every composition must trace its palette and typography back to a DESIGN.md, visual-style.md, or explicit user direction.

## Layout Before Animation

Position every element where it should be at its **most visible moment** (hero frame), using static HTML+CSS first, then add GSAP tweens.

### Process
1. Identify hero frame for each scene
2. Write static CSS: `.scene-content` MUST fill scene via `width: 100%; height: 100%; padding: Npx; display: flex; flex-direction: column; gap: Npx; box-sizing: border-box`. Use padding for positioning, never `position: absolute; top: Npx` on content containers.
3. Add entrances with `gsap.from()` — animate FROM offscreen TO CSS position
4. Add exits with `gsap.to()` — animate TO offscreen FROM CSS position

### Example (Correct Approach)
```css
.scene-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  height: 100%;
  padding: 120px 160px;
  gap: 24px;
  box-sizing: border-box;
}
.title {
  font-size: 120px;
}
.subtitle {
  font-size: 42px;
}
```

```javascript
tl.from(".title", { y: 60, opacity: 0, duration: 0.6, ease: "power3.out" }, 0);
tl.from(".subtitle", { y: 40, opacity: 0, duration: 0.5, ease: "power3.out" }, 0.2);
tl.from(".logo", { scale: 0.8, opacity: 0, duration: 0.4, ease: "power2.out" }, 0.3);

tl.to(".title", { y: -40, opacity: 0, duration: 0.4, ease: "power2.in" }, 3);
tl.to(".subtitle", { y: -30, opacity: 0, duration: 0.3, ease: "power2.in" }, 3.1);
tl.to(".logo", { scale: 0.9, opacity: 0, duration: 0.3, ease: "power2.in" }, 3.2);
```

### Wrong Approach (Hardcoded Dimensions/Absolute Positioning)
```css
.scene-content {
  position: absolute;
  top: 200px;
  left: 160px;
  width: 1920px;
  height: 1080px;
  display: flex;
}
```

## Data Attributes

### All Clips

| Attribute | Required | Values |
|-----------|----------|--------|
| `id` | Yes | Unique identifier |
| `data-start` | Yes | Seconds or clip ID reference (`"el-1"`, `"intro + 2"`) |
| `data-duration` | Required for img/div/compositions | Seconds (video/audio defaults to media duration) |
| `data-track-index` | Yes | Integer (same-track clips cannot overlap) |
| `data-media-start` | No | Trim offset into source (seconds) |
| `data-volume` | No | 0-1 (default 1) |

Note: `data-track-index` does **not** affect visual layering — use CSS `z-index`.

### Composition Clips

| Attribute | Required | Values |
|-----------|----------|--------|
| `data-composition-id` | Yes | Unique composition ID |
| `data-start` | Yes | Start time (root: use `"0"`) |
| `data-duration` | Yes | Takes precedence over GSAP timeline duration |
| `data-width` / `data-height` | Yes | Pixel dimensions (1920x1080 or 1080x1920) |
| `data-composition-src` | No | Path to external HTML file |

## Composition Structure

**Sub-compositions** use `<template>` wrapper:

```html
<template id="my-comp-template">
  <div data-composition-id="my-comp" data-width="1920" data-height="1080">
    <!-- content -->
    <style>
      [data-composition-id="my-comp"] {
        /* scoped styles */
      }
    </style>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <script>
      window.__timelines = window.__timelines || {};
      const tl = gsap.timeline({ paused: true });
      // tweens...
      window.__timelines["my-comp"] = tl;
    </script>
  </div>
</template>
```

**Standalone compositions** (main `index.html`) do NOT use `<template>` — put `data-composition-id` div directly in `<body>`.

Load in root:
```html
<div id="el-1" data-composition-id="my-comp" data-composition-src="compositions/my-comp.html" data-start="0" data-duration="10" data-track-index="1"></div>
```

## Video and Audio

Video must be `muted playsinline`. Audio is always separate `<audio>` element:

```html
<video
  id="el-v"
  data-start="0"
  data-duration="30"
  data-track-index="0"
  src="video.mp4"
  muted
  playsinline
></video>
<audio
  id="el-a"
  data-start="0"
  data-duration="30"
  data-track-index="2"
  src="video.mp4"
  data-volume="1"
></audio>
```

## Timeline Contract

- All timelines start `{ paused: true }` — framework controls playback
- Register every timeline: `window.__timelines["<composition-id>"] = tl`
- Framework auto-nests sub-timelines — do NOT manually add them
- Duration comes from `data-duration`, not GSAP timeline length
- Never create empty tweens to set duration

## Rules (Non-Negotiable)

**Deterministic:** No `Math.random()`, `Date.now()`, or time-based logic. Use seeded PRNG if needed.

**GSAP:** Only animate visual properties (`opacity`, `x`, `y`, `scale`, `rotation`, `color`, `backgroundColor`, `borderRadius`, transforms). Do NOT animate `visibility`, `display`, or call `video.play()`/`audio.play()`.

**Animation conflicts:** Never animate the same property on the same element from multiple timelines simultaneously.

**No `repeat: -1`:** Infinite-repeat timelines break capture. Calculate exact repeat count: `repeat: Math.ceil(duration / cycleDuration) - 1`.

**Synchronous timeline construction:** Never build timelines inside `async`/`await`, `setTimeout`, or Promises. Capture engine reads `window.__timelines` synchronously after page load.

### Never Do (10 Critical Items)

1. Forget `window.__timelines` registration
2. Use video for audio — always muted video + separate `<audio>`
3. Nest video inside a timed div — use a non-timed wrapper
4. Use `data-layer` (use `data-track-index`) or `data-end` (use `data-duration`)
5. Animate video element dimensions — animate a wrapper div
6. Call play/pause/seek on media — framework owns playback
7. Create a top-level container without `data-composition-id`
8. Use `repeat: -1` on any timeline or tween — always finite repeats
9. Build timelines asynchronously (inside `async`, `setTimeout`, `Promise`)
10. Use `gsap.set()` on clip elements from later scenes — they don't exist at page load. Use `tl.set(selector, vars, timePosition)` inside timeline at or after clip's `data-start` time instead.
11. Use `<br>` in content text — forced line breaks don't account for rendered font width. Let text wrap naturally via `max-width`. Exception: short display titles where each word is deliberately on its own line.

## Scene Transitions (Non-Negotiable)

Every multi-scene composition MUST follow ALL rules:

1. **ALWAYS use transitions between scenes.** No jump cuts.
2. **ALWAYS use entrance animations on every scene.** Every element animates IN via `gsap.from()`. No fully-formed elements.
3. **NEVER use exit animations** except on final scene. NO `gsap.to()` that animates opacity to 0, y offscreen, scale to 0 before a transition fires. Transition IS the exit. Outgoing scene's content MUST be fully visible when transition starts.
4. **Final scene only:** May fade elements out (fade to black). ONLY scene where `gsap.to(..., { opacity: 0 })` is allowed.

### Wrong Example
```javascript
// BANNED — empties scene before transition
tl.to("#s1-title", { opacity: 0, y: -40, duration: 0.4 }, 6.5);
tl.to("#s1-subtitle", { opacity: 0, duration: 0.3 }, 6.7);
// transition fires on empty frame
```

### Right Example
```javascript
// Scene 1 entrance animations
tl.from("#s1-title", { y: 50, opacity: 0, duration: 0.7, ease: "power3.out" }, 0.3);
tl.from("#s1-subtitle", { y: 30, opacity: 0, duration: 0.5, ease: "power2.out" }, 0.6);
// NO exit tweens — transition at 7.2s handles scene change
// Scene 2 entrance animations
tl.from("#s2-heading", { x: -40, opacity: 0, duration: 0.6, ease: "expo.out" }, 8.0);
```

## Animation Guardrails

- Offset first animation 0.1-0.3s (not t=0)
- Vary eases across entrance tweens — use at least 3 different eases per scene
- Don't repeat an entrance pattern within a scene
- Avoid full-screen linear gradients on dark backgrounds (H.264 banding — use radial or solid + localized glow)
- 60px+ headlines, 20px+ body, 16px+ data labels for rendered video
- `font-variant-numeric: tabular-nums` on number columns

When no `visual-style.md` or animation direction provided, follow `house-style.md` for defaults.

## Typography and Assets

- **Fonts:** Write `font-family` you want in CSS — compiler embeds supported fonts automatically. Compiler warns if font unsupported.
- Add `crossorigin="anonymous"` to external media
- For dynamic text overflow: `window.__hyperframes.fitTextFontSize(text, { maxWidth, fontFamily, fontWeight })`
- All files live at project root alongside `index.html`; sub-compositions use `../`

## Editing Existing Compositions

- Read full composition first — match existing fonts, colors, animation patterns
- Only change what was requested
- Preserve timing of unrelated clips

## Output Checklist

- `npx hyperframes lint` and `npx hyperframes validate` both pass
- Contrast warnings addressed (see Quality Checks)
- Animation choreography verified (see Quality Checks)

## Quality Checks

### Contrast

`hyperframes validate` runs a WCAG contrast audit by default. Seeks 5 timestamps, screenshots page, samples pixels behind text, computes ratios.

If warnings appear:
- On dark backgrounds: brighten failing color to 4.5:1 (normal text) or 3:1 (large text: 24px+ or 19px+ bold)
- On light backgrounds: darken it
- Stay within palette family — don't invent new color
- Re-run `hyperframes validate` until clean

Use `--no-contrast` to skip when iterating rapidly.

### Animation Map

After authoring animations, run:
```bash
node skills/hyperframes/scripts/animation-map.mjs <composition-dir> \
  --out <composition-dir>/.hyperframes/anim-map
```

Outputs single `animation-map.json` with:
- **Per-tween summaries:** e.g., `"#card1 animates opacity+y over 0.50s. moves 23px up. fades in. ends at (120, 200)"`
- **ASCII timeline:** Gantt chart of all tweens across composition duration
- **Stagger detection:** reports actual intervals (e.g., `"3 elements stagger at 120ms"`)
- **Dead zones:** periods over 1s with no animation — intentional hold or missing entrance?
- **Element lifecycles:** first/last animation time, final visibility
- **Scene snapshots:** visible element state at 5 key timestamps
- **Flags:** `offscreen`, `collision`, `invisible`, `paced-fast` (under 0.2s), `paced-slow` (over 2s)

Read JSON, scan summaries for unexpected content, check every flag (fix or justify), verify timeline shows intended choreography. Re-run after fixes.

Skip on small edits. Run on new compositions and significant animation changes.

## References (Loaded on Demand)

- **references/captions.md** — Captions, subtitles, lyrics, karaoke synced to audio. Tone-adaptive style detection, per-word styling, text overflow prevention, caption exit guarantees, word grouping. Read when adding any text synced to audio timing.
- **references/tts.md** — Text-to-speech with Kokoro-82M. Voice selection, speed tuning, TTS+captions workflow. Read when generating narration or voiceover.
- **references/audio-reactive.md** — Audio-reactive animation: map frequency bands and amplitude to GSAP properties. Read when visuals should respond to music, voice, or sound.
- **references/css-patterns.md** — CSS+GSAP marker highlighting: highlight, circle, burst, scribble, sketchout. Deterministic, fully seekable. Read when adding visual emphasis to text.
- **references/typography.md** — Typography: font pairing, OpenType features, dark-background adjustments, font discovery script. **Always read** — every composition has text.
- **references/motion-principles.md** — Motion design principles: easing as emotion, timing as weight, choreography as hierarchy, scene pacing, ambient motion, anti-patterns. Read when choreographing GSAP animations.
- **visual-styles.md** — 8 named visual styles (Swiss Pulse, Velvet Standard, Deconstructed, Maximalist Type, Data Drift, Soft Signal, Folk Frequency, Shadow Cut) with hex palettes, GSAP easing signatures, and shader pairings. Read when user names a style or when generating DESIGN.md.
- **house-style.md** — Default motion, sizing, and color palettes when no style specified.
- **patterns.md** — PiP, title cards, slide show patterns.
- **data-in-motion.md** — Data, stats, and infographic patterns.
- **references/transcript-guide.md** — Transcription commands, whisper models, external APIs, troubleshooting.
- **references/dynamic-techniques.md** — Dynamic caption animation techniques (karaoke, clip-path, slam, scatter, elastic, 3D).
- **references/transitions.md** — Scene transitions: crossfades, wipes, reveals, shader transitions. Energy/mood selection, CSS vs WebGL guidance. **Always read for multi-scene compositions** — scenes without transitions feel like jump cuts.

GSAP patterns and effects are in the `/gsap` skill.
