# SCADA Risk Database

A searchable SCADA / ICS cyber-physical risk database: ~1,368 CVEs, 491 CISA ICS
advisories, 490 OT incidents and 20 CISA KEV entries, viewable through a NIST lens
(NIST CSF 2.0 categories, SP 800-82 OT system categories, FIPS 199 impact).

Open `index.html` to use it. It is a static site — no server or build step.

## Tabs
- **NIST Categories** — every record through the NIST lens, with legend, search and filters
- **NIST Matrix** — CSF category / OT system × severity grid; click a cell to filter
- **Incidents** — real OT incidents, filterable by attack and country
- **Add data** — preview a CSV/PDF the client sends *(see note below)*
- **Schema** — field definitions
- **Sources** — where each record comes from

Browsing, filtering, the NIST matrix, and **CSV / PDF export** all work on this hosted copy.

> **Note on "Add data":** this hosted (GitHub Pages) copy is read-only — it can
> preview an uploaded file but not save it, because static hosting has no server.
> Shared, permanent uploads run on the live (Claude-hosted) version.

## Publish it free with GitHub Pages
1. Create a new **public** repository (e.g. `purdue-fmdb`).
2. **Add file → Upload files** → drag in `index.html`, `meta.json`,
   `vulnerabilities.json` (and this README) → **Commit changes**.
3. **Settings → Pages →** Source: *Deploy from a branch* → `main` / `root` → **Save**.
4. Wait ~1 minute. Your site is at
   `https://<your-username>.github.io/purdue-fmdb/`.

## Login (soft gate)
A simple sign-in screen gates the page. **This is a soft gate, not real security** —
on static hosting the password lives in the page source and the data files are public URLs.
- **admin / purdue-admin** — can also add data (saved in that browser only)
- **guest / fm-guest** — view, filter and export

Change the passwords by editing the `AUTH` object near the top of `index.html`
(the `<script>` right after `<body>`), then re-commit.
