# ECO346 Assignment 3 - FA24-BED-076

**Course:** Data Visualization Techniques for Economists (ECO346), Section B
**Language:** Python (Google Colab)
**Focus country:** Equatorial Guinea (GNQ), row 76 of countries.csv
**Code:** `code/ECO346-A3-FA24-BED-076.ipynb`
**Figures:** `figures/` (SVG)

All data was read directly from the course repository (raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/).

---

## Question 1: From a raw World Bank file to a world map

**Q1.1** After reshaping to one row per country-year and removing aggregates (rows with no Region in the metadata), **217 economies** remain. **174** of them have a value for 2023. (The join to the metadata left one unmatched code, INX "Not classified", which is not a country.)

**Q1.2** Number of the 177 map units that receive a 2023 value, by join key:

| Key | Map units with a value |
|---|---|
| ISO_A3 | 141 |
| ISO_A3_EH | 143 |
| ADM0_A3 | 142 |

**Q1.3** Best key: **ISO_A3_EH**. Anti-joins with this key: 8 map units have no World Bank row, and 48 World Bank economies are not on the map. The recoded unit is **Kosovo** (its map key -99 was recoded to XKX). Final number of map units with a value: **144**.

France and Norway have a value of -99 in the ISO_A3 column instead of their actual country codes. However, ISO_A3_EH contains their correct codes, FRA and NOR. This is why ISO_A3 matches 141 units, while ISO_A3_EH matches 143. Some map units still have missing values because they do not have a corresponding World Bank record, such as Taiwan, Western Sahara and Antarctica. In other cases, a match exists, but the 2023 data is missing.

**Q1.4** Focus country: **Equatorial Guinea (GNQ)**. Its 2023 value is **no value**. It does have a map unit after the join.

**Q1.5** Map of 2023 personal remittances received (% of GDP), Equal Earth projection (EPSG:8857), Antarctica excluded, sequential palette, no-data areas in gray and labeled:
`figures/fig1_remittances_equal_earth.svg`

---

## Question 2: Projections change what a map says

**Q2.1** Each continent's share of total area (all map units except Antarctica), in %:

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| Africa | 10.2 | 22.2 |
| Asia | 14.4 | 23.1 |
| Europe | 31.1 | 17.1 |
| North America | 34.6 | 18.1 |
| Oceania | 3.3 | 6.3 |
| South America | 6.4 | 13.2 |
| Seven seas (open ocean) | 0.0 | 0.0 |

**Q2.2** Question 1 map in Web Mercator beside the Equal Earth version, on the same color scale:
`figures/fig2_mercator_vs_equal_earth.svg`

**Q2.3**
I would choose the Equal Earth projection for a choropleth map because it preserves relative areas, and the size of areas matters when comparing countries and continents. In Mercator, Africa makes up only 10.2% of the mapped area while Europe makes up 31.1%. In Equal Earth, Africa makes up 22.2% and Europe 17.1%. This shows that Mercator makes Europe appear about three times larger than Africa, while Equal Earth correctly shows Africa as larger. Therefore, Equal Earth gives a fairer picture when comparing areas.

---

## Question 3: Mapping change

**Q3.1** Change = remittances in 2023 minus 2013, in percentage points (pp) of GDP.

- Countries on the map with a change: **141**
- Countries showing a fall: **57**
- Largest rise:
