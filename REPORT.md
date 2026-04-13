# CropSmart NAFSI Track 1 Report

## 1. Project Overview

This project addresses the CropSmart NAFSI Track 1 challenge on predictive modeling for agricultural resilience. We built an end-to-end notebook workflow around the four required tasks using the three main operational data streams from the brief:

- Cropland Data Layer (CDL) for annual crop type history
- MODIS NDVI for crop phenology and seasonal vegetation dynamics
- SMAP soil moisture for hydroclimate anomaly analysis

We used Iowa as the main study area because it is a strong Corn Belt case with large corn-soybean coverage and clear agricultural seasonality. This gave us a clean setting to compare crop signatures, detect rotation patterns, analyze a major wet event, and train a crop prediction baseline on real crop history data.

The overall design of the project follows the logic of the challenge. We start with exploratory agro-geospatial analysis, then move into longer-term pattern detection, then anomaly analysis, and finally supervised prediction. In other words, the notebook is not four disconnected tasks. It is one compact workflow that goes from observation to classification.

## 2. Data and Workflow

The project combines CropSmart WMS/WPS requests with direct raster downloads where needed. CDL is the anchor layer in the whole pipeline. It provides crop masks for Task 1, crop history for Task 2, contextual labels for Task 3, and training labels plus temporal features for Task 4.

The workflow is:

1. Request or download Iowa CDL rasters for the needed years.
2. Extract crop-specific or year-specific information from those rasters.
3. Pull NDVI and SMAP profiles from CropSmart WPS endpoints.
4. Aggregate the data into analysis-ready tables or arrays.
5. Build figures, class summaries, and a prediction model.

This structure is simple, reproducible, and easy to explain, which matters under the challenge evaluation criteria. The code is not over-engineered. It is direct enough to review and rerun, which is a strength for a hackathon-style submission.

## 3. Task 1: NDVI Time Series Analysis by Crop Type

For Task 1, we compared weekly NDVI profiles for corn and soybean over the 2020 growing season in Iowa. We first identified verified crop pixels from the CDL raster, then fetched weekly NDVI time series for those pixels using CropSmart WPS. The notebook aggregates the values by crop and plots both the mean seasonal trajectory and the interquartile range.

This part of the analysis works well because it matches the agricultural logic of the brief. Corn and soybean do not follow the exact same phenological timing. Corn typically shows later canopy development and a later peak than soybean, while soybean often shows a somewhat earlier seasonal rise and decline. The figure makes that comparison visible in a compact way and also shows within-class spread through the IQR bands.

This task is one of the stronger parts of the submission. It is clear, reproducible, visually interpretable, and tied to real agronomic behavior rather than just raw plotting.

## 4. Task 2: Crop Rotation Pattern Identification

For Task 2, we built a multi-year CDL stack for Iowa from 2013 to 2023 and classified each sampled pixel into one of three categories:

- Regular rotation
- Monoculture
- Irregular cropping

The classification logic is based on whether a pixel remains in the corn-soy system and how frequently it switches from one crop to the other across years. This gives a simple but quantitative criterion for rotation regularity. The notebook then maps the resulting classes and reports area-based class counts.

This task also aligns well with the challenge goals. It uses long-term crop history, creates an interpretable classification rule, and produces both a map and summary statistics. It is not parcel-level in a strict cadastral sense, but for a hackathon submission the pixel-level approach is still reasonable because the brief is centered on gridded operational datasets.

The main limitation is that the method uses a downsampled raster and a rule-based definition rather than a more formal sequence model. Still, the approach is defensible, easy to explain, and a good fit for the time available.

## 5. Task 3: Soil Moisture Anomaly Calculation

For Task 3, we focused on the 2019 Midwest flooding period and used Iowa as the study area. The idea was to examine wet soil moisture anomalies during a major agricultural disruption window, then connect those anomalies to likely impacts such as delayed planting, saturated fields, and field access issues.

The notebook requests SMAP anomaly profiles and weekly spatial data where available, identifies the peak anomaly week, and generates both a time series and a spatial anomaly map. Conceptually, this is a good event choice because it clearly connects hydroclimate conditions to farming outcomes.

At the same time, this is the weakest part of the current codebase from a judging standpoint. The notebook contains fallback logic that inserts simulated values when the live service does not return usable anomaly data. That makes the section visually complete, but scientifically it weakens the claim. If this task is presented in the final submission, it should be described carefully and honestly as a proof-of-workflow section unless the team reruns it with fully observed data only.

