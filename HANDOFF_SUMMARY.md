# ASHRAE Energy Prediction III - Handoff Summary

## Purpose

This folder contains an end-to-end modeling investigation for the Kaggle
ASHRAE Energy Prediction III competition. The target is `meter_reading`,
predicted for four meter types:

- Meter 0: Electricity
- Meter 1: Chilled water
- Meter 2: Steam
- Meter 3: Hot water

The evaluation metric is RMSLE, so the models predict
`log1p(meter_reading)` and convert predictions back with `expm1`, clipped to
nonnegative values.

The main experiment log is [ashrae.ipynb](./ashrae.ipynb). It contains 304
cells covering data inspection, feature engineering, validation, model
training, test inference, Kaggle submissions, and presentation figures. The
notebook's latest documented experiment is V17. `ashrae.html` is an exported
notebook artifact and may not include the latest experiments.

## Input data and scale

The notebook requires the original Kaggle competition tables. They are not
included in this five-file upload folder; download them from the competition
after reviewing its rules and place them beside the notebook:

- `train.csv`: 20,216,100 labeled 2016 observations.
- `test.csv`: 41,697,600 test observations covering 2017-2018.
- `building_metadata.csv`: building attributes such as site, use, floor area,
  year built, and floor count.
- `weather_train.csv` and `weather_test.csv`: site/timestamp weather data.
- `sample_submission.csv`: the required `row_id,meter_reading` submission
  schema.

The notebook:

1. Verifies the six input CSVs.
2. Loads small tables and sample training rows for inspection.
3. Checks columns, dtypes, dates, missingness, categories, and numeric ranges.
4. Merges train/test observations with building metadata and weather using
   `building_id`, `site_id`, and timestamp-related keys.
5. Handles missing building/weather values and reduces memory usage.
6. Adds calendar features: hour, day of week, month, weekend, and related
   time encodings.
7. Uses chronological validation rather than random splitting:
   - Main validation: train January-September 2016, validate October-December
     2016.
   - Additional consistency check: train January-June, validate July-September.

The later V5 pipeline reports 348K zero/spike anomalies cleaned from the
training data. After cleaning, the full usable modeling set is reported as
19,868,172 rows.

## Model progression and results

Lower RMSLE is better. Local validation numbers are not automatically Kaggle
scores.

| Version | Main approach | Local Q4 2016 RMSLE | Public LB | Private LB | Outcome |
|---|---|---:|---:|---:|---|
| V1 | One global LightGBM model, 18 features, 1,000 rounds | 1.25059 | 1.350 | 1.419 | Baseline |
| V3 | Original model for electricity; cyclical-month model for other meters | 1.13348 | - | - | Good Q4 improvement, failed extra time split |
| V4 | Tuned global LightGBM, 1,093 rounds | 1.24689 | - | - | Small improvement only |
| V5 | Four dedicated meter models, anomaly cleaning and weather engineering | 1.08415 | 1.183 | 1.452 | Major local/public improvement |
| V6 | Five-fold/full-year OOF approach | 0.612996 | 1.225 | 1.477 | Invalid/leaky validation; rejected |
| V7 | Static median-style approach | 1.10146 | - | - | Worse than V5 |
| V8 | Log-space 50/50 blend of V5 and a diverse model family | 1.07837 | 1.177 | 1.446 | Improved over V5 |
| V9 | Log-space 3-way blend: 0.30 V5 + 0.30 V8 + 0.40 V9 Extra-Trees | 1.07421 | **1.171** | **1.437** | Champion at that stage |
| V10 | 28 features with thermodynamic variables and meter-specific 4-way weights | 1.06804 | 1.181 | 1.454 | Local overfit; not selected |

### Baseline

The first submission used 18 features and a global LightGBM model trained on
January-September for validation, then all 20,216,100 2016 rows for the
submission model. The saved report is
`outputs/First_submission__result.txt`. The generated submission artifact in
this folder is `outputs/1st_submission.csv` (the report refers to an older
name, `outputs/submission.csv`).

Baseline meter-level Q4 RMSLE:

- Electricity: 0.75171
- Chilled water: 1.78968
- Steam: 1.62035
- Hot water: 1.80468

The constant baseline was 2.10349 overall, so LightGBM reduced error
substantially.

### V3 and V4 lessons

V3 improved Q4 validation from 1.25059 to 1.13348, mainly by improving
chilled water, steam, and hot water. However, the extra July-September check
degraded to 1.09335 versus the original 1.04604, so the cyclical-month
change was not considered robust.

V4 was a small tuning change. It improved Q4 to 1.24689 and the July-September
check from 1.04604 to 1.04360, but it was not the main breakthrough.

### V5 breakthrough

V5 trains one LightGBM regressor per meter type, with meter-specific early
stopping/boosting rounds:

