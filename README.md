# Predicting and Segmenting Healthcare Appointment No-Shows

CSC 6740 Data Mining course project (Mahua Mahua, Georgia State University).
Classification, association rules and clustering on the public **Medical Appointment No-Shows** dataset (Vitória, Brazil, 2016).

![Pipeline](figures/pipeline_flow.png)

## Problem

About 1 in 5 outpatient appointments (20.2 %) is missed. Missed slots waste clinic capacity and delay care for other patients. The project answers three questions:

| | Question | Method |
|---|---|---|
| RQ1 | Who is likely to miss an appointment? | Six classifiers, SMOTE, grid search |
| RQ2 | Which combinations of factors lead to no-shows? | FP-Growth association rules |
| RQ3 | Which patient groups need which intervention? | K-Means segmentation and strategies |

## Key results

- **Best model:** XGBoost on the top 9 features. Validation F1 0.449, test recall 0.792, test ROC-AUC 0.733. The train–validation F1 gap is 0.001, so there is no overfitting.
- **Waiting time dominates:** same-day appointments are missed 4.6 % of the time, waits of 30+ days 33.0 %.
- **Top rule:** age 19–30 with a wait of 30+ days has a 40.3 % no-show rate (lift 2.0).
- **Health flags are an age effect:** their apparent protective effect largely disappears within an age band.
- **Segments:** 9 K-Means clusters (new patients k = 4, returning k = 5) merge into 7 action segments. The 4 high-risk segments hold 34.9 % of patients but 56.6 % of all no-shows.

| Model | F1 train | F1 val. | F1 test | Recall | AUC |
|---|---|---|---|---|---|
| LR (no SMOTE) | 0.090 | 0.090 | 0.089 | 0.048 | 0.728 |
| LR + SMOTE | 0.435 | 0.435 | 0.431 | 0.771 | 0.714 |
| Random forest | 0.454 | 0.443 | 0.443 | 0.770 | 0.728 |
| XGBoost (17 features) | 0.447 | 0.444 | 0.447 | 0.787 | 0.731 |
| Decision tree | 0.448 | 0.445 | 0.438 | 0.793 | 0.724 |
| KNN | 0.449 | 0.429 | 0.433 | 0.696 | 0.717 |
| **XGBoost (top 9)** | **0.450** | **0.449** | **0.444** | **0.792** | **0.733** |

## Methodology

1. **Cleaning:** 110,527 rows, 13 invalid rows removed (impossible age or negative wait), leaving 110,514.
2. **Feature engineering:** waiting time and buckets, patient history built only from *earlier* visits (no leakage), new vs returning, age groups.
3. **Outliers:** IQR capping of `wait_days` (37.5 days).
4. **Classification:** stratified 80/20 split; SMOTE applied *inside* each CV fold; 3-fold grid search on F1; model chosen on **validation** F1; test set used once. Permutation importance selects the top 9 features.
5. **Pattern discovery:** FP-Growth (min support 0.005, max length 4), rules ending in no-show with confidence ≥ 0.2 and lift ≥ 1.2.
6. **Segmentation:** separate K-Means for new (62,294) and returning (24,377) patients with a 60-day look-back; clusters merged into action segments with risk tiers.

## Repository contents

```
No_Show_Medical_Appointment_Prediction/
├── notebooks/noshow_pipeline.ipynb
├── report/IEEE_NoShow_Report.docx
├── slides/NoShow_presentation.pptx
├── figures/
│   ├── pipeline_flow.png
│   ├── train_vs_validation.png
│   ├── xgboost_importance.png
│   └── cluster_noshow_rates.png
├── data/                  (empty; dataset not committed)
├── requirements.txt
├── .gitignore
└── README.md
```

| File | What it is |
|---|---|
| `notebooks/noshow_pipeline.ipynb` | The full pipeline, run top to bottom: data cleaning, feature engineering, EDA, IQR outlier capping, stratified split, six classifiers with SMOTE and grid search, train-vs-validation overfitting check, XGBoost feature importance, FP-Growth association rules, K-Means segmentation for new and returning patients, and the segment strategy table. Outputs are saved in the notebook. |
| `report/IEEE_NoShow_Report.docx` | 8-page IEEE conference-format report: abstract, introduction, related work, methods, problem formulation (14 equations), results, discussion, conclusion, summary table and 18 references. |
| `slides/NoShow_presentation.pptx` | 12-minute presentation deck (29 slides) covering the problem, data, EDA, models, rules and segments. |
| `figures/pipeline_flow.png` | Pipeline flow diagram used in the report and this README. |
| `figures/train_vs_validation.png` | Train vs validation accuracy and F1 for each model (overfitting check). |
| `figures/xgboost_importance.png` | XGBoost built-in and permutation feature importance. |
| `figures/cluster_noshow_rates.png` | No-show rate per K-Means cluster against the overall rate. |
| `data/` | Placeholder folder for the Kaggle CSV. The data is not redistributed. |
| `requirements.txt` | Python packages needed to run the notebook. |
| `.gitignore` | Keeps data files, checkpoints and virtual environments out of git. |

## Getting started

1. Clone the repository:

```bash
git clone https://github.com/mahua01/No_Show_Medical_Appointment_Prediction.git
cd No_Show_Medical_Appointment_Prediction
```

2. Download the data from Kaggle: <https://www.kaggle.com/datasets/joniarroba/noshowappointments>
3. Save the CSV as `data/Medical_no_show_dataset.csv`. The notebook reads this name, so edit the `read_csv` call if you keep the original `KaggleV2-May-2016.csv`.
4. Install the packages and open the notebook:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/noshow_pipeline.ipynb
```

Run the notebook from the repository root, or edit the data path in the first code cells so it points to `data/`.

## Limitations

One city and about six weeks of visits; no clinical, transport or time-of-day variables; SMOTE leaves probabilities uncalibrated and the 0.5 threshold is not cost-tuned; segment strategies are proposals that have not been tested in practice.

## Data and license

Data: Kaggle *Medical Appointment No Shows* (not redistributed here; follow the dataset's own terms). Add a license for the code before publishing.

## Acknowledgments

Thanks to the CSC 6740 instructor and teaching staff.