So the framing is good, but the implementation needs the most caution relative to the brief's emphasis on technical rigor and defensible outputs.

## 6. Task 4: Crop Mapping Prediction Model

For Task 4, we trained a three-class classifier for corn, soybean, and other/non-crop. The model uses mostly CDL-derived features, including crop history by year, crop counts, transition counts, and last-year crop state. The notebook optionally adds crop-level NDVI summary information if those profiles are available.

The chosen model is a Random Forest baseline. That makes sense in this setting because it is fast, interpretable, and robust enough for a first-pass classification pipeline. The notebook reports overall accuracy, per-class metrics, a confusion matrix, feature importance values, and a predicted map for the test year.

This section satisfies the basic modeling requirement of the brief, but there is an important caveat. The current evaluation setup predicts 2023 labels from historical features and then uses a random train-test split on that same 2023 label space rather than a cleaner geographic holdout or a stricter year-separated operational validation design. Because of that, the reported performance should be treated as a baseline internal benchmark, not as strong evidence of spatial generalizability across CONUS.

Even with that limitation, this is still a solid hackathon baseline. It demonstrates a reproducible ML pipeline, uses official challenge data, and produces the expected evaluation artifacts. It just should not be oversold beyond what the current validation design supports.

## 7. Alignment With The Challenge Criteria

Based on the brief, the project should be judged mainly on whether it:

- Completes the four required tasks in a coherent way
- Uses the official operational geospatial datasets effectively
- Shows technical soundness and reproducibility
- Connects outputs to agricultural interpretation and resilience
- Demonstrates predictive modeling ability, not just visualization

Against those criteria, this project does several things well.

First, it clearly covers the full challenge scope. All four tasks are implemented in one notebook, and the tasks build on each other rather than feeling random. Second, the project uses the right data sources and service interfaces. Third, the outputs are understandable and reasonably reproducible. Fourth, the notebook does not stay at the level of maps only; it actually moves into predictive modeling.

The weaker part is scientific defensibility in places where the live services are inconsistent. Task 3 is the clearest example because simulated fallback values reduce credibility if they are not disclosed. Task 4 is better, but the current validation design is still closer to a strong baseline than a final generalizable model.

So overall, the project does meet the challenge criteria at a good hackathon level, but not perfectly. My honest read is:

- Task 1: meets the criteria well
- Task 2: meets the criteria well
- Task 3: partially meets the criteria, but needs stronger real-data support
- Task 4: meets the criteria as a baseline model, but not yet as a strong generalizable mapping system

## 8. What Is Strong In The Code

The code has a few real strengths:

- It is practical and focused. The notebook goes straight to getting results instead of drowning in framework code.
- The project uses the challenge datasets in a connected way.
- The visual outputs are relevant to the required tasks.
- The modeling section is simple enough to explain clearly during judging.
- The whole project is small enough that reviewers can follow it end to end.

That matters because many hackathon submissions become too broad or too messy. This one is relatively easy to understand.

## 9. What Should Be Improved Before Final Submission

If there is time for one more cleanup pass before submission or demo, these are the most important improvements:

1. Remove simulated fallback data from Task 3 and only report observed SMAP anomaly outputs.
2. Tighten Task 4 validation so the evaluation better supports claims about generalization.
3. Add a short table of final metrics copied directly from the notebook run.
4. Make the study-area choice explicit in the README and report so judges do not expect a full-CONUS implementation.
5. Be careful with wording: call the model a baseline pipeline, which is accurate and still credible.

These fixes would improve the project more than adding extra complexity.

## 10. Final Assessment

Yes, the code broadly meets the challenge criteria, especially for a hackathon project. It covers the full scope, uses the right datasets, gives interpretable outputs, and includes a working prediction pipeline. The strongest parts are the NDVI phenology analysis and the crop rotation mapping. The prediction model is a valid baseline. The main weakness is that the soil moisture anomaly section is not yet strong enough to present as fully rigorous if it depends on simulated fallback values.

So my direct assessment is: this is a credible submission, but the report and demo should be honest about what is strong, what is baseline, and what is still limited by data availability. If you present it that way, it will read as grounded and technically mature instead of overclaimed.
