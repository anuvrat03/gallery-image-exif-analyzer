# Gallery Image EXIF Analyzer

A single-file, browser-based **EXIF Metadata Extractor** (`index.html`, 271 lines / ~9.8 KB) that reads image metadata from a selected gallery/local file and renders it in the UI with JSON clipboard export[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## Features (Observed in `index.html`)

- **Image File Selection & Validation:** Listens for file input changes, verifies `file.type.startsWith('image/')`, and alerts if a non-image file is chosen[span_6](start_span)[span_6](end_span).
- **Broad Metadata Extraction:** Uses `exifr.parse(file, { exif: true, iptc: true, xmp: true, gps: true, mergeOutput: true })` with a retry/wait fallback while `exifr` loads[span_7](start_span)[span_7](end_span).
- **Table Rendering:** Renders extracted metadata into an HTML table inside a display container[span_8](start_span)[span_8](end_span).
- **Status & Error Feedback:** Updates a status banner and error display for library load failures, missing metadata, extraction counts, and runtime errors[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).
- **Copy JSON to Clipboard:** Serializes `currentMetadata` (preserving objects containing `byteLength`), writes it via `navigator.clipboard.writeText`, reports the copied field count, and disables/clears copy state on errors[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).

## Project Structure

- `index.html` — Self-contained markup, styles, and client-side extraction/copy logic[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

## Usage

1. Open `index.html` in a web browser (or serve the repository over a local static server).
2. Select an image file from your device/gallery[span_16](start_span)[span_16](end_span).
3. Review the extracted metadata table and status message[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
4. Click the copy button to copy the metadata JSON to your clipboard (when metadata is present)[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span).

## Notes & Limitations

- **Unverified sections:** Lines `28–196` of `index.html` were outside the attached screenshots, so exact CDN script URLs, button labels, and styling details from that range are not documented here[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span).
- **Client-side dependency:** Metadata parsing depends on the `exifr` global being available in the browser[span_24](start_span)[span_24](end_span).
