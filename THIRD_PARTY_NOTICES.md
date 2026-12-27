# Third-party notices

Colorful for WAV bundles the following third-party components. They are not
covered by this repository's MIT license.

## libraw-wasm 1.6.0

- Files: `assets/libraw-worker.js`, `assets/libraw.wasm`
- Project: https://github.com/ybouane/LibRaw-Wasm
- npm package: `libraw-wasm@1.6.0`
- License: ISC (as declared in the package's `package.json`)

Local modifications to the bundled worker/binary, also documented in the
header comment of `assets/libraw-worker.js`:

- `import.meta.url` patched to `self.location.href` so it can run as a classic worker.
- Structured `{error, fatal}` replies and self-close on WASM abort, so the page can restart the decoder.
- Initial WASM heap reduced from 256 MB to 80 MB for Safari/WKWebView batch memory pressure; the imported memory minimum in `libraw.wasm` is patched from 4096 to 1280 pages to match. The heap still grows on demand.
- Pthread worker URL corrected to the worker file's own name.
- The two Emscripten dynamic-execution sites (embind invoker factory and emval methodCaller, originally built with `new Function`) replaced with closure equivalents, as a `DYNAMIC_EXECUTION=0` build generates, so the decoder runs under a Content-Security-Policy without `'unsafe-eval'`.

## LibRaw

- Bundled inside `assets/libraw.wasm` via libraw-wasm.
- Project: https://www.libraw.org/
- License: GNU Lesser General Public License v2.1 **or** Common Development and Distribution License v1.0 (dual-licensed; choose either).

If you redistribute this app, keep this notice and comply with the LibRaw
license you choose. In particular, under LGPL-2.1, recipients must be able
to replace/relink the LibRaw component; the worker and WASM are kept as
separate files in `assets/` for that reason.

## Emscripten runtime code

- The generated JS glue inside `assets/libraw-worker.js` includes Emscripten
  runtime code.
- Project: https://emscripten.org/
- License: MIT / University of Illinois Open Source License (as applicable to the generated runtime).

## Placeholder assets authored for this repository

- `assets/sample-stage-light.jpg` — synthetic gradient/beam placeholder generated for this repo; no photograph, no people.
- `assets/watermark-placeholder.png` — neutral palette watermark placeholder generated for this repo.
- `assets/icon.png` — palette app icon.

These replace a personal sample photo and personal watermark that are not
distributed with this repository.
