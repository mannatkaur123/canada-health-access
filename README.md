# Access to Care Across Canadian Health Regions

Which Canadian health regions have the longest waits for hip replacement surgery, and does the number of doctors explain it? This project combines three public datasets for 49 health regions, tests what predicts wait times, groups regions by access to care, and takes a closer look at Edmonton.

**Tools:** Python (pandas, scikit-learn, matplotlib, seaborn), Jupyter. SQL (DuckDB) and Power BI are planned (see Roadmap).

## Key findings

1. **Doctor supply barely explains wait times.** Family doctors per 100k looked related to waits (correlation -0.18), but that came from one small, remote Quebec region (Gaspésie). Without it, the correlation drops to -0.07. Specialists per 100k showed a weak link (-0.16) that is too small to trust with 49 regions.
2. **Population health measures didn't explain waits either.** Arthritis (0.07), fair or poor perceived health (0.19) and obesity (-0.09) all showed weak correlations with median wait.
3. **Regions fall into four loose groups** (K-Means, k = 4). The most interesting group has 18 regions with near-average doctor supply but median waits of about 240 days, more than twice as long as the best group. Something other than headcount, such as surgical capacity, likely separates them. This analysis can't confirm that.
4. **Edmonton Zone waits a median of 95 days, the shortest in Alberta.** That is about 14 to 19% below the provincial average (110 to 118 days) and well below the national middle across regions (156 days). 79% of Edmonton patients are treated within the 6-month benchmark. Edmonton sits in the "well-supplied, short waits" cluster.

| Cluster | Regions | Median wait | % within benchmark | Family docs / specialists per 100k | % fair or poor health |
|---|---|---|---|---|---|
| Well-supplied, short waits | 18 | 108 days | 74% | 142 / 138 | 24% |
| Moderate waits, higher need | 10 | 122 days | 72% | 105 / 62 | 43% |
| Long waits despite decent supply | 18 | 240 days | 41% | 123 / 101 | 31% |
| Longest waits, highest need | 3 | 290 days | 33% | 103 / 75 | 45% |

**Alberta zones (median hip replacement wait, 2024)**

| Zone | Median wait (days) | % within benchmark |
|---|---|---|
| **Edmonton** | **95** | **79.2%** |
| Central | 98 | 76.3% |
| Calgary | 108 | 75.1% |
| South | 115 | 64.3% |
| North | 173 | 52.6% |

## Data

| Source | What it provides | Year |
|---|---|---|
| CIHI, Wait Times for Priority Procedures in Canada | Hip replacement wait times by region (median, 90th percentile, % within benchmark, volume) | 2024 |
| CIHI, Supply, Distribution and Migration of Physicians in Canada | Family doctors and specialists per 100k by health region | 2024 |
| Statistics Canada, Health characteristics, two-year period estimates (table 13-10-0972-01) | Arthritis, fair or poor perceived health, obesity by health region | 2023/2024 |
| Statistics Canada, Open Database of Healthcare Facilities | Hospital locations for the Edmonton deep-dive | 2019-2020 |

Raw data is not stored in this repository. Download links and the cleaning steps are in the notebooks.

## Method

1. **Data acquisition and cleaning** (`01_data_acquisition`): loaded and cleaned each source, and pivoted CIHI wait data to one row per region.
2. **Exploratory analysis** (`02_eda`): summary statistics, correlations between doctor supply and waits, and an outlier check that removed the Gaspésie effect.
3. **Survey predictors** (`03_survey_features`): added three population-health measures and joined everything into one table of 49 regions.
4. **Clustering** (`04_clustering`): standardized six measures (two wait, two doctor supply, two health need), tested k = 2 to 8 with the silhouette score, and chose k = 4.

**Joining the sources took real work:**
- Region names were spelled differently across sources, so I built a cleaned matching key (handling suffixes like "(Alta.)", French prefixes, accents and dashes). All 49 regions matched with no gaps.
- BC's 16 small areas were combined into 5 health authorities, and Ontario's 34 health units into 6 regions. Rates were recomputed from population (counts divided by percentages), not averaged.
- New Brunswick was dropped because its two hospital networks don't line up with the physician data's 7 zones.

## Limitations

- One procedure (hip replacement), one year, and only 49 regions, so results are low-powered.
- Survey data covers 2023/2024 while waits are 2024.
- Three Ontario health units cross regional boundaries and were assigned to the region where most residents live, so Ontario values are approximate.
- Regional medians hide differences between hospitals within a region.
- Clusters are loose (silhouette scores 0.21 to 0.28) and describe similarity, not cause. The smallest cluster has only 3 regions.
- Survey measures are self-reported.
- "Wait time" here means scheduled hip replacement, not emergency department waits.

## Roadmap

- [ ] Regression (OLS, Ridge/Lasso, Random Forest) with cross-validation to test how much wait-time variation the predictors explain together
- [ ] SQL layer in DuckDB (region, physician and wait tables with joins and window functions)
- [ ] Power BI dashboard: national cluster map, regression insights, Edmonton drill-down
- [ ] Edmonton hospital-level comparison (University of Alberta, Royal Alexandra, Grey Nuns, Misericordia, Sturgeon)
- [ ] Add a "has a regular health care provider" predictor (not in the survey table used)

## Project structure

```
canada-health-access/
├── data/
│   ├── raw/          # downloaded source files (not tracked)
│   ├── interim/      # intermediate files (not tracked)
│   └── processed/    # cleaned tables used in analysis
├── notebooks/        # 01 to 04, run in order
├── sql/              # planned
├── powerbi/          # planned
├── src/
├── reports/figures/  # charts used in this README
└── docs/
    └── hypotheses.md # hypotheses written before analysis
```
