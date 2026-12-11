# AGENTS.md — rules for AI agents editing ribhuhq.com

This repo is the public website of Ribhu Labs. It's plain HTML and CSS with **no build step**. Cloudflare Pages deploys every merge to `main`.

## You may
- Edit page copy, add new `.html` pages, and update `assets/style.css`.
- Add rows to the repository table in `open-source.html` when a new public repo ships.
- Open a pull request with a clear summary and a screenshot or description of what changed.

## You must not
- Push to `main` directly. Branch protection blocks it, and only the human owner merges.
- Add JavaScript, trackers, analytics, external fonts, CDNs or forms. The CSP in `_headers` will block them anyway.
- Use inline `style=""` attributes or inline `<script>` (also blocked by the CSP).
- Put personal data, secrets or internal URLs in any file.
- Make claims about customers, revenue or partnerships that aren't true.

## Conventions
- Every page repeats the same `<header class="site">` and `<footer class="site">` blocks. Keep them identical, and set `aria-current="page"` on the current link.
- Use the existing classes (`hero`, `card`, `grid`, `steps`, `badge`) before you invent new ones.
- Check accessibility: one `<h1>` per page, alt text, visible focus, and colour contrast.
- Keep it fast: no images over 200 KB. Prefer SVG.

## Preview locally
Open `index.html` in a browser, or run any static server from this folder (for example `npx serve .`).