- Electricity: 433 rounds, RMSLE 0.62611
- Chilled water: 223 rounds, RMSLE 1.51195
- Steam: 420 rounds, RMSLE 1.42497
- Hot water: 227 rounds, RMSLE 1.74510

Overall V5 RMSLE was 1.08415, an improvement of 0.16644 over the baseline.
This was associated with cleaning zero/spike anomalies, richer weather
processing/features, and separate models for the very different meter
distributions.

### V6 leakage warning

V6 produced an apparently exceptional 0.612996 RMSLE using a five-fold/full
year OOF-style setup. The notebook and `validation_comparison_v6.csv`
identify this as leaked/invalid for the intended chronological evaluation.
Its leaderboard results (1.225 public, 1.477 private) confirmed that the
local score was not trustworthy. Do not use V6 as a benchmark for model
selection.

### V8 and V9 ensembles

V8 introduced a diverse second model family and blended predictions in log
space. The 50/50 blend improved overall validation to 1.07837. V9 added an
Extra-Trees-style LightGBM family and used:

```text
log1p(prediction) =
    0.30 * log1p(V5)
  + 0.30 * log1p(V8_diverse)
  + 0.40 * log1p(V9_extra_trees)
```

The V9 overall Q4 validation score was 1.07421. At that stage, the V9 3-way
submission was the best observed Kaggle submission, scoring 1.171 public and
1.437 private. The later V13, V16, and V17 results are summarized below.

### V10 thermodynamic experiment

V10 added five physical features:

- `cooling_degree_hours = max(air_temperature - 18.3, 0)`
- `heating_degree_hours = max(18.3 - air_temperature, 0)`
- `temp_dew_spread`
- `temp_trend_3h`
- `temp_trend_24h`

This created a 28-feature model. A simplex search selected different
V5/V8/V9/V10 weights per meter. The selected weights were:

- Electricity: `(0.25, 0.00, 0.20, 0.55)`
- Chilled water: `(0.00, 0.20, 0.70, 0.10)`
- Steam: `(0.70, 0.20, 0.00, 0.10)`
- Hot water: `(0.65, 0.00, 0.35, 0.00)`

This reduced Q4 validation to 1.06804, but the full test submission worsened
to 1.181 public and 1.454 private. The correct conclusion is classic
validation/leaderboard divergence: the V10 optimization overfit the 2016 Q4
validation slice and did not generalize to 2017-2018.

## Later experiments: V11-V17

The notebook continues beyond the V1-V10 experiments summarized above.
V11/V12 explored dual-period validation, weather-time alignment, and model
round selection. V13 introduced the aligned-weather pipeline used as the
control for subsequent experiments. The table below reports the pooled
chronological Q3 and Q4 RMSLE for the later experiments; these are not the
single Q4 scores shown in the V1-V10 table. Lower is better.

| Version | Main change | Local Q3+Q4 RMSLE | Public LB | Private LB | Outcome |
|---|---|---:|---:|---:|---|
| V13 | Weather-time alignment with the pooled three-family model pipeline | 1.045323 | 1.168 | 1.434 | New control; improved over the prior aligned-weather replay |
| V14 | Site- and meter-specialized models | 1.057414 | - | - | Worse than V13 |
| V15 | Two-stage occurrence/positive-usage models for thermal meters | 1.053874 | - | - | Worse than V13 |
| V16 | 75/25 log-space blend for chilled water | 1.043360 | 1.167 | 1.433 | Improved over V13 |
| **V17** | Lower training weights on qualifying electricity zero runs | **1.041553** | **1.163** | **1.431** | **Best recorded local and leaderboard results** |

V16 blends V13 and V15 chilled-water predictions at 75/25 in `log1p` space;
the other meters use V13 predictions. V17 starts from V16 and changes only
electricity predictions. In the 2016 fitting data, an electricity stretch is
flagged when it contains at least 48 consecutive hourly zero readings and is
bracketed in the same building by at least 24 consecutive positive readings
on each side. Flagged training observations retain their original target but
receive a sample weight of 0.25. Validation observations are unchanged.
Electricity is predicted by the V5, V8-diverse, and V9-Extra-Trees LightGBM
families using a fixed 30/30/40 log-space blend; the chilled-water, steam, and
hot-water predictions are retained from V16.

V17 improved the combined Q3+Q4 backtest from 1.043360 (V16) to 1.041553.
The notebook records Kaggle scores of 1.163 public and 1.431 private for V17,
compared with 1.167 and 1.433 for V16. The leaderboard and local backtest
both favored V17, but these results do not remove the need for additional
time-based validation when testing future changes.

## Generated output artifacts

The paths below refer to artifacts produced in the full local workspace.
Model checkpoints, submissions, validation reports, and figures are not
included in this five-file upload folder.

### Submission files

