# Changelog

## Unreleased

- Use Codex desktop typography on Windows and preserve the original macOS font settings.
- Load local Noto fonts for missing Windows font families. Install the CSS file and the `typora-chatgpt` resource folder together.
- Center standalone formulas, keep mixed paragraphs inline and allow wide expressions to scroll.
- Update code blocks, tables and print styles. Add light and dark previews with English and Simplified Chinese sample documents.

## Upstream history

### 1.0.3 - 2026-06-10

- Realigned table CSS with Scopy's latest WACZ root Markdown pipe-table model.
- Removed the old 4-column wide-table heuristic so all Markdown pipe tables share one column model.
- Switched table typography back to the ChatGPT body rhythm and restored the root Markdown padding model.
- Kept local horizontal scrolling for table overflow and retained optional `data-col-size` / `data-chatgpt-col-size` hooks for generated fixtures.

### 1.0.2 - 2026-05-30

- Updated the macOS demo video to use the cleaner mixed-language table from the hero preview.
- Adjusted the demo pacing so the table section stays visible longer before scrolling to code and task examples.
- Kept the sample Markdown aligned with the README showcase table.

### 1.0.1 - 2026-05-30

- Refreshed the README gallery with richer Markdown sampler screenshots.
- Added a macOS-style animated demo in GIF and MP4 formats.
- Expanded the sample document with mixed English and Chinese content, code, tasks, and responsive table cases.

### 1.0.0 - 2026-05-30

- Initial public release.
- Added `typora-chatgpt.css`.
- Added overview, detail, and responsive-table screenshots.
- Added English and Chinese README files.
