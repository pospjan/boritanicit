# boritanicit.cz: static archive

- **Source:** https://boritanicit.cz/ (redirects to https://www.boritanicit.cz/), WordPress, Twenty Twelve theme
- **Captured:** 2026-09-26
- **Why:** the live WordPress install is compromised. Every page carried an injected, obfuscated
  `<script data-sc="2906ed-cf066b">` at the end of `<body>`. This archive contains no JavaScript
  and makes no requests to the live site.

## Scope

The homepage and every page in the main menu (4 items, no submenus). The site has **no blog
posts**: the RSS feed is empty, `?post_type=post` and the only category return "Nenalezeno". So there is no
`clanky/` directory and no pagination to worry about.

| File | Original URL | Clean URL |
|---|---|---|
| `index.html` | https://www.boritanicit.cz/ | `/` |
| `prednasky-23-3.html` | https://www.boritanicit.cz/prednasky-23-3 | `/prednasky-23-3` |
| `program-22-24-3.html` | https://www.boritanicit.cz/program-22-24-3 | `/program-22-24-3` |
| `info.html` | https://www.boritanicit.cz/info | `/info` |

All original URLs were already flat, so no special-case rewrite rules are needed.

- `assets/themes/…`, `assets/uploads/…` mirror the original `wp-content/` paths.
- `assets/_ext/fonts.googleapis.com/`, `assets/_ext/fonts.gstatic.com/` hold Open Sans (the CSS plus its woff2 files).
- `assets/_ext/www.dropbox.com/s/<id>/<file>` holds 18 presentations (~66 MB) that `prednasky-23-3`
  linked on Dropbox. Filenames have diacritics and unsafe characters stripped. Some files are named
  `*.pptx.ppt` as on the original, but they are PPTX files.

## What was changed

- All `<script>`, `<noscript>`, inline `on*` handlers and `javascript:` links were removed,
  including the injected malware, Google Analytics, the Wordfence tracker, the WP emoji loader and `html5.js`.
- Dynamic WordPress `<link>`s were removed: pingback, xmlrpc/RSD, wlwmanifest, wp-json, oEmbed, shortlink, RSS feeds.
- The menu, logo, site title and in-content links to archived pages now use root-relative clean URLs.
- The mobile "Menu" toggle works without JavaScript. Below the theme's 600px breakpoint the menu
  starts collapsed. The old `<h3 class="menu-toggle">` is now a `<label>` for a visually hidden
  checkbox, and `assets/menu-toggle.css` shows the menu while the checkbox is checked. It also gives
  the button the theme's "pressed" look and a keyboard focus outline (Space toggles it). The theme's
  own CSS is untouched.
- `<link rel="icon" href="data:,">` was added because the live `/favicon.ico` is an empty file.
- `canonical`, `og:url` and `og:image` still point at the original URLs as provenance. Browsers do not fetch them.
- Links to anything outside the archive (YouTube, Facebook, Prezi, SlideShare, news articles…) stay absolute.

## Serving

### GitHub Pages (current)

Deployed from the `main` branch root to https://www.boritanicit.cz/ (`CNAME`). `.nojekyll` is
required: without it Jekyll would skip `assets/_ext/` (underscore prefix). Pages serves
`/info` as `info.html` on its own, so the clean URLs work; `/info/` (trailing slash) does not.
`.htaccess` is ignored there and kept only for the Apache option below.

### Apache

This needs **Apache** with `mod_rewrite` and `AllowOverride All` (plus `mod_mime`), and the site
must be at the document root. The URLs are root-relative and `.htaccess` uses `%{DOCUMENT_ROOT}`.
`.htaccess`:

- forces HTTPS (301), trusting `X-Forwarded-Proto` from the nginx TLS terminator;
- rewrites `/<slug>` and `/<slug>/` internally to `<slug>.html` (`[END]`, no redirect).

`file://` and `php -S` will **not** work: they ignore `.htaccess`, so the clean URLs and absolute
`/assets/…` paths do not resolve.

## Known gaps

- **Dead documents** (already dead on the live web, still linked externally):
  - `https://www.dropbox.com/s/nmzb8kwadzrwbnm/Barcamp - Wilson - web.pdf`: Dropbox shows an error page
  - `https://dl.dropbox.com/u/18409595/borit.pdf`: 404 (old Dropbox Public folder)
  - `https://dl-web.dropbox.com/get/barcamp_prezentace/REST_barcamp.pdf?w=…`: 403 (session-bound link)
- Google Docs, Prezi and SlideShare presentations, YouTube videos and Facebook galleries are only linked. They were not archived.
- No asset referenced by the pages returned 404 on the live server.
- No forms, embeds or JS-only widgets were present, so nothing is blank. The only JS-dependent UI
  was the mobile "Menu" toggle (`navigation.js`), now replaced with CSS (see above).
