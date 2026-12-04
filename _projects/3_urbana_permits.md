---
name: Which Permits Were Issued Most Frequently in Urbana in 2025?
tools: [Python, Altair, Vega-Lite]
description: A look at Urbana permit records by type, month, and year.
image: assets/urbana-permits.png
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Which Permits Were Issued Most Frequently in Urbana in 2025?

**By Samuel Park**

There were 1,939 permits issued in 2025 in Urbana. Plumbing permits had the highest number of records at 499, followed by 430 mechanical permits and 309 electrical permits. A single construction project can require multiple permits. Use the dropdown below to see how the ranking changes by year.

### Urbana Permit Records by Type and Year

<vegachart schema-url="{{ site.baseurl }}/assets/urbana_permit_types.json" style="width: 100%"></vegachart>

## October Was the Busiest Month

October saw the largest number of permit records in 2025, with 229. Meanwhile, February saw the lowest number, which was 100. The graph indicates when the permits were issued. However, the work related to the permit may have started and finished in a different month.

### Urbana Permit Records by Month in 2025

<vegachart schema-url="{{ site.baseurl }}/assets/urbana_permits_monthly.json" style="width: 100%"></vegachart>

## Comparison of 2025 with Other Years

The permits issued were 2,092 in 2024 but fell to 1,939 in 2025 for Urbana. But even with this decline, the 1,939 permits in 2025 are higher than 1,821 permits in 2022. This chart does not run beyond 2025 because the dataset includes only part of 2026.

### Urbana Permit Records by Year, 1999–2025

<vegachart schema-url="{{ site.baseurl }}/assets/urbana_permits_yearly.json" style="width: 100%"></vegachart>

## Data and Analysis

**Data source** — City of Urbana, *Community Development Permits Issued*, published through Illinois Open Data.

I created both supporting charts using this dataset. The code for both charts is in the notebook linked below.

<div class="left">
{% include elements/button.html link="https://data.illinois.gov/Local-Government/City-of-Urbana-Community-Development-Permits-Issue/dvw9-7wyx" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/parkshinhyeong-crypto/parkshinhyeong-crypto.github.io/blob/main/python_notebooks/urbana_permits_part3.ipynb" text="The Analysis" %}
</div>
