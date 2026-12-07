# Mirage PDF & Image Analyzer

A browser-based, local inference UI for **Cactus-Compute/Mirage**. It accepts:

- PDF files: renders each page to an image in the browser, then sends each page image to Mirage sequentially.
- Image files: sends the image directly to Mirage (resized to a maximum 2048-pixel edge).

For every page/image, the UI shows the raw structured JSON returned by Mirage and a Markdown view generated from that JSON. JSON and Markdown can be downloaded.

## Important packaging note

This ZIP contains the complete application source and an asset bootstrap script, but **does not contain the model/runtime binaries**. The build environment used to prepare this archive could not retrieve binary files from Hugging Face/GitHub. Run `download-assets.ps1` once on a Windows machine with internet access; it downloads the actual Mirage `.cact` model and required Cactus WASM/PDF.js runtime files into the expected folders. After that, the application runs locally without sending documents or images to a server, and inference does not need internet access.

The Mirage `.cact` weights are approximately 21.6 MB. The upstream Hugging Face repository also has a larger `.safetensors` checkpoint; this app uses the `.cact` runtime archive required by the Cactus WASM engine.

## Windows quick start

1. Extract the ZIP.
2. Open PowerShell in the extracted folder.
3. Run:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   .\download-assets.ps1
   ```

4. Start a local static server (browser workers and WASM should be served over localhost, not opened as `file://`):

   ```powershell
   py -m http.server 7860
   ```

5. Open <http://localhost:7860> in a recent Chrome or Edge browser.
6. Select a PDF or image and click **Analyze**.

## Folder layout after asset setup

```text
mirage-pdf-app/
├── index.html
├── worker.js
├── download-assets.ps1
├── README.md
└── assets/
    ├── models/mirage.cact
    └── vendor/
        ├── cactus/cactus.js
        ├── cactus/cactus.wasm
        └── pdfjs/pdf.min.js
        └── pdfjs/pdf.worker.min.js
```

## Notes and limitations

- PDF pages are analyzed independently; the model does not receive cross-page context.
- Mirage is a compact vision model, not a full document-layout/OCR system. Small text, dense tables, and non-Latin text may be missed. For better results, use high-resolution source PDFs.
- Each page is rendered at up to 2× scale, capped to a 2048-pixel longest edge.
- The UI requests the `scene`, `objects`, `text`, `relations`, `events`, and `reasoning` sections. Change `options.sections` in `worker.js` to tune the output.
- Everything runs in the browser. The app does not upload the selected PDF or image.

## Model and runtime attribution

- Model: [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage), Apache-2.0.
- Runtime: [Cactus-Compute/cactus](https://github.com/cactus-compute/cactus), Apache-2.0.
- Browser worker/API integration is based on the publicly documented Cactus Mirage WASM calling pattern and the [Mirage Visual reference implementation](https://github.com/Hantuhan/mirage-visual).
- PDF.js: Apache-2.0, distributed by Mozilla.

See upstream repositories for their full license texts and notices. This project does not claim ownership of the model or Cactus runtime.
