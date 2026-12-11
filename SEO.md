# Getting the site found (Google, Bing and others)

## Already built in
- Each page has its own title, description and canonical URL, plus Open Graph tags for link previews (LinkedIn, Teams, Slack).
- schema.org data on the home page: Person (with "Varga Bálint" / "Bálint Varga" as alternate names, KIT, Széchenyi István University, awards and links to Scholar, LinkedIn, ResearchGate, Scopus and KIT), WebSite, and breadcrumbs on subpages.
- `sitemap.xml` and `robots.txt`.
- IndexNow: after each deploy, GitHub Actions tells Bing, Yandex, Seznam, Naver and others that pages changed (key file `2e412e7338104b72f25dec8b6ade2577.txt`, which must stay in the repo).
- Fast and lightweight: no external fonts or scripts.

## To do once after the first deploy
1. **Google Search Console** (https://search.google.com/search-console): Add property → URL prefix → `https://vargabalint-shared-control.github.io/` → HTML tag. Paste the tag into `index.html` where the comment "Search engine verification" is, push, then click Verify. Then go to Sitemaps → `sitemap.xml` → Submit, and URL inspection → homepage → Request indexing.
2. **Bing Webmaster Tools** (https://www.bing.com/webmasters): sign in and choose "Import from Google Search Console". This also covers DuckDuckGo, Ecosia and Yahoo, which use Bing's index.
3. **Links to the site** (the biggest ranking factor): add the URL to Google Scholar (Homepage), LinkedIn (Website), ORCID, ResearchGate, the KIT IRS profile, the SZE staff page, IEEE SMC TC pages and your email signature.
4. **Old Google Sites page**: replace its content with a link to the new site.

## When you update the site
Change `TODAY` and the `<lastmod>` dates in `sitemap.xml`. IndexNow pings automatically on every push.
