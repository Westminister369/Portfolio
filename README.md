Professional record of three years of global AI and Product work.

# Bhupender Singh — AI Solutions & Product

Personal portfolio of Bhupender Singh, AI Solutions Consultant at VECTRA International.

**Live site:** https://westminister369.github.io/Portfolio/

The site follows the December 2026 resume: product design, solution strategy, business analysis and AI quality, across remote teams in the US, UK, EU and Asia.

## What's on the page

A single page with an anchor nav:

| Section | What it holds |
|---|---|
| Hero | Headline, current role, CV download, portrait with the role card |
| Impact | Six measured outcomes, one per resume impact area |
| About | The path from LLM evaluation to product design |
| Experience | Roles in resume order, as accordion cards |
| Work | The current product work, the Figmenta presentation, three project archives and published writing |
| Case studies | Ten case studies that open in a pop-up |
| Projects | Independent projects: task manager, finance app, knowledge system |
| Toolkit | Six core-skill tiles and a filterable toolbox |
| Contact | Email, LinkedIn, location and availability |

## How it's built

Plain HTML, CSS and JavaScript modules. There's no framework, no build step and no dependencies to install.

```
index.html              All page content, including the case-study pop-ups (<template> tags at the end)
assets/css/style.css    Every style: design tokens at the top, then one block per section
assets/js/main.js       Nav, scroll reveals, count-up numbers, accordion, pop-ups, cursor effects
assets/js/hero-logos.js The floating tool logos in the hero
assets/js/tools.js      The tool list: feeds the hero, the marquee and the toolbox
assets/js/icons.js      Brand glyphs from Simple Icons (CC0)
assets/img/             Portrait, logos, slides and project screenshots
```

## Run it locally

ES modules don't load from `file://`, so serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Editing content

- **Text, roles, cases:** edit `index.html`. Each section starts with a comment banner such as `<!-- ─── Impact ─── -->`.
- **Impact numbers:** write the final value in the HTML. The script counts up from zero only when motion is allowed, so crawlers, link previews and readers without JavaScript always see the real number. Keep the hidden `sr-only` copy of the value in step.
- **A new case study:** add a card in the Case studies section with `data-modal="csN"`, and a matching `<template id="tpl-csN">` at the end of the file.
- **Tools:** add or remove entries in `assets/js/tools.js`. Use `slug` for an icon from `icons.js`, `img` for a logo file, or `mono` for a lettered tile.
- **CV link:** two places, the hero button and the footer.
- **Project screenshots:** each project card is a button with `data-modal="projN"`, and its popup lives in `<template id="tpl-projN">`. The card uses a 960px thumbnail; the popup uses the `-full` 1600px image in `assets/img/projects/`.

## Design rules

The look is deliberate. Changes should keep it:

- Warm off-white background `--bg #f7f6f3`, white paper cards, soft layered shadows, grain texture, large radii.
- Comfortaa for UI and body text. Caveat for the handwritten accents.
- Champagne accent `--accent #b9a27c`, used sparingly and only for large Caveat words or decoration.
- Small text uses `--muted-text #6f6b64` (4.9:1 contrast). `--muted` and `--faint` are for large or decorative text only.
- Every animation has a reduced-motion fallback, and content stays visible without JavaScript.

## Content rules

- Every number, title and date matches the resume. If they disagree, the resume wins.
- No client names for VECTRA work. The current product is under NDA, so it is shown as text only, without screens.
- Personal screenshots are redacted: no collaborator names, no income or balance figures.

## Deployment

Pushing to `main` publishes the site to GitHub Pages through `.github/workflows/static.yml`.

CSS and JavaScript are loaded with a version tag such as `style.css?v=20261219`, so browsers don't keep serving an old copy. After changing any CSS or JS file, update the tag to the current date in every place it appears: the stylesheet and script tags in `index.html`, and the `import` lines in `main.js`, `hero-logos.js` and `tools.js`.

## Credits

Brand icons from [Simple Icons](https://simpleicons.org) (CC0). Trademarks belong to their owners.
