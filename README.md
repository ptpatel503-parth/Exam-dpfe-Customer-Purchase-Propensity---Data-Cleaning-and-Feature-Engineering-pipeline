# Exam-dpfe-Customer-Purchase-Propensity---Data-Cleaning-and-Feature-Engineering-pipeline
# Ride-Hailing Data Preprocessing & Feature Engineering

## Project objective
Create a complete preprocessing and feature-engineering workflow for ride-hailing trips, riders and city zones, producing a model-ready CSV for ride-demand analytics.

## Important dataset note
The assignment screenshots refer to `riders.csv`, `trips.json`, and `city_zones.sql`, but the actual source data files were not attached. The files in `data/` are **synthetic demonstration data** created to make the project runnable. Replace them with the official files before treating the results as actual findings.

## Project structure
- `main.ipynb` — step-by-step Python notebook.
- `data/riders.csv` — synthetic rider profile data.
- `data/trips.json` — synthetic trip booking and completion logs.
- `data/city_zones.sql` — SQL schema and sample city-zone rows.
- `outputs/final_prepared_rides_dataset.csv` — generated model-ready sample dataset.
- `outputs/preprocessing_summary.csv` — sample before/after quality summary.
- `summary_report.md` — concise theory, method and observations.
- `requirements.txt` — Python dependencies.

## Run
```bash
python -m pip install -r requirements.txt
jupyter notebook main.ipynb
```
Run notebook cells from top to bottom. It reads input files from `data/` and writes results to `outputs/`.

## Main methods
- Loading and inspection: CSV, JSON, SQL; head, info, missing values, duplicates and invalid records.
- Cleaning: duplicate removal, plausibility checks, mean imputation, most-frequent categorical imputation and KNN imputation for trip duration, distance and fare.
- Outliers: Z-score detection for fare/distance, IQR detection for duration, winsorization.
- Transformation: datetime parts, label encoding, one-hot encoding, ordinal encoding, frequency bins, log and square-root transforms.
- Scaling: StandardScaler and MinMaxScaler.
- Feature construction: average ride distance/fare, peak-hour flag, days since signup, cancellation rate and surge flag.
- Export: final prepared CSV and quality summary.

## GitHub
Create a new GitHub repository and upload this complete folder. The repository should include this README, notebook, data, outputs and summary report.
