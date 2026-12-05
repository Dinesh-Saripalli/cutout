# Cutout

Remove image backgrounds in the browser. Paste with Ctrl+V, copy the result with Ctrl+C, and touch up with Erase / Restore brushes.

- Runs entirely in your browser; images are never uploaded.
- Uses the RMBG-1.4 model by BRIA AI (non-commercial license) via ONNX Runtime Web, on the GPU (WebGPU) when available, otherwise the CPU.
- The model (~88 MB) downloads once and is cached.
