# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The static business site for Upper Echeleon (Julian De Leon's consulting practice: software engineering, fractional CTO, management assistance, and software/product strategy), served at `upperecheleon.com`.

It is plain hand-written HTML and CSS: one page (`index.html`) and one stylesheet (`styles.css`). There is no build step, package manager, framework, JavaScript, linter, or test suite. Keep it that way unless asked to add tooling.

## Deployment

- GitHub Pages publishes the root of `main` directly (legacy build, no Actions workflow). A merge to `main` is a deploy.
- `CNAME` holds the custom domain `upperecheleon.com`. Don't remove or rename it, or the domain mapping breaks.
- "Enforce HTTPS" is currently off in the Pages settings, so `upper-echeleon.github.io` redirects to `http://upperecheleon.com`.
- Pages serves files with `Cache-Control: max-age=600`. When you change `styles.css`, bump the `?v=` query on its `<link>` in `index.html` in the same PR. Otherwise returning visitors get new HTML with stale CSS for up to 10 minutes, which breaks the layout.
- Changes go through PRs (see the git history). DNS records were deliberately removed from the README, so don't add them back.

## Local preview

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

Opening `index.html` directly in a browser also works, because the stylesheet is linked with a relative path.

## Structure and conventions

- `index.html` has three sections inside `main.page-shell`: `.intro` (title, lede, and a profile card), `.services` (a 4-card `.service-grid`), and `.contact` (mailto and LinkedIn links). Each section is labelled with `aria-labelledby` pointing at its heading id. Keep that pattern when adding sections.
- `styles.css` defines all colors as custom properties on `:root` (`--ink`, `--muted`, `--line`, `--paper`, `--panel`, `--accent`, `--accent-dark`, `--warm`). Use these tokens and don't hardcode new colors. Only a light scheme exists (`color-scheme: light`).
- Responsive breakpoints are `@media (max-width: 860px)` and `(max-width: 560px)` at the bottom of `styles.css`. Check layout changes at both widths.
- The profile card headshot is `images/headshot.jpg`, a 720×720 web copy. `JD_Headshot.jpg` in the repo root is the 2880px camera original, so don't reference it from the page.
- The brand spelling is "Echeleon" (not "Echelon") everywhere, including the domain and email (`julian@upperecheleon.com`).
