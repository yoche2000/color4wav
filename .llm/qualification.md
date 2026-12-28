---
name: colorful4wav-functional-testing
description: Pre-release functional qualification for Colorful for WAV / Colorful4WAV. Run before sending/syncing each version, or when asked to test/qualify the app. Covers import batches/interoperability, RAW/JPEG, crop, presets/filters stacking, fine tune, camera profile, denoise, watermark, batch/filmstrip, Review & render, export/ZIP/download, autosave/project, languages, intro/credits, responsive layout, and regression checks.
---

# Colorful4WAV Functional Testing

## Purpose
Qualify a build before it is sent out / hosted Sync updates is tapped. Anyone (agent or human) following this skill should get comparable results. Do not claim “fixed/works” from code inspection alone; exercise the real UI and verify outputs.

App: Colorful for WAV, slug `colorful-for-wav`
Hosted: https://muse.ai/s/colorful-for-wav-xor6xxjuuxxxwbm/iAd0NBFuwIXsYhjI5IWikfI65zwl4yMIlqJvMQGW7H8
Note: hosted link lags builds until Yo-Che taps Sync updates. Test the artifact build first; after sync, smoke-test hosted.

## Test data
Preferred real batch: `~/workspace/color4wav-test-samples/candidate/` — 34 files, 13 Canon CR3 + 21 JPG, Canon EOS R6 Mark II, ISO 2500–10000.
Useful subsets:
- Smoke: sample image only, then 3 files (1 JPG landscape `5Y1A0376.JPG`, 1 JPG portrait, 1 CR3 `5Y1A0685.CR3`)
- Mixed batch: 10 files (JPG+CR3, portrait+landscape)
- Full batch: all 34
- Edge: duplicate filenames, same photo imported twice, truncated/corrupt RAW/JPG, non-image file, very large batch if available, PNG/WebP/HEIC if supported/unsupported messaging
- Other RAW brands in `~/workspace/color4wav-test-samples/raw-vendors/` (see its README for source/license): Sony ARW, Nikon NEF, Fujifilm RAF, Canon CR2, DNG, Panasonic RW2, OM ORF, Leica/Pentax where available. Every format the app claims to support must have a sample in the qualification set; record which were actually tested, do not generalize. Missing format = qualification gap to report, not silently skip.

## Environments
Run at minimum:
1. Desktop Chromium/Chrome, wide window (~1440×900 or larger)
2. Desktop narrow / half-screen window (~900×800 and ~700×800) — arrangement must adapt, no overlap/clipping, panels reachable
3. Tablet width (~820×1180 portrait and landscape if possible)
4. Phone width (~390×844) or real iPhone/Android, portrait; landscape phone if possible
5. Hosted link after Sync (smoke + download)
Resize live across breakpoints with photos loaded: layout rearranges without losing state, preview slot/filmstrip/render bar stay reachable, no horizontal page overflow, internal rows (filmstrip, preset/filter cards, Review thumbnails) scroll internally.
When possible: Mac Safari/WKWebView (CR3 memory), iOS Safari (download/share), Android Chrome.
Record browser, OS, viewport, build/time, hosted vs artifact.

## Pass/fail rules
- Blocker: import failure, crash, lost edits, wrong export contents, download never lands, watermark wrong/missing, crop applied wrong, batch action hits wrong photos.
- Major: control unusable/unreachable, scroll traps, layout moves/overlaps, stack resets values, section auto-collapses/advances.
- Minor: copy/translation awkward, spacing, icon alignment.
Report: tested / passed / failed / not tested, with evidence (counts, dimensions, file sizes, unzip listing, screenshots). Never inflate headless results into “works on Yo-Che's Chrome/phone”.

## Checklist

### 1. First load / intro / branding
- [ ] Loads with sample `5Y1A0376`, palette icon, title Colorful for WAV
- [ ] First-visit tutorial slides localized, locator arrows/diagrams, Skip/Back/Next/Start, dots, swipe/keys, don't-show-again, header ⓘ reopens
- [ ] Credits: Colorful4WAV for/by WAV, PM alopexlagopus626 Threads link, italic quoted tagline link, Thank You popover (objekts, COSMO yoche2000, Copy)
- [ ] Language auto-detect (zh-TW/HK→繁中, zh-CN→简中, ko, ja, else English); manual switch EN/繁中/简中/한국어/日本語 preserves photos/settings; no untranslated long strings

### 2. Import / interoperability (multiple batches)
- [ ] Add Photos and Add Files separately; drag-drop; paste
- [ ] Batch A smoke 3, Batch B mixed 10, Batch C full 34 — import in successive batches into same session; counts, order, thumbnails correct; no duplicates lost/merged wrongly
- [ ] CR3 full RAW decode (not embedded JPEG fallback) incl. previously failing 1284/1692/2178/2190/2288/2516; JPG EXIF retained for Info
- [ ] Portrait + landscape mixed; preview contain-fits fixed slot, black margins, UI does not move switching orientation
- [ ] Corrupt/truncated/non-image files: clear per-file error, rest of batch survives, Retry works
- [ ] High-ISO RAW chip offers batch Auto denoise; dismissing does nothing
- [ ] Reload mid-session: autosave restores order/selection/flags/crops/settings/watermark; project export/import round-trips; Clear session warns

