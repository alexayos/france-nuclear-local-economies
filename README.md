# Nuclear Infrastructure and Local Economies in France

**Geospatial evidence from the Messmer Plan and the Fessenheim closure**

![Nuclear sites, geographic constraints, and French departments](assets/site-map.png)

## Research question

Did French departments hosting nuclear plants develop different local economic trajectories, and what happened when national policy shifted toward plant closures?

The project combines spatial data for 96 metropolitan departments with economic outcomes, historical settlement patterns, and the locations of 18 nuclear sites. It studies both the broad post-2015 policy shift and the 2020 closure of the Fessenheim plant in Haut-Rhin.

## Methods

- geospatial data engineering in R;
- propensity-score matching on pre-treatment geography;
- event studies and two-way fixed-effects difference-in-differences;
- cross-sectional urbanisation analysis; and
- synthetic control with in-space placebo inference.

The analysis uses nighttime lights, unemployment, firm creation, population density, built-up area, historical population, elevation, and distances to rivers, coastline, roads, borders, and major cities.

## Main findings

- Matched event studies show no clear average post-2015 effect on nighttime lights, firm creation, or population density.
- Unemployment rises by about 0.3 percentage points in the benchmark difference-in-differences estimate, although uncertainty is substantial.
- Nuclear-hosting departments experienced approximately 0.58 percentage points less urbanisation growth between 1975 and 2020 after controlling for their initial urban share.
- In the Fessenheim case, nighttime lights in Haut-Rhin fall relative to the synthetic counterfactual after the 2020 closure, reaching a gap of about −0.15 log points by 2024.
- Firm-creation effects are not distinguishable from the placebo distribution.

These results should be interpreted cautiously because departments are large, the pre-treatment panel is short, and the mechanisms cannot be fully separated.

![Fessenheim synthetic-control analysis](assets/synthetic-control.png)

## Authors

Tina Doumit · Aleksei Ostapolets · Valerio Caccavale · Olsë Kajtazi

Geospatial Data Science final project, Barcelona School of Economics, 2026

## Code and data

This first portfolio release contains a research summary and selected figures only. The full report is not included because it embeds substantial code. Code and data are intentionally not public at this stage. The raw spatial archive is large and combines sources with different licenses, so a later reproducibility release should use download scripts and a documented data manifest rather than uploading the source files directly.

## Suggested citation

Doumit, T., Ostapolets, A., Caccavale, V., and Kajtazi, O. (2026). *Local Economic Effects of France’s Nuclear Program*.
