# CropSmart Track 1 — Technical Report Notes(Draft)

## 1. End-to-End Pipeline

Study area:
- Iowa (FIPS 19) for Tasks 1, 2, and 4.
- 2019 Iowa flood window for Task 3.

Datasets used:
- CDL annual rasters from CropSmart / USDA NASS, with the live Iowa `GetFileByFips` endpoint currently serving 2018-2023 reliably.
- MODIS weekly NDVI profiles from CropSmart WPS for sampled corn and soybean pixels in 2020.
- SMAP 9 km daily soil moisture rasters from CropSmart for 2016-2024 baseline years and the 2019 event window.

Pipeline summary:
1. Cache state-clipped GeoTIFFs locally via the CropSmart `GetFileByFips` WPS endpoint.
2. Use the 2020 Iowa CDL mask to sample corn and soybean pixels, then fetch weekly NDVI time series with `GetProfileByWeek`.
3. Build a 2018-2023 CDL stack and score each pixel by corn-soy rotation regularity using pair membership, switching frequency, and crop balance.
4. Build 2019 SMAP standardized anomalies by comparing each event date against same-calendar-date baselines from 2016-2024 excluding 2019.
5. Train a three-class crop classifier for 2023 using 5-year crop history windows, transition counts, and 3x3 neighborhood composition from older CDL years.
6. Evaluate with overall accuracy, classwise F1, and a normalized confusion matrix; report the most important features.

Suggested flowchart for the report:
- CDL download -> state cache -> crop masks / history features -> Task 2 rotation map + Task 4 classifier
- NDVI profile requests -> phenology aggregation -> Task 1 NDVI curves
- SMAP daily download -> climatology mean/std -> anomaly map + crop-area time series -> Task 3

## 2. Task 1 Notes

What the notebook does:
- Samples 60 corn and 60 soybean pixels from the Iowa 2020 CDL after light spatial thinning.
- Fetches weekly NDVI profiles for weeks 14-44.
- Computes mean, 25th percentile, and 75th percentile by crop and week.
- Derives simple phenology landmarks: green-up week, peak week, peak NDVI, and post-peak harvest decline week.

Key interpretation points:
- Corn should peak later than soybean because canopy closure and reproductive timing happen later.
- Soybean usually has a quicker late-season decline.
- IQR width reflects management and planting-date variability within each class.

## 3. Task 2 Notes

Rotation criterion:
- Regular rotation: pixel stays inside the corn/soy pair for the full 2018-2023 sequence, switches almost every year, and is roughly balanced between corn and soybean over the decade.
- Continuous monoculture: one crop dominates at least 80 percent of years.
- Irregular cropping: mostly corn/soy history but fails the strict regular-rotation rule.

Why this is defensible:
- It avoids calling a pixel "regular rotation" if other crop classes interrupt the sequence.
- It separates strict alternation from partial alternation and from long monoculture runs.
- It is easy to explain and reproduce.

## 4. Task 3 Notes

Event choice:
- March-April 2019 Iowa flooding.

Baseline choice:
- Same calendar dates from 2016-2024, excluding 2019.
- Standardized anomaly: `(event - baseline_mean) / baseline_std`.

Agricultural framing:
- Positive anomalies during this window imply unusually wet soils.
- For Iowa corn and soybean systems, that means delayed field access, delayed planting, compaction risk, and nutrient loss potential.

## 5. Task 4 Notes

Modeling setup:
- Classes: corn, soybean, other.
- Input features from rolling 3-year history windows:
  - corn count
  - soybean count
  - other count
  - transition count
  - corn-soy switch count
  - last-year one-hot indicators
  - previous-year one-hot indicators
  - 3x3 neighborhood fractions for corn, soybean, and other
- Training targets: 2021-2022.
- Held-out test year: 2023.
- Model: `ExtraTreesClassifier` with class balancing.

Why this is a strong hackathon baseline:
- Fast enough to run on a single machine.
- Uses only official challenge data.
- Highly interpretable.
- Captures both temporal memory and local spatial context.

## 6. Questions From The Brief

1. Full pipeline:
- Describe the three data streams separately, then explain how CDL anchors both the crop masks and the supervised labels.
- Emphasize local caching, state clipping, and shared EPSG:5070 alignment.

2. NDVI seasonal differences:
- Corn should show later green-up and later peak.
- Soybean should show an earlier, smoother seasonal rise and decline.
- Mention peak timing, peak magnitude, and senescence timing as the most discriminative phenology features.

3. Most informative features for rotation:
- Corn count, soybean count, corn-soy switch count, transition count, and previous-year neighborhood composition.

4. Behavior on irregular rotation fields:
- Expect strongest performance on stable corn and soybean histories.
- Irregular pixels should be the hardest because their temporal signature is less consistent and more likely to resemble the broad "other" class.

5. How to combine crop type and soil moisture outputs:
- Use crop maps to target which commodity is exposed.
- Use soil moisture anomalies to prioritize counties or fields for scouting, planting-delay advisories, drainage checks, or irrigation planning.

6. Optional NDVI / SMAP ablation:
- Current notebook is a strong CDL-only baseline.
- If there is time, the next extension is adding current-season early NDVI summaries and spring SMAP anomalies as extra predictors for the 2023 crop map.

## 7. What To Copy Into The Final PDF After Running The Notebook

- Task 1 figure and the phenology landmark table.
- Task 2 rotation map and areal statistics table.
- Task 3 anomaly map, time series table, and the severe-cell summary.
- Task 4 overall accuracy, per-class F1, confusion matrix, and top feature importances.
