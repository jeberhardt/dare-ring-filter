# DARE ring photo filter (prototype)

A browser-based photo filter that places the letters **DARE** in a ring around the person in a photo. The letters pass behind and in front of the body.

- Runs entirely in the browser. Photos are never uploaded.
- Person detection: [MediaPipe Selfie Segmentation](https://www.npmjs.com/package/@mediapipe/selfie_segmentation) (WebAssembly)
- GIF export: [gifenc](https://www.npmjs.com/package/gifenc)
- Plain HTML, CSS and JavaScript with no build step.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

This is a static site served by GitHub Pages from the `main` branch root.
