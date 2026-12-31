# Resume Builder

A free, browser-based resume editor by [PixelForge Studio](https://pixelforgestudio.space/). [Open the live app](https://abdulsami026-crypto.github.io/resume-builder-web/app/).

## Features
- 25 unlocked templates, accent colors and optional photos
- Multiple resumes with local autosave, duplicate and backup/import
- A4 browser Print / Save as PDF; use Minimal, Slate or Mono for simpler ATS reading
- Offline caching after first visit in compatible browsers
- No accounts, payment system or resume uploads

## Development
Serve this repository over HTTP: `python -m http.server 8000`; then visit `http://localhost:8000/`. The editor is in `app/index.html`. No build step or external dependencies.

## PDF tips
Choose Save as PDF, A4, and disable browser headers/footers. Enable background graphics for colored templates. Review multi-page output before applying.

## Privacy
Resume drafts and photos stay in the browser's local storage. Backup files contain personal data; handle them carefully. Clearing browser data removes drafts.

## License
MIT applies to original website code. The previous Android binary is not maintained and remains a legacy paid-restriction build; Android users should use the free web app.
