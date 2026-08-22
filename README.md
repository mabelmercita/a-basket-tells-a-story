# 🌏 A Basket Tells a Story

### How culture, cities and everyday life shape the way the world shops

A comparative business-analytics project exploring **why the same human need — buying everyday goods — produces completely different retail ecosystems across five countries.** Built in Excel and Power BI, it combines Hofstede's cultural dimensions with World Bank economic indicators and retail-industry data to explain how income, urban density, connectivity and culture shape store formats, packaging and shopping behaviour — and what that means for market entry.

**Markets studied:** 🇮🇳 India · 🇯🇵 Japan · 🇺🇸 USA · 🇩🇪 Germany · 🇰🇷 South Korea

---

## The question

Why does the same need — buying everyday goods — produce a giant Costco cart in America, a daily convenience-store run in Japan, and a ₹2 shampoo sachet in India?

**Business problem:** Retailers expanding abroad often replicate proven models without adapting them to local cultural, economic and infrastructural conditions.

**Research question:** Which market characteristics best explain the differences in retail format and consumer shopping behaviour?

---

## Key findings

- **India has ~214× more neighbourhood stores per person than Germany** — but they are tiny informal *kirana*, not chains. Store *type*, not just store *count*, is the story.
- **Package size mirrors store format** across all five markets: kirana ↔ sachet, conbini ↔ small pack, warehouse club ↔ bulk. The shelf and the basket evolve together.
- **Germany is the revealing anomaly:** the 2nd-highest GDP yet the lowest store density. Wealth doesn't explain it — culture and law (Sunday-closing rules, thrift, sustainability) do.
- **The same product needs five different playbooks.** Package, price and channel must bend to local retail culture.

---

## The dashboard

A four-page interactive Power BI report in an editorial, muted palette.

| Page | What it shows |
|---|---|
| **1 · Executive Summary** | Hero map coloured by store format, headline KPIs, research question and key finding |
| **2 · Retail Ecosystems** | Positioning matrix (GDP × store density, log scale), package-size comparison, formats table |
| **3 · Cultural & Economic Drivers** | Hofstede radar (country comparison) + culture heatmap across six dimensions |
| **4 · Business Implications** | Interactive country selector driving cultural profile, shopping behaviour and market-entry strategy |

![Executive Summary](images/executive_summary.png)
![Retail Ecosystems](images/retail_ecosystems.png)
![Cultural & Economic Drivers](images/cultural_economical_drivers.png)
![Business Implications](images/business_implications.png)

---

## Data & sources

Data was assembled from public, credible sources into a single master table. Full citations are in [`documentation/sources.xlsx`](documentation/sources.xlsx).

| Domain | Source |
|---|---|
| Cultural dimensions | Geert Hofstede — official dimension data matrix |
| GDP, internet use, urban %, population | World Bank Open Data (2024) |
| Convenience / neighbourhood store counts | NACS (US), Japan Franchise Association, Statista, Invest India, industry reports |
| Retail structure, packaging, culture context | Central-bank & industry reports, Ladenschlussgesetz, German Packaging Act / Pfand |

---

## Methodology (in brief)

Rather than one large dataset, the project **combines several small, credible sources** into one 5-row master table, then interprets the patterns through an established business framework (Hofstede). A derived `Stores_Per_100k` metric makes store density comparable across population sizes. This is an **evidence-based interpretation, not a causal proof** — full method, assumptions and limitations are in [`documentation/methodology.pdf`](documentation/methodology.pdf).

---

## Tools used

- **Excel** — data cleaning, the master table, derived metrics
- **Power BI Desktop** — data model, DAX measures, Power Query (unpivot/pivot), interactive dashboard
- **DAX** — `SELECTEDVALUE`, `RANKX`, `DIVIDE`, dynamic text measures
- No Python, SQL or ML — a pure business-analytics workflow

---

## Repository structure

```
a-basket-tells-a-story/
│
├── README.md
│
├── dashboard/
│   ├── A_Basket_Tells_a_Story.pbix     # the Power BI report
│   └── A_Basket_Tells_a_Story.pdf      # static export
│
├── data/
│   └── retail_ecosystem_master.xlsx    # master dataset
│
├── documentation/
│   ├── data_dictionary.xlsx            # every column explained
│   ├── methodology.pdf                 # approach, assumptions, limitations
│   └── sources.xlsx                    # full source citations
│
└── images/
    ├── executive_summary.png
    ├── retail_ecosystems.png
    ├── cultural_drivers.png
    └── business_implications.png
```

---

## About this project

Part of an ongoing **"Data Meets Culture"** series — using data to understand *why people behave the way they do*, not just what they buy. Built as a self-directed portfolio project.

**Author:** Mabel Mercita P · 2026

*Data is from public sources and used for educational, non-commercial purposes.*
