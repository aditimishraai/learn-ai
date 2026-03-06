# AGENTS.md

Guidance for coding agents working in this repository.

## Repository overview

- Project type: static educational website (HTML/CSS/JavaScript).
- Main feature: AI tutorial pages with an interactive chat widget powered by a local Ollama endpoint.
- No build pipeline is required for normal development.

## Key paths

- HTML pages (root):
  - `index.html`
  - `data-sources.html`
  - `data-engineering.html`
  - `ai-components.html`
  - `ai-applications.html`
  - `architecture-flow.html`
  - `architecture.html` (legacy/alternate architecture page)
- JavaScript:
  - `assets/js/chat.js` (chat widget + Ollama API calls)
  - `assets/js/main.js` (general site behaviors)
  - `assets/js/architecture.js` (interactive architecture details)
- CSS:
  - `assets/css/global.css`
  - `assets/css/styles.css`
  - `assets/css/responsive.css`
- Docs:
  - `readme.md`
  - `docs/DEVELOPMENT.md`
  - `docs/INSTALLATION.md`

## Run and verify locally

1. Start a static file server from repo root:
   - `python -m http.server 8000`
   - or `npx http-server`
2. Open `http://localhost:8000`.
3. If validating chat behavior, ensure Ollama is running with Qwen3:
   - `ollama run qwen3:1.7b`
4. Chat endpoint expected by code:
   - `http://localhost:11434/api/generate`

## Change guidelines

- Keep this as a static site; avoid introducing unnecessary frameworks or heavy tooling.
- Preserve relative links between pages and keep navigation consistent across all HTML pages.
- Prefer small, focused edits and keep naming/style consistent with existing code.
- Use ASCII unless a file already relies on non-ASCII characters.
- When editing chat behavior in `assets/js/chat.js`, keep request/response handling resilient to endpoint failures.

## Validation checklist (before finishing)

- Serve the site locally without errors.
- Confirm edited pages render and navigation links still work.
- If chat-related code changed:
  - verify message send flow still works,
  - verify graceful error handling when Ollama is unavailable.
- Check browser console for obvious runtime errors on touched pages.

## Notes on tests

- There is currently no formal automated test suite in this repository.
- Validation is primarily manual via local static serving and in-browser checks.
