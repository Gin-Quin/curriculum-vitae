# AGENTS.md

## Project

- Static HTML/CSS CV optimized for A4 print-to-PDF; there is no `package.json`, build step, lint, test, or CI config.
- `index.html` is the only page and contains the CV content inline.
- `components/*.css` files are loaded one-by-one from `index.html`; new component styles are not auto-discovered.
- `assets/me.jpg` is the profile photo used by the sidebar.

## Print Layout

The CSS uses a print-scaled `rem` system for A4 sizing:

```css
html { font-size: 0.35mm; } /* 1rem == 0.35mm */
.cv { width: 600rem; }      /* 600 * 0.35mm == 210mm */
```

- Keep print/layout measurements in `rem`; converting them to `px` or `em` changes the printed dimensions.
- `@page` is set in `components/base.css`; verify changes with A4 print preview, not just the screen view.

## Editing CSS

- If adding `components/<new>.css`, add its `<link rel="stylesheet" href="./components/<new>.css" />` in `index.html` `<head>`.
- Prefer matching the existing tab indentation and component-per-file CSS organization.

## Verification

- Use Biome to lint and format changed HTML/CSS files when available.
- Run the local dev server with `bun ./index.html`.
- Open `index.html` directly in a browser for local preview.
- For PDF-sensitive changes, use browser print preview with A4 and no margins.
