# Arbitrary — Ethical Study Overlay Bookmarklet

A polished, ethical overlay you can run via a bookmarklet. Paste JSON (array or `{ data: [...] }`) to render a study-friendly view with dark/light mode, session saving, copy/export tools, and accessibility.

This project explicitly does not bypass controls, scrape protected systems, or automate test-answering. It only operates on data you provide.

## Features
- Dark/Light mode toggle (persisted in `localStorage`)
- Draggable, resizable overlay dialog (`role=dialog`)
- Paste JSON or `{ data: [...] }` and render a clean answer view
- Copy answers, copy full key, export JSON to clipboard
- Save sessions and reopen later
- Keyboard shortcuts: `S` toggle visibility, `H` go Home
- Basic schema validation with error panel
- Import/Export `.json` files via the demo page

## Quick Start (Bookmarklet)
1. Install dependencies and build:
   ```bash
   npm install
   npm run build
   ```
2. Open `dist/bookmarklet.txt` and copy its entire content.
3. Create a new browser bookmark and paste the content into the bookmark’s URL.
4. On any page, click the bookmark to toggle the overlay.

## Development Workflow
- Source: `study-overlay.js`
- Build script: `build.js` (naive minifier that generates `dist/bookmarklet.txt`)
- Optional helper: `scripts/publish-bookmarklet.js` to produce a data URL and a local demo page.

Recommended improvement: swap the naive minifier for `esbuild` or `terser` if needed.

## JSON Structure
The overlay expects either:
- An array of question objects, or
- An object with a `data` array: `{ data: [...] }`

Each item may be shaped like:
```json
{
  "question": {
    "stimulus": "<p>Question text</p>",
    "metadata": { "sheet_reference": "Ref", "auto_mask_response": "A" },
    "validation": { "valid_response": { "value": ["A"] } },
    "options": [ { "value": "A", "label": "Answer A" }, { "value": "B", "label": "Answer B" } ]
  }
}
```
Notes:
- If there’s no `question` wrapper, the item itself is processed as the question.
- `stimulus` HTML is stripped for display.
- Answer is resolved from `validation.valid_response.value[0]` or `metadata.auto_mask_response`.

## Commands
- Build bookmarklet: `npm run build`
- After build, the bookmarklet is written to `dist/bookmarklet.txt`.

## Demo Page
Use `demo/index.html` to test the overlay without the bookmarklet.
- Open `demo/index.html` in your browser.
- Paste JSON and interact with the overlay.

## CI and Releases
- GitHub Actions: `.github/workflows/build.yml` validates the build on push and uploads `bookmarklet.txt` as an artifact.
- `.github/workflows/release.yml` attaches the bookmarklet to a release on tag.

## Accessibility
- Overlay uses `role=dialog` and keyboard shortcuts.
- Planned: focus trapping and improved ARIA labels.

## Contributing
PRs welcome. Keep the overlay ethical: do not add features that bypass controls, scrape protected systems, or target test cheating.

## License
MIT License. See `LICENSE` for details.
