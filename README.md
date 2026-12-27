# Colorful for WAV (`color4wav`) — v0.9.0-rc.2

A browser-based concert-photo color corrector and fansite editor. Photos are processed locally in your browser — they are never uploaded to a server.

![Colorful for WAV palette icon](assets/icon.png)

## Features

- One-tap stage-light color presets (blue, red, purple, green, yellow, cyan, pink/magenta), cool-white face light, and auto correction
- JPEG and RAW input (DNG, Sony ARW, Canon CR2/CR3, Nikon NEF, Fujifilm RAF, OM System ORF, Panasonic RW2, Leica RWL, Pentax PEF) decoded locally with LibRaw WASM; unsupported formats fail fast with a clear message
- Crop with orientation-aware aspect ratios and custom ratios, duplicate versions for multiple crops of one photo
- Fine tune: stackable filters/presets with per-item intensity, Basic adjustments, color/HSL, selectable camera profile (Auto detect default)
- Model/ISO Auto denoise + manual sliders, 100% actual-pixel grain check
- Watermark: import your own image (imported photos start clean), Preview toggle, drag/resize/rotate, shared-first + per-photo
- Batch editing: multi-select, Auto Sync, copy/paste/sync settings, burst grouping and Pick/Reject culling
- Review & render one page: before/after, one-row scrollable batch thumbnails, export controls in sidebar, clean + watermarked ZIP (chunked for large batches), Save/Share/per-photo fallbacks for sandboxed hosted frames
- EXIF Info tab (camera/lens, focal length, aperture, shutter, ISO, and more)
- UI languages: English, 繁體中文, 简体中文, 한국어, 日本語

## Run locally

The app is static HTML/CSS/JS plus WASM. Serve the folder over HTTP (opening `index.html` via `file://` will block the worker/WASM and sample fetch in most browsers):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

Any static server works (`npx serve .`, etc.). No build step and no dependencies to install.

## Deploy

GitHub Pages is supported out of the box; see `.github/workflows/pages.yml`. The workflow publishes the repository root as a static site. RAW decoding uses a Web Worker and WASM, so the host must serve `.wasm` with the `application/wasm` MIME type (GitHub Pages does).

## Project layout

```text
index.html                        App UI, styles, and logic (single file)
assets/icon.png                   Palette app icon / favicon
assets/libraw-worker.js           Patched libraw-wasm worker (see THIRD_PARTY_NOTICES.md)
assets/libraw.wasm                LibRaw WASM binary (memory-minimum patched, see notices)
assets/sample-stage-light.jpg     Synthetic placeholder sample (no real photo)
assets/watermark-placeholder.png  Neutral default watermark placeholder
```

## Public-release asset choices

This repository intentionally does **not** include the original tripleS sample photo or the author's personal squirrel watermark. They are replaced with a synthetic stage-light sample and a neutral palette watermark placeholder so the project can be shared publicly. Users can upload their own logo watermark in the app, or replace `assets/watermark-placeholder.png` in a fork.

## Qualification / export guard

Releases are qualified before sync: multi-batch import, vendor RAW interoperability (Canon/Sony/Nikon/Fujifilm/Panasonic/OM/Leica/Pentax/DNG), window-size matrix, Chromium 3× stability + Firefox/WebKit browser matrix where available. Export/download is a guarded blocking function: any export change re-runs ZIP + single-photo rendering/download, framed and top-level, verified by landed files + unzip — never by banner alone.

## Privacy

All decoding, editing, and rendering happen on-device. The app makes no network requests with your photos. Exported JPEGs strip EXIF/GPS by default according to the export settings.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports with a sample file type, browser, and steps to reproduce are especially helpful for RAW decode issues — please do not attach private photos you do not want public; a small crop or a description of the camera/file format is usually enough.

## License

MIT for the app code in this repository — see [LICENSE](LICENSE). Third-party components (libraw-wasm / LibRaw) keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Try it

Production (GitHub Pages): https://yoche2000.github.io/color4wav/
