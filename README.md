# US Import Tariff Tracker

An interactive dashboard showing the **effective US tariff rate** on key consumer and industrial imports, by **country of origin**, with a **duty calculator** that estimates the duty on a shipment.

**[▶ Open the live dashboard](https://YOUR-GITHUB-USERNAME.github.io/us-tariff-tracker/)**

![Dashboard screenshot](images/dashboard.png)

## Why

US import tariffs now stack: a base (MFN) rate, plus Section 301, Section 232, Section 122 and other programs, each applying to different products and countries. That makes it hard for importers to answer a simple question: *what will I actually pay on this shipment?* This dashboard rolls every program into one effective rate per commodity and country, and turns it into a dollar estimate.

## Features

- **World map**: effective tariff rate by country of origin for the selected commodity (hover for exact rates, click to select)
- **Supplier ranking**: the top 10 supplier countries by 2024 US import value, ranked by current tariff rate
- **Duty calculator**: pick a commodity, a country (searchable) and a shipment value to get the effective rate, the estimated duty, and a breakdown by tariff program
- **10 commodity groups**: Furniture, Auto Parts, Fashion (Apparel), Fashion Footwear, Cosmetics, Cosmetics Packaging, Lumber, Chemicals, Toys, Steel
- **Single HTML file**: no server, no framework, works offline

## How it works

1. **Data**: daily product-level (HTS10 × country) tariff rates from The Budget Lab at Yale's open-source [Tariff Rate Tracker](https://github.com/Budget-Lab-Yale/tariff-rate-tracker), which computes statutory rates from the official USITC Harmonized Tariff Schedule.
2. **Commodity mapping**: each HTS10 product is assigned to a commodity group by HS code prefix (e.g. Furniture = 9401, 9403).
3. **Aggregation**: rates are averaged across products using **2024 US import values as weights**, so high-volume products count more, and broken down by tariff program.
4. **Output**: the results, plus pre-projected world map outlines, are embedded into a self-contained HTML page.

**Stack:** Python (pandas, pyarrow), Jupyter, HTML/CSS/JavaScript (no libraries), SVG.

## Run it yourself

```bash
pip install pandas pyarrow jupyter
```

1. Download the latest data release (`tariff-rate-tracker_YYYY-MM-DD.zip`) from the [Tariff Rate Tracker releases page](https://github.com/Budget-Lab-Yale/tariff-rate-tracker/releases) and unzip it into a `data/` folder in this repo.
2. Open `tariff_dashboard_builder.ipynb` and set `RELEASE_DIR` in section 1 to the unzipped folder (the one containing `manifest.json`).
3. Run all cells. The dashboard is written to `docs/index.html`.

**To add or remove a commodity**, edit `COMMODITIES` (name and HS code prefixes) and `HS_LABELS` in section 1, then run all cells again.

## Repository structure

```
├── tariff_dashboard_builder.ipynb   # data pipeline + HTML template
├── world_shapes.json                # pre-projected country outlines (Natural Earth, 1:110m)
├── docs/index.html                  # the built dashboard (served by GitHub Pages)
├── images/dashboard.png             # screenshot
├── LICENSE                          # MIT license for this project
└── LICENSE-yale-tariff-rate-tracker # license for the Yale data (add from their repo)
```

## Limitations

- **Estimates only.** Excludes merchandise processing and harbor maintenance fees (MPF/HMF), antidumping and countervailing duties, and product-level exclusions.
- Rates reflect the **statutory** tariff in effect on a date; rates dated after the data release are **scheduled** under the law as of that release, not confirmed.
- Commodity rates are **import-weighted averages**. The rate on a specific product can differ; check its HTS10 code.
- Countries with no 2024 US imports of a commodity have no rate for it.

## Data sources and credits

- **Tariff rates:** The Budget Lab at Yale, [Tariff Rate Tracker](https://github.com/Budget-Lab-Yale/tariff-rate-tracker) (MIT License; their license is included as `LICENSE-yale-tariff-rate-tracker`). Rate data is derived from their published release; all credit for the tariff modeling goes to them.
- **Tariff schedule:** U.S. International Trade Commission, Harmonized Tariff Schedule.
- **Import weights:** U.S. Census Bureau 2024 import data, as packaged in the Tariff Rate Tracker release.
- **Map outlines:** Natural Earth via [world-atlas](https://github.com/topojson/world-atlas) (public domain).

This project is not affiliated with The Budget Lab at Yale, the USITC or the U.S. Census Bureau.

## License

MIT. See [LICENSE](LICENSE).
