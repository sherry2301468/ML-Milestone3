# KH6001CMD Machine Learning – Final Submission

**Student:** Sherif Hafez | **TKH Student ID:** SH2301468

**Problem:** predicting 30-day hospital readmission of diabetic patients (binary classification).

**Dataset:** Diabetes 130-US Hospitals for Years 1999-2008, UCI Machine Learning Repository (ID 296)
URL: https://archive.ics.uci.edu/dataset/296
The file `diabetic_data.csv` from that page is included in this repository.

**Personalisation:** stratified 80% subsample of patients, `random_state = 2301468` (the digits of TKH ID SH2301468).
Fingerprint of the selected patients (SHA-256, printed in the notebook): `159456edbd794ca8...`

## Files
- `ML_Final_SH2301468.ipynb` – the single final notebook (data preparation, models, tuning, evaluation, and the AI-baseline comparison), saved with all outputs.
- `diabetic_data.csv` – the dataset.

## To run
Keep `diabetic_data.csv` in the same folder as the notebook and Run All (about 25–35 minutes on a laptop).
Python 3 with numpy, pandas, scipy, scikit-learn, matplotlib, seaborn, joblib and threadpoolctl.
Results were produced with numpy 2.4.4, pandas 3.0.2 and scikit-learn 1.8.0; other versions can change the third decimal place.