- `outputs/1st_submission.csv`: initial baseline submission.
- `outputs/submission_v4.csv`: V4 full-year submission.
- `outputs/submission_v5.csv`: V5 dedicated-meter submission.
- `outputs/submission_v5_chilled_zeroed.csv`: V5 variant with chilled-water
  post-processing.
- `outputs/submission_v6.csv`: invalid/leaky V6 experiment submission.
- `outputs/submission_v8_blend.csv`: V8 2-way blend.
- `outputs/submission_v9_3way_blend.csv`: V9 champion 3-way blend.
- `outputs/submission_v10_4way_blend.csv`: V10 thermodynamic 4-way blend,
  rejected because leaderboard performance was worse.
- `outputs/v12_inline/submission_v12_fixed.csv`: V12 fixed-round submission.
- `outputs/v13_alignment/final_submission/`: V13 aligned-weather submission.
- `outputs/v16_chilled_blend/submission_v16_chilled_75_25.csv`: V16 submission.
- `outputs/v17_electricity_zero_runs/final_submission/`: V17 submission and
  associated model artifacts.

All submission files use `row_id,meter_reading`; the notebook validates row
coverage, uniqueness, finite values, and nonnegative predictions. Test
inference is performed in batches, generally 1,000,000 rows at a time, to
avoid loading all predictions into memory at once.

### Model/checkpoint files

- `outputs/ashrae_lightgbm_full_2016.joblib`: baseline full-year model.
- `outputs/ashrae_lightgbm_v4_full_2016.joblib`: V4 full-year model.
- `outputs/ashrae_lightgbm_v5_full_2016.joblib`: V5 model family.
- `outputs/ashrae_lightgbm_v8_div_full_2016.joblib`: V8 diverse family.
- `outputs/ashrae_lightgbm_v9_et_full_2016.joblib`: V9 Extra-Trees-style
  family.
- `outputs/ashrae_lightgbm_v10_thermo_full_2016.joblib`: V10 thermodynamic
  family.
- `outputs/ashrae_v3_validation.joblib`,
  `ashrae_v5_validation.joblib`, `ashrae_v8_div_validation.joblib`,
  `ashrae_v9_et_validation.joblib`, and `ashrae_v10_thermo_validation.joblib`:
  validation checkpoints.
- `outputs/ashrae_v6_5fold_models.joblib`: V6 experiment, retained for
  diagnosis but not a valid model-selection reference.
- `outputs/resume_before_v4.joblib`: intermediate recovery/checkpoint file.

### Numeric reports

- `outputs/baseline_meter_errors.csv`: baseline error by meter.
- `outputs/lightgbm_v1/meter_performance.csv` and
  `model_comparison.csv`: baseline-vs-constant comparisons.
- `outputs/validation_comparison_v3.csv` through
  `validation_comparison_v10.csv`: model and ensemble scorecards.
- `outputs/*_july_september_check.csv/txt`: the additional time-split
  robustness checks.
- `outputs/First_submission__result.txt`,
  `v3_validation_summary.txt`, `v4_full_training_summary.txt`,
  `v4_submission_summary.txt`, and `v5_validation_summary.txt`: narrative
  experiment reports.

### Figures

`outputs/presentation_figures/` contains PNG figures covering model
progression, meter-level results, validation diagnostics, and leaderboard
comparisons. Additional figures and reports are saved in version-specific
folders, including `V13_presentation_figures/` and `outputs/v12_inline/`.

## Historical conclusion through V10

At the end of the V1-V10 experiments, V9 was the strongest leaderboard model:

```text
Champion = 0.30 * V5 + 0.30 * V8_diverse + 0.40 * V9_ExtraTrees
```

V9 scored 1.171 public / 1.437 private. The later V13-V17 experiments
supersede it as the current benchmark. V3 and V10 also show that improvements
on one temporal slice can fail on the actual future years.

## Historical recommendations from the V1-V10 work

1. Preserve the chronological design and avoid V6-style leakage.
2. Start from the V9 pipeline/checkpoints rather than retraining the
   rejected V10 blend blindly.
3. Add a second or rolling time validation split before accepting any new
   feature or ensemble weight.
4. Compare changes separately for all four meters; chilled water and hot
   water remain the hardest groups.
5. Keep all ensemble operations in log space and validate the final
   `expm1`/nonnegative output handling.
6. Reuse the existing batch inference and checkpoint structure because the
   test set has 41.7 million rows.

## Current conclusion and next steps

V17 is the best recorded submission in this folder: a public RMSLE of 1.163
and private RMSLE of 1.431. It builds on the V13 aligned-weather pipeline,
the V16 chilled-water blend, and the targeted electricity zero-run weighting.
For future experiments, preserve chronological validation, keep Q3 and Q4
results separate as well as pooled, and check per-meter effects before
accepting a change. Continue validating prediction finiteness, nonnegative
values, row IDs, and submission row order.
