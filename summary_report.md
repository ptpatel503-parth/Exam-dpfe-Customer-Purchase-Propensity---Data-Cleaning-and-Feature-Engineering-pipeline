# Summary Report — Ride-Hailing Data Preprocessing

**Objective:** Prepare ride-hailing booking, rider and city-zone data for downstream demand analytics and predictive modelling.

**Data sources:** `riders.csv` (CSV), `trips.json` (JSON) and `city_zones.sql` (SQL). The assignment screenshots identify these inputs, but the original datasets were not attached. Therefore, this project package uses synthetic demonstration records; the final results must be regenerated after replacing them with the instructor-provided data.

**Methodology:** The workflow loads all three formats, inspects the first records, schema, missing values, duplicates and invalid values, then removes duplicate and implausible records. Numeric missing values are handled using mean imputation for general numeric attributes and KNN imputation for trip duration, distance and fare. Categorical nulls use the most-frequent category. Fare and distance anomalies are detected using Z-scores; trip-duration anomalies use the IQR rule. Extreme numeric values are capped through winsorization, with highly anomalous distance observations filtered.

Datetime values are converted into hour, day-of-week and month. Gender is label encoded; payment mode and zone are one-hot encoded; traffic level is ordinal encoded (Low=0, Medium=1, High=2). Customer ride frequency is binned into Low/Medium/High. Fare and distance receive log transforms, while duration receives a square-root transform. Both StandardScaler and MinMaxScaler outputs are retained in separate columns. Engineered features include average ride distance, average ride fare, peak-hour indicator, days since signup, cancellation rate and surge indicator.

**Observations:** The sample source data intentionally includes missing values, duplicates and invalid examples so that cleaning steps can be demonstrated. The generated output contains merged trip, rider and zone attributes plus encoded, transformed and scaled features. Refer to `outputs/preprocessing_summary.csv` for the generated sample run's counts.

**Conclusion:** The pipeline demonstrates a reproducible route from raw CSV/JSON/SQL inputs to a model-ready trip-level dataset. For predictive modelling, scalers and imputers should be fitted on training data only to prevent data leakage. Synthetic-data results are illustrative, not real-world ride-hailing findings.
