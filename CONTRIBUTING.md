# Contributing to Colorful for WAV

Thanks for helping improve `color4wav`! This is a small, dependency-free static web app: plain HTML/CSS/JS in `index.html`, plus a LibRaw WASM worker in `assets/`.

## Getting started

```bash
git clone https://github.com/<owner>/color4wav.git
cd color4wav
python3 -m http.server 8000
# open http://localhost:8000/
```

No build step, no package install. Please keep it that way unless there is a strong reason — the zero-build setup is a feature for fansite users who just want to open the page.

## What to work on

- Check open issues first; comment before starting large changes so work is not duplicated.
- Good first contributions: translations, preset tuning, accessibility, mobile layout fixes, documentation.
- RAW decode problems: include camera model, file extension, browser/OS, and whether the embedded-JPEG fallback appeared. Do not upload private photos; describe the file or share a file you have rights to share.

## Making changes

1. Fork the repo and create a branch from `main`.
2. Keep changes focused. The app logic lives in `index.html`; match the existing style (plain JS, no framework).
3. Do not commit personal photos, personal watermarks, or sample images you do not have rights to redistribute. The bundled example photo/watermark are the author's own, included by the author.
4. If you touch `assets/libraw-worker.js` or `assets/libraw.wasm`, document why in the PR and update `THIRD_PARTY_NOTICES.md`. The worker carries local patches (CSP-safe dynamic execution removal, 80 MB initial heap, structured errors); do not overwrite it with an unpatched upstream build without re-applying and testing those patches.
5. Test before opening a PR (see below).

## Testing checklist

Serve the folder locally and verify, on desktop and a mobile-width viewport:

- [ ] App loads with no console errors; sample photo appears
- [ ] Import a JPEG and, if possible, a RAW file (CR3/ARW/DNG); Info tab shows EXIF
- [ ] Crop apply/edit/reset; one-tap preset; fine tune; denoise 100% view; watermark drag
- [ ] Duplicate a photo and crop the copies differently
- [ ] Review & render: ZIP download lands + unzips correctly AND single-photo download works (export guard: framed/sandboxed Save-picker + per-photo fallback, chunked default for large batches; banner alone is not proof)
- [ ] Vendor RAW spot-check for formats you touch; unsupported format fails fast, never hangs
- [ ] Language switcher works and does not reset photos/settings
- [ ] No horizontal overflow on mobile

## Pull requests

- Describe what changed and how you tested it. Screenshots help for UI changes.
- Keep PRs small and single-purpose where possible.
- By contributing, you agree your contribution is licensed under the repository's MIT license.

## Code of conduct

Be kind. This project exists for fans helping fans make their concert photos look good. Harassment or discrimination is not welcome in issues, PRs, or discussions.