### 3. Filmstrip / batch selection
- [ ] Filmstrip left of preview only (no placement toggle), ends flush with preview bottom, reorder only via grip/long-press, drag does not block scroll
- [ ] Filmstrip scrollability with 10+ and 34 photos at every window size: mouse wheel, trackpad two-finger, touch swipe, scrollbar/drag; scroll position survives selecting/editing; active thumbnail scrolls into view; small scroll movements are not snapped back
- [ ] Thumbnail controls no overlap: check top-left, grip top-right, × bottom-right, badges clear
- [ ] Select all / Select none between strip and import buttons, margin between pairs; scope chip counts correct
- [ ] Delete confirmation, Undo, Recently removed restore with settings/position
- [ ] Duplicate / Duplicate & crop / Fresh copy: independent crop/settings/watermark/flag/export names
- [ ] Burst grouping, compare, keep-best; Pick adds to batch, Reject removes; P/X/U keys

### 4. Crop & rotate
- [ ] Orientation autodetects portrait→Vertical, landscape→Horizontal; manual override remembered per photo/version, reload
- [ ] Aspect Ratio label separate from orientation; dropdown fit-content; Original, 2:3/3:2, 3:4/4:3, 4:5/5:4, 1:1, 16:9/16:10, 9:16/10:16, Custom popup
- [ ] Apply crop stays in Crop (crop-all workflow), Edit/Reset/Discard, dimensions shown; adjustments after crop use cropped preview; Crop-all queue Apply&next/Skip/Stop
- [ ] Rotate + Straighten one row; no Next buttons, sections never auto-collapse/open/advance

### 5. Presets / filters / fine tune
- [ ] Square cards horizontal scroll row with descriptions; Auto correct leftmost preset
- [ ] Stack multiple presets and filters, each own intensity; adding one preserves previous values/order (regression: Auto 66 + Cool 42, add third, values unchanged); remove/clear/reorder stack
- [ ] Presets/filters apply to batch-selected when 2+, else active only; scope chip honest
- [ ] Filters on top of Basic in Fine tune; Basic collapsible (brightness/contrast/exposure/highlights/shadows/saturation/temp/tint), HSL/color fine-tune, resets work
- [ ] Before/after compare in editor; 100% zoom pan, Fit returns

### 6. Camera profile / denoise
- [ ] Camera profile selectable, Auto detect default; CR3 detects Canon R6 Mark II; manual override per model/batch; None/Generic; JPEG badge honest
- [ ] Auto denoise by model+ISO (CR3 ISO10000 stronger than ISO2500; JPG gentler); batch Auto; slider override remembered, Forget tweak
- [ ] Denoise sliders luminance/chroma/detail/sharpening at 100% preview; no waxy/plastic at Auto, grain not amplified

### 7. Watermark
- [ ] Imported photos: no watermark by default, clean-only export until user imports own image; sample example only
- [ ] One Preview toggle only in section (no export knob, no duplicate header pill); preview off hides while editing, export choice only in Review
- [ ] Import image, anchor 3×3 popup, drag/resize/rotate direct, snap guides, size % of cropped width, S/M/L, Advanced tuning closed by default, left-aligned section
- [ ] Shared-first placement, per-photo exception, cross-aspect consistency; preview vs Review vs export placement/size match (pixel-check one portrait + one landscape)

### 8. Info
- [ ] EXIF: camera/lens/focal/35mm/aperture/shutter/ISO/date/dimensions/size; missing = 無資料/No data; GPS presence only, no coordinates
- [ ] Responsive 2 columns wide panel, 1 column narrow; long values wrap, no overflow; Copy details

### 9. Review & render
- [ ] One desktop page, no page scroll; before/after split + side-by-side + hold compare, prev/next, Pick advances, progress counts
- [ ] Batch thumbnails one row horizontally scrollable (wheel/drag/scrollbar/trackpad/touch), S/M/L sizes, Edited/Original, filters All/Picks/Burst best/Hide rejects, card Pick/Reject/Batch/Edit/JPEG
- [ ] Right sidebar: scope Current/Batch/Picks/Burst/All with counts, export format Fansite3000/Q88 Social2048/Q85 ArchiveFull/Q95, long edge, JPEG quality, color space, checkboxes Exclude rejects / Include watermarked / Smaller ZIP in one row, filename prefix, checklist, pinned Render pair only (no redundant Save/Download buttons)
- [ ] Watermark checkbox default on only when watermark imported; disabled/off clean-only otherwise
- [ ] Return to editor preserves card/scroll/settings; Review round-trip

