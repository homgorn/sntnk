# Syntonik — fuel additive site

> **Syntonik is a concentrated fuel modifier: 1 ml per 10 L of fuel, with fuel
> economy reported up to 35%.** The site has 306 pages: 30 regional versions,
> 30 pickup-point pages with CDEK addresses, 30 articles, 130 tags, and a
> complete structured-data layer for search engines and AI answer engines.

This repository holds the generated static site. The build scripts and research
that produce it live in the companion repository
[syntonik-build](https://github.com/homgorn/syntonik-build).

## What is here

| Path | Purpose |
|---|---|
| `index.html` | Homepage with catalogue, savings calculator, documents |
| `gde-kupit/` | Pickup points in 30 cities, two verified addresses per city |
| `<city>/` | 30 regional landing pages with unique design and texts |
| `blog/` | 30 articles, 9 categories, 130 tags |
| `dlya/`, `avto/` | 30 niche pages and 8 car-brand pages |
| `otzyvy/` | Reviews with real fuel-consumption measurements and video |
| `kontakty/`, `cookies/` | Contacts, legal details, cookie policy |
| `sitemap.xml`, `llms.txt`, `feed.xml` | Search and LLM discovery files |
| `*.md` | Markdown copies of every page for chatbots |

## Addresses are verified, not invented

The old pickup points were gas stations — a gas station cannot hold a parcel.
They are replaced with real parcel points from OpenStreetMap. Each address in
`data/locations.json` carries an `osm` link to the exact map object, so a
customer or a search engine can check it independently.

- **CDEK** — 285 verified parcel points in all 30 cities.
- **KIT (ТК КИТ)** — a freight carrier, not a retail parcel network. Its real
  terminals are listed only in the three cities where they were confirmed:
  Saint Petersburg, Novosibirsk, Yekaterinburg. In other cities the site says
  "shipped via KIT freight terminals" without inventing a street address.

Details and confidence scores: see `wiki/pickup-factcheck.md` in
`syntonik-build`.

## Optimization for AI answer engines

RAG pipelines (ChatGPT Search, Perplexity, Google AI Overviews, Gemini, Claude)
split HTML into 200–500-token chunks and quote the first chunk verbatim.
Every page therefore starts with an **Answer-First** block right under `<h1>`:

- a factual answer in the first 150–300 characters (40–80 words);
- a `<table>` of key facts and a `<dl>` definition list;
- links to authoritative sources (official CDEK point list, OpenStreetMap,
  technical regulation TR CU 013/2011).

Name/Address/Phone consistency is checked by `tools/check_nap.py` in the build
repo: 306 pages share one phone, email, INN and OGRNIP from `data/contacts.json`.

## Local development

```bash
python -m http.server 8899 --directory .
# open http://localhost:8899/
```

To rebuild the site from source, use the companion repository:

```bash
git clone https://github.com/homgorn/syntonik-build.git
cd syntonik-build
python tools/build_all.py      # 306 pages, 0 broken links, 0 SEO errors
```

## Deployment

Cloudflare Pages project: `syntonik`. Production URL is recorded in
`DEPLOY_CLOUDFLARE.md`. Canonical and `base_url` come from `data/contacts.json`;
change them there before deploying to another domain, then run the full build
so `sitemap.xml`, `robots.txt`, `feed.xml`, `llms.txt` and all canonical tags
update together.

## Legal

Seller: Individual Entrepreneur Andrey Vitalyevich Trukhachev, Russia.
INN 590600754890, OGRNIP 324665800218013. Product claims (up to 35% fuel
economy) are the seller's measurements and depend on driving conditions.
Pickup-point addresses can change — the exact point is confirmed with the
customer when the order is placed.
