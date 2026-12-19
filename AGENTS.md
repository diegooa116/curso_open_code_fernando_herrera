# AGENTS.md

## Project snapshot
- Minimal static site: core files are `index.html` and `README.md` (no package manager, build, lint, test, or CI config).
- No automated verification commands; preview by opening `index.html` directly in a browser.

## Repo-specific notes
- Treat `index.html` as the source of truth for current behavior. `README.md` mentions Tailwind/CSS/JS, but the page is currently plain HTML with inline styling and no Tailwind/JS setup.
- Keep the single-file, no-toolchain structure unless the user explicitly asks to introduce tooling.
