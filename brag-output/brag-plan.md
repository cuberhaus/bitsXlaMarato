# Brag Plan: Aorta Viewer (bitsXlaMarató)

## What is this app?
Aorta Viewer takes an ecography (ultrasound) video, runs a fine-tuned Mask R-CNN over every frame to segment the abdominal aorta, measures its diameter, and rebuilds it as a rotatable 3D mesh. It started as a 2022 bitsXlaMarató hackathon project, and the web app adds an "Original" and an "Improved" version of both the measurement and the mesh.

## The angle
**Same frame. Two methods.** The strongest thing in this repo is not a claim, it is a result the code can reproduce. The hackathon's diameter method (tallest bounding box) and the later "Improved" method (fitted-ellipse minor axis) disagree on the same real ultrasound frame. The app's own UI documents why: *"uses vertical extent only, so tilted shapes give inflated readings."* The video is a quiet clinical product film that shows the real flow, then lets that disagreement land, then shows the hackathon mesh next to the improved mesh.

No jokes. The subject is cardiovascular health. The restraint is the tone.

## Hook (first 2-3 seconds)
A full-bleed real ultrasound (grainy, slow cine loop). One line settles in at lower-left: **"Find the aorta."** Then a thin scan line sweeps across and the segmentation mask blooms over the vessel, and the line swaps to **"Mask R-CNN found it."**

