# Cutout

Remove image backgrounds in the browser. Paste with Ctrl+V, copy the result with Ctrl+C, and touch up with Erase, Restore and Magic erase.

- Runs entirely in your browser; images are never uploaded.
- **Best** (default on computers with a GPU): BEN2 by Prama LLC (MIT license), about 1 s per image, 220 MB one-time download.
- **Fast**: RMBG-1.4 by BRIA AI (non-commercial license), about 0.2 s on a GPU, and also runs on the CPU for devices without one.
- Models run with ONNX Runtime Web (WebGPU, else multi-threaded WebAssembly) and are cached after the first download.
- `coi-sw.js` is a tiny service worker that adds the cross-origin isolation headers GitHub Pages can't set, so CPU inference can use several threads.
