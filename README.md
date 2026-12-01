# ⚡ TJ Electro

[简体中文](README_zh.md)

Repository documentation is maintained in English and Simplified Chinese. The
English file is the sole source of truth. Chinese translations use the `_zh`
suffix and are updated in the same change.

### Your English & Chinese speaking electrician in Almere

---

## About

Welcome to **TJ Electro**.

I provide reliable, clean, and professional electrical services for residential projects.  
Fluent in **English and Chinese**, making communication easy and clear.

---

## Services

- Lighting installation (ceiling lights, chandeliers, LED fixtures)
- Socket & switch installation or replacement
- Electrical troubleshooting and fault diagnosis
- Distribution board (fuse box) upgrade or replacement
- New circuits (adding new groups)
- EV charger (wallbox) installation
- Home battery / energy storage systems
- Smart home and automation systems
- Security systems (cameras, basic alarm systems)
- Small renovation and electrical upgrades
- Other electrical work – feel free to ask

---

## Why choose me

- Clear communication (EN / 中文)
- Transparent pricing
- Clean and careful work
- Focus on quality over speed

---

## Adding portfolio projects

Portfolio images live in `assets/images/portfolio/`. Project descriptions and
translations live in `_data/portfolio.yml`. The website displays published
projects in the same order as the YAML list.

### Recommended JPG workflow

The website can display JPG files directly, but camera originals are often much
larger than necessary and may contain GPS/EXIF metadata. Use the included script
to resize the image, remove metadata and create a WebP file:

```sh
./scripts/prepare-portfolio-image.sh "/path/to/IMG_1234.JPG" distribution-board-01
```

This creates:

```text
assets/images/portfolio/distribution-board-01.webp
```

ImageMagick is required. On macOS it can be installed with:

```sh
brew install imagemagick
```

If you prefer to keep a JPG, copy it into `assets/images/portfolio/` and use its
`.jpg` path in the YAML. Resize large originals and remove location metadata
before publishing them.

### Project entry

Use the starter entry in `_data/portfolio.yml` as a template and append the new
entry in the desired display order. Keep `published: false` while preparing it.
Set it to `true` when the image and the title, description, and alt text in all
three languages are ready. If an entire project translation is missing, its
card falls back to English.

```yaml
- id: "distribution-board-01"
  published: true
  image: "/assets/images/portfolio/distribution-board-01.webp"
  location: "Almere"
  date: "2026-08"
  text:
    en:
      title: "Distribution board upgrade"
      description: "Replacement and rewiring of an outdated distribution board."
      alt: "Completed residential distribution board upgrade"
    zh:
      title: "配电箱升级"
      description: "更换老旧配电箱并重新接线。"
      alt: "升级完成的住宅配电箱"
    nl:
      title: "Groepenkast vernieuwd"
      description: "Een verouderde groepenkast vervangen en opnieuw bedraad."
      alt: "Vernieuwde groepenkast in een woning"
```

---

## Website translations

The website is available in English at `/`, Simplified Chinese at `/zh/`, and
Dutch at `/nl/`. Each language has a home, portfolio, and contact page. The
language switcher uses `_data/routes.yml` to link to the same page in the other
languages.

Maintain all three languages in every website change. Update shared copy in
`_data/i18n/en.yml`, `_data/i18n/zh.yml`, and `_data/i18n/nl.yml`, with matching
keys. Update page titles and descriptions in the corresponding entry points.
Keep portfolio translations together in `_data/portfolio.yml`. Verify the
three page versions and their language links before publishing.

---

## Search visibility

SEO changes use the existing home, portfolio and contact pages in all three
languages. Keep their visible copy, layout and navigation labels as approved;
new pages, content sections and manufacturer links need a separate content brief.
Page titles and search descriptions are set in each entry point. The shared
layout emits canonical URLs, language alternatives, social metadata and
Organization/WebSite/WebPage JSON-LD. `_data/service_areas.yml` stores the
owner-confirmed geographic focus for Organization data, not office locations.

| Focus | Dutch terms | English terms |
| --- | --- | --- |
| Residential storage | thuisbatterij, thuisaccu, energieopslag voor thuis, batterijopslag, zonne-energie opslaan | home battery, residential battery storage, home energy storage, solar battery |
| Home EV charging | laadpaal thuis, laadpaal installeren, laadpunt, laadstation, wallbox, slim laden | home EV charger, charging point, wallbox installation, smart charging |

The owner's brand focus is FoxESS and Sigenergy for storage, and Zaptec, Raedian,
Wallbox and Easee for EV charging. The geographic focus is Almere, Amsterdam,
Utrecht and their surroundings, and the northern Netherlands. These guide the
existing pages' metadata and future content planning. They are semantic targets,
not measured search volumes or guaranteed rankings. Do not insert hidden keyword
lists or structured product claims unsupported by the visible page. Metadata
alone does not replace useful on-page content for competitive brand/city searches.

`sitemap.xml` uses `_data/routes.yml` and enabled locales to list the nine
existing pages, with matching language alternatives. `robots.txt` links to it.
Navigation uses stable URLs; build-version query strings are reserved for assets.
After deploying, submit `https://tjelectro.nl/sitemap.xml` in
[Google Search Console](https://search.google.com/search-console/) and check the
existing Dutch home page's indexing. This repository does not verify Search
Console ownership or update a Google Business Profile.

References: [Google's search snippets](https://developers.google.com/search/docs/appearance/snippet),
[structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies),
and [local ranking](https://support.google.com/business/answer/7091).

---

## Contact

📧 Email: info@tjelectro.nl

(Please include photos/videos if possible for faster estimation)

---

## Terms & Conditions (T&C)

- Quotes are based on provided information; final price may vary depending on site conditions  
- Small works may be charged at hourly rate  
- Materials are charged separately unless stated otherwise  
- Installation warranty: **12 months**  
- Product warranty: according to manufacturer  
- Call-out or inspection may be charged if no work is carried out  

---

## Legal

- Trade name: **TJ Electro**
- KvK number: 80477917

---

*© 2026 TJ Electro. All rights reserved.*