## Key moments (the middle)
- **Drop it in.** The real upload screen: `Drop ecography video here or click to browse`. A file lands, `Start Processing` is clicked, and the progress bar fills to `101 / 101 (100%)`. The topbar shows the GPU badge and the "Model optimized and ready" card (`FP16 + batched pipeline`).
- **Scrub it.** The Frame Viewer plays the real overlay frames with the slider moving and `Frame N / 101` ticking, with `Showing Overlay` lit.
- **Same frame, two measurements.** Camera drops to the two measurement cards. Click `Measure Diameter` on each. Original reads **4.4252 cm**, red, `Possible AAA detected (>= 3.0 cm)`. Improved reads **2.7691 cm**, teal, `Within normal range (< 3.0 cm)`. Both values are computed by the repo's own `diameter.py` on the real mask for frame 59 at the app's default `0.03378 cm/px`. The mask previews carry the app's real overlay geometry: red measurement line, dashed teal bounding rect, dashed yellow ellipse.
- **3D, both versions.** `3D Model — Original` (pink, the real hackathon `mesh3D.stl`, blocky) beside `3D Model — Improved` (teal, from the repo's `mesh_improved.py` on the same masks, smooth), both slowly turning.

## Outro / punchline
The cards fall away and the teal improved mesh holds in the dark. **Aorta Viewer**, then the app's own subtitle **Ecography Segmentation + 3D**, then **bitsXlaMarató**. Long hold, silence-adjacent (music fades).

## User flow worth showing
1. **Entry:** drop an ecography video on the upload zone, click `Start Processing`.
2. **Key action:** processing completes (101 frames), scrub the overlay in the Frame Viewer, click `Measure Diameter` (Original vs Improved).
3. **Result:** two diameters on one frame, then two 3D meshes you can rotate.

## Tone
- Preset: `polished`
- Creative direction: quiet clinical product film. The app's own dark UI, real patient-anonymous ultrasound, one honest reveal.
- Interpretation: four scenes, long-ish holds, slow crossfade/blur-swap seams on one constant dark ground, nothing aggressive. The reveal in scene 3 is carried by two numbers and a color, not by effects.

## Format: landscape — 1920x1080
## Duration: 21.3 seconds (30 fps)

## Visual identity (from the project)
- Background: `#0f1117` (cards `#1a1d27`, inputs/buttons `#242736`, borders `#2d3045`)
- Accent: `#7c8aff` (periwinkle; primary buttons, the app's identity color). Supporting: teal `#4ecdc4` (ready/done/improved), red `#ff6b6b` (AAA flag / measurement line), yellow `#f7b731` (fitted ellipse), pink `#fc0373` (original mesh), mask blue `rgb(0,0,255)` at 0.5 alpha (the app's overlay).
- Text: `#e4e6ed` (secondary `#9ca0b0`, muted `#6b7084`)
- Display font: Inter (the app's `--font-sans`)
- Body font: Inter. Data and numbers: JetBrains Mono (the app's `--font-mono`). Both are bundled with Hyperframes.
- Strongest visual element: the real ultrasound with the blue mask blooming over the aorta, then the red-vs-teal diameter cards.

## Share copy (draft)
Introducing Aorta Viewer: drop in an ecography, get the aorta segmented, measured and rebuilt in 3D. Mask R-CNN, FastAPI and Angular, from bitsXlaMarató.

## Audio direction
- Role: warm, steady bed with sparse professional accents.
- Music: `happy-beats-business-moves-vol-12` (steady and clean, the bundled pick for `polished`), ~110 BPM.
- Music treatment: fades in over the first ~0.8s at ~0.30, sits under the UI scenes, fades out across the final hold (~19.3s to 21.3s).
- Music cue guidance: bundled preset read (`vol-12.music-cues.json/.md`, 109.96 BPM). Strong cues I intend to lock: **10.93s** (Original measurement lands), **17.47s** (cards fall away / title scene begins), **18.56s** ("Aorta Viewer" lands). Beat-grid windows for sequential events: mask bloom at 2.73s, file drop at ~5.46s, `Start Processing` click at 6.56s, Improved measurement at ~12.02s. Cues are hints only; readability wins.
- Audio-reactive treatment: subtle. Music RMS/bass gently lifts the mask glow after the bloom, and the improved mesh's rim light plus the outro title halo. No waveform or equalizer visuals.
- SFX posture: sparse, motion-matched, quiet.
- Audio-coupled moments: file landing in the drop zone, two button clicks (`Start Processing`, `Measure Diameter`), the mask bloom accent, and one soft low accent when the title lands.
- Restraint rule: no stinger on every beat, nothing aggressive, no sound under the final hold except the music tail.

## Storyboard

### Scene 1 — Find the aorta — 4.39s (0.00-4.39)
Real ultrasound (patient-anonymous frames from the repo's `videos/frames_601_S1`), full-bleed, a slow cine loop with a gentle push-in. `Find the aorta.` enters at ~0.4s and holds ~2.2s (3 words, hook line gets the longest hold). At 2.73s a thin scan line sweeps left to right and the mask blooms behind it; the line swaps to `Mask R-CNN found it.` (4 words, holds ~1.4s) before the seam.
Sequential/interaction: yes. The scan line reveals the real mask as it moves (the mask is revealed by the sweep, not faded).
Audio intent: held breath, then one soft accent on the bloom.
Audio-coupled idea: soft low accent at the bloom (beat-grid 2.73s).
Music: warm bed fading in.
Transition mood: soft blur-swap on the shared dark ground → Scene 2

### Scene 2 — Drop it in — 4.90s (4.39-9.29)
The app UI at video scale: topbar (`Aorta Viewer`, `Ecography Segmentation + 3D`, GPU badge), the compile card (`Model optimized and ready`), the dashed drop zone. A file chip drops in, the filename appears in the app's mono accent text, the cursor moves to `Start Processing` and clicks (6.56s). The job-status card takes over: `RUNNING INFERENCE`, `Processing frame N/101`, bar fills with the app's purple-to-teal gradient to `101 / 101 (100%)`, badge flips to `COMPLETE`. Caption in mono: `101 frames in ~5 s` (from PERFORMANCE.md).
Sequential/interaction: yes. Simulated drag-drop, cursor move, click, and a counting progress bar.
Audio intent: tactile and clean.
Audio-coupled idea: soft drop SFX on the file landing, click on Start Processing.
Music: bed continues, unchanged.
Transition mood: blur-swap on the same ground, the job card becomes the viewer → Scene 3

### Scene 3 — Same frame, two methods — 4.91s (9.29-14.20)
Frame Viewer card plays the real overlay frames (slider travels, `Frame N / 101` ticks, `Showing Overlay` lit) and lands on frame 59. The camera eases down to the two measurement cards, labelled `Measurement — Original` and `Measurement — Improved`. Click `Measure Diameter` on the left (lands near the 10.93s strong cue): `4.4252 cm`, red, `Possible AAA detected (>= 3.0 cm)`, with the bounding-box mask preview. Click on the right (~12.02s): `2.7691 cm`, teal, `Within normal range (< 3.0 cm)`, with the ellipse and minor-axis line. Caption lands after both: `Same frame. Two methods.` (4 words, held ≥1.5s).
Sequential/interaction: yes. Scrub, camera drop, two clicks, two results arriving one by one. Each result holds ≥1.8s after arriving.
Audio intent: two small confirmations, the second with a touch more weight.
Audio-coupled idea: click + result pop on each card.
Music: bed continues; the strong cue at 10.93s carries the first reveal.
Transition mood: blur-swap, cards dissolve to the dark ground → Scene 4

### Scene 4 — Both meshes, then the name — 7.08s (14.20-21.28, rounded to 21.30)
Two `3D Model` cards (`Original` pink and blocky, `Improved` teal and smooth), real geometry, turning slowly, with the app's hint `Drag to rotate, scroll to zoom`. At the 17.47s strong cue the cards and the pink mesh fall away, and the teal mesh turns alone. At the 18.56s strong cue `Aorta Viewer` lands, then `Ecography Segmentation + 3D`, then a small `bitsXlaMarató`. Hold on the name for ≥2s as the music fades.
Sequential/interaction: yes. Two meshes arrive one after the other; three title lines arrive one by one.
Audio intent: lift, then resolve.
Audio-coupled idea: one soft low accent when the title lands, no other SFX.
Music: bed swells slightly into the title, then fades out.
Transition mood: end.

**Music mood for this video:** polished, steady
**Audio summary:** a warm bed with four quiet UI cues, one soft accent on the bloom, and one low accent on the title, fading to a clean last second.

## Grounding notes (what is on screen and where it comes from)
- UI strings: from `web/frontend/src/app/**` (`app.html`, `upload.html`, `job-status.*`, `frame-viewer.html`, `diameter.html`, `three-viewer.html`).
- `101 frames in ~5 s`: `PERFORMANCE.md` ("101 frames in ~5s on RTX 5090").
- Diameter numbers and overlay geometry: computed by `web/backend/services/diameter.py` on `videos/mascara/59.tiff` at `0.03378 cm/px` (the app default). Not typed in by hand.
- Meshes: Original is `videos/mascara/mesh3D.stl` (hackathon output, decimated for the web). Improved is `web/backend/services/mesh_improved.py` run on the same mask stack.
- Ultrasound frames: `videos/frames_601_S1/`, with the repo's own masks in `videos/mascara/`. Frames 40 and 50 have no mask in the repo, so the nearest neighbor mask is reused for those single frames.
- Stand-in: the uploaded filename is shown as `ecography_S1.avi` (not the real case code), since the video will be public.
- Clinical note: the app's `Possible AAA detected` label is shown as the app's own output for that measurement, not as a diagnosis.

## Build notes (added after composition)

- On-screen values are the exact `diameter.py` outputs for frame 59: **4.4252 cm** (Original) and **2.7691 cm** (Improved), at the app's default `0.03378 cm/px`.
- The dashed yellow ellipse is drawn with the true major/minor axes (`rx=41`, `ry=212.2`, rotated 74.7 degrees). The app's own SVG draws it about 90 degrees off, so the video shows the corrected geometry.
- Frames 40 and 50 have no mask in the repo; the nearest neighbour mask (39, 51) is reused for those single frames in the overlay footage.
- Small app text colour `#6b7084` fails WCAG on `#1a1d27`; the video uses `#8a8fa3` instead.
- The upload file name is the stand-in `ecography_S1.avi`. No patient data appears on screen.
- Small UI chrome (topbar, field labels, helper text) is marked `data-layout-ignore` as texture. The hero text (captions, numbers, titles, job card) stays under the readability and contrast audit.
