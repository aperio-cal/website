# Aperio website + documentation (Astro Starlight)

This is Aperio's marketing site **and** documentation. One project provides:

- a landing page (`/`, German at `/de/`) — the homepage OAuth verification
  (Google, Microsoft) requires,
- legal pages (`/privacy`, `/terms`, `/impressum`, plus `/de/…`) — currently
  **placeholders** that must be filled with real details and reviewed,
- the documentation, bilingual where it applies:
  - **User Guide** — English (`/guides/…`) + German (`/de/guides/…`),
  - **Developer Documentation** — English (`/developers/…`),
  - **Plugin Development** — English (`/plugins/…`).

i18n is native (Starlight): `en` is the root locale, `de` the secondary one.
Pages without a German translation (developer/plugin docs) fall back to English
automatically. Search is Pagefind (runs in the browser).

## Develop

```bash
npm ci
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
npm run preview  # serve the built dist/
```

This site is the single source for the landing page, legal pages and all
documentation.

## Deployment

`.github/workflows/site.yml` builds the site, checks its internal links and, on
`main`, deploys it to GitHub Pages at the root of Aperio's own domain:
**<https://aperiocal.app/>** (`base` is `/`).

### The domain

- The custom domain is set in the repository's Pages settings, not by a
  `CNAME` file: a site deployed by a workflow ignores one. The domain is
  verified for the organisation `aperio-cal` (a `_github-pages-challenge-aperio-cal`
  TXT record), and GitHub issues its certificate; HTTPS is enforced (`.app` works only
  over HTTPS anyway).
- DNS (at the registrar, netcup): four `A` and four `AAAA` records for the
  apex pointing at GitHub Pages, `www` as a `CNAME` to `aperio-cal.github.io`, no
  wildcard record.
- Until 2026-11-17 the site was the project site at `timtam.github.io/aperio/`.
  Every page still carries a small script (`OLD_BASE_REDIRECT` in
  `astro.config.mjs`) that drops the prefix `/aperio` from an old link that
  arrives here; the 404 page is the one that runs it.
- Hero links (`src/content/docs/index.mdx`, `src/content/docs/de/index.mdx`)
  come from frontmatter and bypass the rehype re-basing: should `BASE` ever
  change, change them by hand.
- Still open: the terms page (`/terms`, `/de/terms`) is a draft with
  placeholders.

## Contributing

A change people see in an app or an adapter has its pull request for the help here, and
names it. Issues belong to [the core's repository](https://github.com/aperio-cal/aperio/issues).

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like.
