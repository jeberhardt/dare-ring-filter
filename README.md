# DARE photo filter (prototype)

A browser-based photo filter that places the hand-drawn letters **D A / R E** around the person in a photo or live camera view. D and A sit beside the head (optionally behind the person), R and E beside the body. Five campaign colours.

## Versions

- **Current (V2):** https://jeberhardt.github.io/dare-ring-filter/ (static letters locked to the subject)
- **V1:** https://jeberhardt.github.io/dare-ring-filter/v1/ (spinning ring, frozen; git tag `v1`)

Each previous version lives in its own folder so it stays viewable.

- Runs entirely in the browser. Photos are never uploaded.
- Person detection: [MediaPipe Selfie Segmentation](https://www.npmjs.com/package/@mediapipe/selfie_segmentation) (WebAssembly)
- Letters: cut from the campaign artwork in `assets/letters/` into `letters/*.png` and tinted in the browser
- Plain HTML, CSS and JavaScript with no build step.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

This is a static site served by GitHub Pages from the `main` branch root.
