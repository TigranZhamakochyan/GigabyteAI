# CropSmart NAFSI Track 1

This workspace contains a reproducible Jupyter notebook for the four required tasks in the CropSmart NAFSI Track 1 challenge.

## Files

- `CropSmart_NAFSI_Track1_Template.ipynb`: main notebook
- `REPORT_NOTES.md`: technical drafting notes for the team-written PDF report
- `requirements.txt`: Python dependencies

## Environment

Recommended Python: `3.11+`

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

## Run Order

1. Open `CropSmart_NAFSI_Track1_Template.ipynb`.
2. Run the notebook from top to bottom.
3. The first full run will download and cache CDL and SMAP rasters in `data_cache/`.
4. Re-runs will be much faster because cached files and NDVI profile CSVs are reused.

## Expected Outputs

- Optional benchmark table for `ExtraTrees`, `RandomForest`, and `XGBoost` if `xgboost` is installed
- `task1_ndvi_phenology.png`
- `task2_rotation_map.png`
- Inline Task 3 anomaly plots
- Inline Task 4 model evaluation plots

## Practical Notes


- Current live CropSmart `GetFileByFips` access for Iowa CDL appears to work for 2018+ years. The notebook is adjusted to that range so it runs against the live service without manual data backfilling.
- The notebook uses Iowa as the common study area for Tasks 1, 2, and 4.
- Task 3 analyzes the 2019 Iowa flooding window.
- The model is designed as a strong, interpretable baseline under hackathon time pressure.
- Before submission, run the notebook once end-to-end in the final environment and copy the final metrics into the team-written PDF report.
