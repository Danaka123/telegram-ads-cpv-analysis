# Telegram Ads CPV Benchmark Analysis

Python, Pandas, Seaborn, statsmodels — real advertising data

Analysis of a real dataset of Telegram channel ad placements for a performance marketing team. The goal was to build CPV (cost per view) benchmarks across categories, formats, and channel sizes, and check which of those factors actually move CPV enough to matter for planning.

## What this covers

- Cleaned messy real-world data: stripped currency and percent symbols, fixed types, and recovered 86% of missing values in the target metric by recalculating `CPV_actual = Finaly_Prais / coverage_actual`
- Normalized category tags that had been entered by hand — case differences and typos had split what should've been single categories into multiple near-duplicates (71 raw values collapsed into 67 consistent ones)
- Filled remaining gaps in `CPV_actual` for published campaigns using the median (not mode — CPV is a near-continuous metric, so the mode just grabs whichever value happened to repeat first, while the median holds up against outliers)
- Built benchmarks by category, format, and subscriber tier (Low / Medium / Large / Very Large) so comparisons are between channels of similar size
- Checked whether ERR and coverage actually correlate with CPV_actual, instead of assuming they do — both turned out to have a weak relationship (r ≈ -0.14 for ERR), which is a more honest finding than it might sound

## Key findings

- Median CPV drops sharply as channel size increases — the largest tier (317k+ subs) came out roughly 3.5x cheaper per view than the smallest
- Actual reach ran about 13% higher than planned reach on average, worth building into media planning as a buffer
- ERR and coverage are only weakly correlated with CPV on their own — size (subscriber tier) is a much stronger predictor in this dataset

## Notes on the data

The raw exports (one per campaign flight) were merged manually before this notebook, since there were only a handful of them and merging by hand was faster than writing a script for a one-off dataset. Everything from cleaning onward is in the notebook.

## Stack

Python, Pandas, NumPy, Seaborn, Matplotlib, statsmodels, scipy
