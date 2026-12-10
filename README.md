# TechFlow — Responsive Business Landing Page

A static website for a fictional technology company, built with HTML, CSS and vanilla JavaScript. The project explores responsive layout, navigation and client-side interactions without a frontend framework.

## Engineering highlights

- Mobile navigation and smooth scrolling.
- Flexbox and Grid layouts, service cards and animated counters.
- Client-side contact form interaction and simulated submission.
- No framework dependencies or backend setup.

## Architecture

```mermaid
flowchart LR
  A[index.html] --> B[style.css: layout and visuals]
  A --> C[script.js: navigation and interactions]
  C --> D[Contact form demo]
```

## Run locally

```bash
git clone https://github.com/rohitraj-tech/Landing-page.git
cd Landing-page
```

Open `index.html` in a modern browser.

## Project structure

| File | Responsibility |
|---|---|
| index.html | Content and page structure |
| style.css | Layout, responsive rules and visual design |
| script.js | Navigation, animations and form interaction |

## Scope and validation

The company, contact information and counters are illustrative. The contact form does not send messages to a server. Performance and accessibility have not been independently measured. See [quality and release checklist](docs/QUALITY.md).

## Credits

Images from [Unsplash](https://unsplash.com). Project maintained by Rohit Raj.

## Browser previews

Desktop (1440 × 900) and mobile (390 × 844) screenshots were captured with Chromium in [this passing GitHub Actions run](https://github.com/rohitraj-tech/Landing-page/actions/runs/48474670585). Download the `browser-previews` artifact from the run while it is retained (30 days). These are actual browser captures, not mockups. Screenshot generation is not a complete UI or accessibility test.

For newer captures, see [Browser preview workflow](https://github.com/rohitraj-tech/Landing-page/actions/workflows/browser-preview.yml).
