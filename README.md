# AI Geography Atlas

**Where does the expertise behind AI infrastructure live?**

[中文说明](README.zh-CN.md) · [Explore four cities](cities.geojson) · [Get the five source records](cooling.csv) · [Contribute](CONTRIBUTING.md)

![Two regional maps showing supplier, testing and deployment roles in four cities](overview.svg)

## 01 / Who cools the servers?

A server cabinet can be designed in one city, tested in another and operated in a third. A map of data centres captures only part of that work. This atlas separates the roles that public records can actually place.

| City reference | Evidence | What it tells us |
|---|---|---|
| Beijing | Super Cloud | A supplier in Yizhuang worked with UCloud on cabinet customization. |
| Jining, Ulanqab | UCloud | The operator reports immersion cabinets in service. |
| Singapore | NUS and Nxera | A tropical testbed and a commercial deployment illustrate two distinct roles. |
| Johor Bahru | AirTrunk JHB1 | The opening report describes direct-to-chip cooling. |

**One important difference.** In northern China a report names the two firms working together. In Singapore and Johor the records document separate activities. Proximity alone cannot tell us whether a testbed helped design a particular facility. Neither case establishes who approved the final engineering design.

## Reuse the data

Open [cities.geojson](cities.geojson) in GitHub or QGIS. Select a city and match its name to the **city** column in [cooling.csv](cooling.csv) for dated evidence and original links. Singapore has two records sharing one point.

- One CSV row represents one reported role. Dates refer to publication. Operator claims have not been independently audited.
- Coordinates are rounded [Natural Earth populated places](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-populated-places/) reference points, WGS84. GeoJSON uses longitude first. Do not use these points to locate facilities.
- The overview uses a local equirectangular approximation in each panel. Distances use the haversine formula with a 6,371 km Earth radius. They measure city separation only.
- Selected cases, not a census. Counts do not measure capacity or expertise.

## Next question

How do prototype testing and commercial deployment differ between the Guangdong–Hong Kong–Macao Greater Bay Area and the San Francisco Bay Area? [Suggest a documented example](CONTRIBUTING.md).

Original material is licensed under [CC BY 4.0](LICENSE). Credit **AI Geography Atlas** and link to the version used. External publications retain their own terms.
