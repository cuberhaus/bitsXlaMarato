# Aorta Viewer demo video

`brag.mp4` (21.3 s, 1920x1080, 30 fps) is the demo linked from the root
[README](../README.md). `composition/` is the [Hyperframes](https://github.com/heygen-com/hyperframes)
project it was rendered from, so it can be re-rendered at any resolution.

## Re-render

Needs Node (with `npx`) and ffmpeg. Hyperframes is pinned in `composition/package.json`.

```bash
cd brag-output/composition

npx hyperframes@0.9.12 check                                   # validate
npx hyperframes@0.9.12 preview                                 # live preview

# 1080p
npx hyperframes@0.9.12 render --quality delivery --output ../brag.mp4

# 4K (same composition, Chrome renders at 2x device pixel ratio)
npx hyperframes@0.9.12 render --quality delivery --resolution 4k --output ../brag-4k.mp4
```

The ultrasound footage is 1920x1080, so a 4K render upscales it. Text, UI and
the 3D meshes render natively at 4K.

`brag.jpg` is the poster. To bake it as frame 0 of a fresh render:

```bash
ffmpeg -y -i brag-4k.mp4 -i brag.jpg \
  -filter_complex "[1:v]scale=3840:2160[p];[0:v][p]overlay=0:0:enable='eq(n,0)'[v]" \
  -map "[v]" -map "0:a?" -c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p \
  -c:a copy -movflags +faststart brag-4k.poster.mp4
```

## What is in here

| Path | What |
| --- | --- |
| `composition/index.html` | Root timeline, audio and scene hosts |
| `composition/compositions/` | Four scenes: `hook`, `upload`, `measure`, `mesh` |
| `composition/assets/footage/` | Real ultrasound frames with the mask overlay, plus the frame-59 mask |
| `composition/assets/measure59.json` | Diameter results for frame 59, from `web/backend/services/diameter.py` |
| `composition/assets/mesh/mesh-data.js` | Original and improved aorta meshes, from the real masks |
| `brag-plan.md`, `composition-brief.md` | Creative plan and the handoff brief |
| `share-copy.txt` | Caption for posting |

## Credits and licenses

- Music: Sascha Ende, [ende.app](https://ende.app/en), "Happy Beats / Business
  Moves Vol. 12" (CC BY 4.0). Not covered by this repo's MIT license; see
  `composition/assets/music/README-music-license.md`.
- Sound effects: [Kenney](https://kenney.nl) (public domain).
- Three.js (MIT) and GSAP are vendored under `composition/assets/vendor/`.
  GSAP is under its [standard license](https://gsap.com/standard-license/).