### 10. Export / download (verify files, not banners) — GUARDED, BLOCKING
Export is a guarded release function (Yo-Che, Dec 26 2026). Any export/download/render code change, or any dogfooder download report, requires ALL of §10 re-run 3× in Chromium + Firefox smoke + WebKit if available, framed AND top-level, ZIP AND single-photo, before Sync. A banner, progress bar, or blob URL is never evidence — only a landed file + unzip/per-photo open counts. Fail any item = blocker, no Sync.
- [ ] Single-photo rendering + download: Current photo scope renders 1, per-photo one-by-one list opens each JPEG in new tab to save, dimensions/crop/watermark correct
- [ ] ZIP rendering + download: Batch/Picks/All scopes, clean+watermarked counts, chunked and unchunked
- [ ] Render progress %, ETA, MB, cancel; honest download copy (never claim auto-download unless file lands)
- [ ] Small ZIP lands in Downloads, unzip: count, names/prefix, clean/ + watermarked/ folders, dimensions, quality, crop, watermark present/absent correctly
- [ ] Full 34 Fansite batch and chunked ZIPs (≤10/~50MB): all chunks land, union complete, no missing/duplicate
- [ ] Archive full-size large ZIP (~174MB class) on real Chrome/hosted when possible; Save to Photos/share sheet on phone; save-picker/open-tab fallbacks
- [ ] EXIF/GPS stripping per settings; sRGB/P3 tagging; filename prefix blank = original
- [ ] REGRESSION (dogfooder sodapunch, Dec 26 2026): hosted sandboxed-frame ZIP download — ZIP failed while single-photo new-tab worked. In a sandboxed iframe (no allow-downloads), render banner must offer Save ZIP file-picker that opens, per-photo one-by-one downloads, and chunked ZIP default when >5 photos; top-level (unsandboxed) ZIP download must land + unzip correctly. Never rely solely on blob anchor download in framed context.

### 11. Layout / regression sweep
- [ ] Desktop fixed page, panels scroll internally, render bar visible, filename top tile, bottom meta format+dimensions only, Options/選項 label, buttons left/text right rows pinned bottom
- [ ] Info knobs only non-obvious ones, one short sentence; no lengthy popovers
- [ ] Mobile/tablet/narrow-desktop arrangements: no horizontal page overflow (preset/filter/thumbnail rows scroll internally by design), dock above render bar, touch targets usable, Review sidebar stacks reachable, Info 1→2 columns by panel width
- [ ] Live resize wide→narrow→phone→wide with batch loaded: no state loss, no stuck scroll traps, controls never overlap preview/filmstrip
- [ ] Console errors none; audit advisories explained, not ignored

## Release gate
Qualification is BLOCKING: no hosted Sync / release until qualification passes (Yo-Che, Dec 25, 2026). Fail = fix, re-qualify, then sync.
Before sending a version out:
1. Smoke (sample+3) desktop + phone
2. Mixed 10 import, crop 2, stack presets/filters, watermark import, Review, render ZIP, unzip verify
3. Full 34 import + Fansite render/chunks when export/import/RAW code changed
4. Hosted Sync, then hosted smoke + one real download
5. Report blockers/majors/minors + not-tested areas plainly

## Living checklist rule
This skill grows with the app. Every new/changed functionality, arrangement change, supported format, or bug fix adds/updates a qualification item in the same change — feature is not done until its test item exists. Dogfooder-reported bugs become regression items. Remove items only when the functionality is removed.

## Report template
Build/time, environment, test batches used, checklist results by section, failures with repro steps, export evidence (counts/sizes/dimensions), not tested, verdict: ship / ship with known issues / do not ship.
- [ ] Browser interoperability matrix per release: Chromium 3× stability runs (same checklist, record timing variance/flake), Firefox smoke (load/import JPG+CR3/crop/Review/ZIP download; note showSaveFilePicker/share usually undefined → Download path), WebKit smoke if engine launches (record not-available + missing deps honestly, never claim Safari from headless WebKit, never claim real Chrome from headless Chromium). Real Safari/Mac WKWebView + real Chrome/phone remain post-Sync checks.

## Regression: watermark drag vs Hold to compare (2026-12-27)
- Dragging/resizing/rotating watermark must NOT trigger Hold to compare; watermark stays visible throughout drag. Hold to compare only on preview area outside watermark handles / its button. Test every release.

## Regression: example assets (2026-12-27)
- Example sample is SooMin `sample-5Y1A0376.jpg` (2400×1600) + squirrel 요치♡ example watermark visible/draggable on sample; imported photos still start with no watermark.

## Regression: freeform crop (2026-12-27)
- Aspect Ratio includes Freeform: drag on photo to draw arbitrary crop rect (no ratio lock), move rect by dragging inside, resize via edge and corner handles independently, dimensions readout updates, Apply crop uses exact freeform dimensions in preview/Review/export (single + ZIP), Reset/Discard restores, switching to a fixed ratio re-locks. Freeform drag must not trigger Hold to compare or watermark drag. Test every release.
- Freeform export matrix (Yo-Che, 2026-12-27): draw several different freeform crops (wide, tall, square-ish, small/off-center), render/export EACH (single JPEG and ZIP), and verify exported pixel dimensions exactly match the applied crop dimensions readout. Any mismatch = blocker.
