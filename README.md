# ASHRAE - Great Energy Predictor III

This project contains an end-to-end exploration of the Kaggle **ASHRAE -
Great Energy Predictor III** competition. The goal is to predict building
energy use (`meter_reading`) from building, weather, and timestamp data.

Competition page: <https://www.kaggle.com/competitions/ashrae-energy-prediction>

## Competition overview

The training data contains hourly readings from 2016; the test data covers
2017-2018. Readings are provided for four meter types:

| Meter | Type |
|---:|---|
| 0 | Electricity |
| 1 | Chilled water |
| 2 | Steam |
| 3 | Hot water |

Submissions are evaluated using **Root Mean Squared Logarithmic Error
(RMSLE)**. The models therefore work with log-transformed readings and produce
non-negative predictions in the competition's required `row_id,meter_reading`
format.

## Current result

The latest experiment in the notebook is **V17**:

- Kaggle public RMSLE: **1.163**
- Kaggle private RMSLE: **1.431**
- Combined chronological Q3/Q4 validation RMSLE: **1.04155**

V17 starts from the V16 submission, keeps its chilled-water blend, and updates
electricity predictions using a three-family LightGBM ensemble. The experiment
reduces the fit weight for qualifying long electricity zero runs: at least 48
consecutive hourly zeros, bracketed by at least 24 consecutive positive
readings on each side. The notebook reports a V16 combined Q3/Q4 RMSLE of
1.04336, compared with 1.04155 for V17. Lower scores are better.

These are the results recorded in this project; leaderboard scores can depend
on the competition evaluation and are not a guarantee of future performance.

## Project contents

| Path | Description |
|---|---|
| `ashrae.ipynb` | Main notebook: data checks, feature engineering, chronological validation, experiments, and submission generation |
| `HANDOFF_SUMMARY.md` | Experiment history and results through V17 |
| `ashrae.html` | Exported notebook artifact; it may not include the latest experiments |
| `Data-science-2.pdf` | Supplementary PDF included with the project files |

The notebook documents later work beyond V10, including V13 weather-time
alignment, V14 site-specific modeling, V15 two-stage thermal-meter prediction,
V16 chilled-water blending, and V17 electricity zero-run weighting.

## Data required to run the notebook

The competition data and generated model/output files are not included in
this upload folder. Download the data from the Kaggle competition after
reviewing its rules, then place these six CSV files beside the notebook:
`building_metadata.csv`, `train.csv`, `test.csv`, `weather_train.csv`,
`weather_test.csv`, and `sample_submission.csv`.

The notebook processes over 20 million training rows and more than 41 million
test rows. Some submission-generation cells also expect model checkpoints or
intermediate submissions produced by earlier notebook cells. Generated
reports, checkpoints, predictions, and figures are not included here.

## Method at a glance

1. Join meter readings with building metadata and weather observations.
2. Clean and prepare data, align weather timestamps, and engineer weather,
   building, and calendar features.
3. Use chronological validation on 2016 data, including separate Q3
   (July-September) and Q4 (October-December) checks.
4. Train LightGBM models by meter and compare model families and blends.
5. Generate test predictions in chunks and check row order, row count,
   prediction validity, and the Kaggle submission schema.

The notebook also records unsuccessful experiments and validation/leaderboard
divergence. In particular, V6's very low local score was identified as
leakage-affected and should not be used as a model-selection benchmark.

## Running the notebook

Open `ashrae.ipynb` in Jupyter or Visual Studio Code with a Python environment
that includes the libraries used by the notebook, including pandas, NumPy,
scikit-learn, LightGBM, Matplotlib, and Seaborn. Run it from the project
directory so relative data and output paths resolve correctly.

The complete workflow is resource-intensive. Some inference steps process
the test data in chunks to control memory use.

## Data and GitHub publishing

The competition CSVs are large: `train.csv`, `test.csv`, and
`sample_submission.csv` each exceed 100 MB. The full local workspace also
generates large model and prediction artifacts. GitHub's regular Git workflow
rejects individual files above 100 MB; these data and generated files are
intentionally not included in this upload folder.

Before publishing, check the competition's data-use rules and consider
keeping the original data, model checkpoints (`.joblib`), prediction arrays,
and large submission CSVs out of the Git repository. Link to the Kaggle
competition for data access, and publish only selected reports and figures.
Use Git LFS or external storage only if appropriate for the data terms and
your storage limits.
