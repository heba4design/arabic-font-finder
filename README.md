# وش هذا الخط؟ — Arabic & English font finder

Upload an image, select the words, type them, and the page compares them with hundreds of Arabic fonts and ~1,800 Latin Google Fonts (plus fonts installed with Windows/macOS) and ranks the closest. It also has a directory of Arabic fonts with source, license and price.

Live: https://heba4design.github.io/arabic-font-finder/

- `fonts/google.json`, `fonts/google-latin.json`: Google Fonts families (loaded from Google, subset to the typed text).
- `fonts/local.json` + `fonts/*.woff2`: free Arabic fonts hosted here. Sources and licenses: `fonts/SOURCES.md`, `fonts/licenses/`.
- `fonts/catalog.json`: directory of paid and other fonts (prices checked December 2026; they change).

## Text reading

Text in the image is read in the browser with PaddleOCR PP-OCRv5 recognition models (Apache 2.0), run by onnxruntime-web. Word lists for spelling correction come from FrequencyWords (CC BY-SA 4.0). Details in `ocr/README.md`.
