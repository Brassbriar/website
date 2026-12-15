# Website

The built static website. Every push to `main` publishes it with GitHub Pages through the workflow
`.github/workflows/pages.yml` (Pages source: "GitHub Actions"). `README.md`, `CLAUDE.md` and `.github/` are not published;
without an `index.html` the workflow publishes nothing.
Nothing here is edited by hand: the sources and the build script live in the private repository `website-code`;
its build output (`_site/`) replaces the content of this repository when the site is published.
