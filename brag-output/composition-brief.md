# Hyperframes Composition Brief: Aorta Viewer (bitsXlaMarató)

## Objective
Create a short launch-style brag video for Aorta Viewer.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080, 30 fps
- Duration: 21.3 seconds

## Source Material
- Project root: `/home/pol/cuberhaus/bitsXlaMarato`
- Primary files read: `README.md`, `AGENTS.md`, `PERFORMANCE.md`, `web/frontend/src/index.html`, `styles.css`, `app/app.html`, `app/app.css`, and every component template and stylesheet under `web/frontend/src/app/components/` (`upload`, `job-status`, `frame-viewer`, `diameter`, `three-viewer`), plus `web/backend/services/{diameter,mesh,mesh_improved,inference}.py` and `app.py` job messages.
- Product name: Aorta Viewer (page title: `Aorta Viewer – bitsXlaMarató`)
- Tagline / strongest claim: `Ecography Segmentation + 3D` (the app's own subtitle). Strongest *result*: the same frame measures 4.4252 cm (Original) vs 2.7691 cm (Improved).
- Key UI or visual moment to recreate: the diameter comparison (`Measurement — Original` vs `Measurement — Improved`), with the real mask preview geometry (red measurement line, dashed teal bounding rect, dashed yellow ellipse). Upload zone, job-status card, Frame Viewer with `Showing Overlay`, and the two `3D Model` cards support it.
- Copy that must appear verbatim:
  - `Drop ecography video here or click to browse`
  - `Start Processing`
  - `Model optimized and ready` / `FP16 + batched pipeline`
  - `Processing frame N/101` / `101 / 101 (100%)`
  - `Showing Overlay`, `Frame N / 101`
  - `Measurement — Original`, `Measurement — Improved`, `Measure Diameter`
  - `Possible AAA detected (>= 3.0 cm)`, `Within normal range (< 3.0 cm)`
  - `3D Model — Original`, `3D Model — Improved`, `Drag to rotate, scroll to zoom`
  - `Aorta Viewer`, `Ecography Segmentation + 3D`, `bitsXlaMarató`
- Invented framing lines (allowed, they assert nothing about the product): `Find the aorta.`, `Same frame. Two methods.`. Also `Mask R-CNN found it.`, which is grounded (README: "We fine-tuned Mask RCNN").

## Creative Direction
- Tone preset: polished
- Creative direction: quiet clinical product film. The app's own dark UI, patient-anonymous ultrasound, one honest reveal.
- Interpretation: four scenes, calm holds, blur-swap seams on one constant dark ground, no flashy effects. The reveal in scene 3 is carried by two numbers and a color.
- Angle: Same frame, two methods. The hackathon diameter method reads 4.4252 cm and the improved method reads 2.7691 cm on the same real frame, and the app's own text explains why. Around that sit the real flow (drop, process, scrub) and the two meshes.
- Hook: full-bleed real ultrasound, `Find the aorta.`, then a scan line sweeps and the blue mask blooms, `Mask R-CNN found it.`
- Outro / punchline: the teal mesh turns alone, then `Aorta Viewer` / `Ecography Segmentation + 3D` / `bitsXlaMarató`, held for 2+ seconds.
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign (use the app's own palette and CSS)
  - Diagnostic claims. The `Possible AAA detected` badge is shown as the app's own output.
  - Patient identifiers (the uploaded file is shown as `ecography_S1.avi`)

## Visual Identity
- Background: `#0f1117` (cards `#1a1d27`, controls `#242736`, borders `#2d3045`)
- Text: `#e4e6ed` (secondary `#9ca0b0`, muted `#6b7084`)
- Accent: `#7c8aff`; teal `#4ecdc4`; red `#ff6b6b`; yellow `#f7b731`; pink `#fc0373`; progress gradient `#6c63ff` to `#4ecdc4`
- Display font: Inter (bundled)
- Body font: Inter. Numbers and data: JetBrains Mono (both bundled)
- Visual references from the project: the app's topbar, drop zone, job-status card, frame viewer, diameter result card, 3D viewer cards.

## Storyboard
Use the storyboard in `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Find the aorta — 4.39s — real ultrasound full-bleed, `Find the aorta.`, scan-line mask reveal, `Mask R-CNN found it.`
2. Drop it in — 4.90s — upload zone, file lands, `Start Processing`, progress to `101 / 101 (100%)`, `COMPLETE`, `101 frames in ~5 s`
3. Same frame, two methods — 4.91s — Frame Viewer scrub to frame 59, camera drops to two measurement cards, two clicks, `4.4252 cm` vs `2.7691 cm`, `Same frame. Two methods.`
4. Both meshes, then the name — 7.08s (to 21.3) — `3D Model — Original` and `— Improved` turning, the pink mesh falls away, title lands and holds

## Audio
- Audio role: warm bed with sparse professional accents.
- Audio arc: music fades in under the hook, stays flat through the UI scenes, lifts slightly into the title, fades out over the last ~2s. SFX are tiny and sit on visible actions.
- Music: `happy-beats-business-moves-vol-12-by-ende-dot-app.mp3`
- Music treatment: `data-volume` ~0.30, fade-in ~0.8s, fade-out from ~19.3s to the end.
- Music cue guidance: bundled preset at `composition/assets/cues/happy-beats-business-moves-vol-12-by-ende-dot-app.music-cues.json` (109.96 BPM). Strong cues: 10.93 (Original measurement lands), 17.47 (cards fall away), 18.56 (title lands). Beats: 2.73 (bloom), ~5.46 (file drop), 6.56 (Start Processing click), ~12.02 (Improved measurement).
- Audio-reactive treatment: subtle. Pre-extracted band/RMS data (`assets/audio-env.js`, from `extract-audio-data.py`) lifts the mask glow after the bloom, the improved mesh's rim light, and the title halo. No waveform or equalizer visuals.
- Audio-coupled moments:
  - Scene 1 bloom — soft accent on the scan-line reveal
  - Scene 2 file drop, Start Processing click — tactile UI sounds
  - Scene 3 two `Measure Diameter` clicks and result arrivals — quiet confirmations
  - Scene 4 title — one soft low accent
- SFX selection guidance: low high-frequency-risk files only (`bong_001`, `click_002/003`, `drop_001`, `impactSoft_medium_*`); at 0.45-0.8 volume so they sit under the music.
- SFX analysis guidance: `<skill-dir>/assets/sfx/sfx-analysis.md`.
- Exact SFX choice: chosen after the visuals exist (see `index.html`).
- Audio files: copied into `composition/assets/music/` and `composition/assets/sfx/`.

## Hyperframes Instructions
Build with the Hyperframes contract: one sub-composition per scene (`compositions/*.html`), local `assets/` only, no network at render time (GSAP and Three.js are vendored under `assets/vendor/`). Three.js scene is driven from the scene's paused GSAP timeline via `onUpdate`, with a `window.__hf.buildReady` promise for the mesh load. Palette and fonts are declared as root variables. Run `npx hyperframes check` as the single gate before render.
