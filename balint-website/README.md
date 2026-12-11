# vargabalint-shared-control.github.io

Personal academic website of Dr.-Ing. Balint Varga (KIT, Institute of Control Systems).
Live at https://vargabalint-shared-control.github.io/

Plain static HTML/CSS with light mode by default and a dark-mode switch. No build step, no external fonts, scripts or trackers.

| File | Purpose |
|---|---|
| `index.html` | About, background, service, selected publications, contact |
| `research.html` | Research themes and application domains |
| `projects.html` | Funded projects and industry collaboration |
| `publications.html` | Full publication list |
| `teaching.html` | Courses and thesis supervision |
| `imprint.html` | Imprint and privacy notice |
| `assets/style.css` | All styling (light and dark mode) |
| `sitemap.xml`, `robots.txt`, `<key>.txt` | Search-engine indexing and IndexNow (see `SEO.md`) |
| `.github/workflows/publish.yaml` | Deploys to GitHub Pages on push to `main` |

**Updating:** edit the HTML directly. When you add a page, add it to `sitemap.xml` and update the `<lastmod>` dates.
