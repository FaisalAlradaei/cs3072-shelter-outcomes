# Predicting Which Shelter Animals Are at Risk at Intake

**CS3072 – Data Science Using Python · Fall 2026 · Final Project**
**Team:** Faisal Yahya (S23208857) · Faisal Alburti (S24109180) · Abdulaziz Abduldaim (S241099314)

Can a shelter tell, on the day a cat or dog arrives, whether it is likely to leave alive? We use 23,622 cat and dog intakes from **Long Beach Animal Care Services (2017–2024)** to train a classifier that predicts a **non-live outcome** (euthanasia or death in care) using only information recorded at intake.

## Key results

| | Value |
|---|---|
| Final model | Random forest (chosen by 5-fold CV on 2017–2022) |
| Test set | 2023–2024 intakes (6,726 animals, never seen in training) |
| Test ROC AUC | **0.857** (baseline 0.50) |
| Test PR AUC | **0.624** (no-skill 0.16) |
| F1, at-risk class | 0.549 at threshold 0.5 · 0.566 at tuned threshold 0.55 |
| Most important predictor | Intake condition, far ahead of species, sex, age and intake type |
| Not important | Coat colour, location, day of week |
| Leakage check | Adding altered status + name raises AUC to 0.923, so they were excluded |

## Repository structure

```
.
├── report.ipynb          # Full report: text, code, figures (run top to bottom)
├── README.md             # This file + codebook
├── requirements.txt
├── data/
│   ├── longbeach_raw.csv     # Original data, unchanged
│   └── shelter_clean.csv     # Cleaned cats + dogs, written by report.ipynb
└── figures/                  # PNGs written by report.ipynb
```

## How to reproduce

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace report.ipynb
```

Or open `report.ipynb` in Jupyter and choose **Kernel → Restart & Run All**. A full run takes about 1–2 minutes. All randomness is fixed with `random_state=42`.

## Data source

City of Long Beach Animal Care Services intake and outcome records (City open-data portal), as redistributed by TidyTuesday on 2025-03-04:
<https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-03-04>

Not from Kaggle, and not used in any course lab or homework.

## Codebook

### Raw file: `data/longbeach_raw.csv` (29,787 rows × 22 columns; one row per intake, all species)

| Variable | Type | Description |
|---|---|---|
| `animal_id` | string | Shelter ID for the animal |
| `animal_name` | string | Name; `*` prefix = name given by shelter staff; blank = no name |
| `animal_type` | categorical | cat, dog, bird, wild, rabbit, reptile, etc. |
| `primary_color` / `secondary_color` | categorical | Coat colours |
| `sex` | categorical | Male, Female, Neutered, Spayed, Unknown |
| `dob` | date | Date of birth (often estimated) |
| `intake_date` | date | Date the animal arrived |
| `intake_condition` | categorical | Staff assessment on arrival (normal, ill/injured mild–severe, under age/weight, behaviour, etc.) |
| `intake_type` | categorical | stray, owner surrender, confiscate, quarantine, wildlife, etc. |
| `intake_subtype` | categorical | otc (over the counter), field, trap, police, etc. |
| `reason_for_intake` | categorical | Owner's reason for surrender (93% missing) |
| `outcome_date` | date | Date the stay ended |
| `crossing` | string | Approximate address where found |
| `jurisdiction` | categorical | City the animal came from |
| `outcome_type` / `outcome_subtype` | categorical | adoption, rescue, transfer, euthanasia, died, etc. |
| `latitude` / `longitude` | float | Location found |
| `outcome_is_dead` / `was_outcome_alive` | boolean | Outcome flags |
| `geopoint` | string | "lat, long" |

### Analysis file: `data/shelter_clean.csv` (23,622 rows; cats and dogs only)

| Variable | Role | Type | Description / cleaning |
|---|---|---|---|
| `at_risk` | **outcome** | binary | 1 = did not leave alive (euthanasia, died); 0 = left alive. Mean 0.16 |
| `animal_type` | predictor | categorical | cat / dog |
| `sex_simple` | predictor | categorical | Male / Female / Unknown (Neutered→Male, Spayed→Female, to avoid leakage) |
| `primary_color` | predictor | categorical | Top 12 colours + `other` |
| `has_secondary_color` | predictor | binary | 1 if a secondary colour is recorded |
| `intake_condition` | predictor | categorical | Typos fixed (`ill moderatete` → `ill moderate`), spacing normalised |
| `intake_type` | predictor | categorical | Top 7 + `other` |
| `intake_subtype` | predictor | categorical | Top 10 + `other`; missing → `unknown` |
| `jurisdiction` | predictor | categorical | Top 6 + `other` |
| `age_years` | predictor | continuous | (intake_date − dob) / 365.25; negative or >25 set to missing (3.4% missing) |
| `intake_month` | predictor | discrete | 1–12 |
| `intake_dow` | predictor | discrete | 0 = Monday … 6 = Sunday |
| `latitude` / `longitude` | predictor | continuous | Points outside 33.6–34.1 N, 117.9–118.4 W set to missing |
| `animal_id`, `intake_date`, `intake_year`, `outcome_type` | ID / info | — | Not used as predictors; `intake_year` defines the train/test split |
| `sex_raw`, `has_name` | leakage check only | categorical / binary | Original sex field and name flag; **not** used in the main model |

**Exclusions:** non-cat/dog species; rows with no outcome; outcome codes `missing`, `duplicate`, `disposal` (record-keeping, not real outcomes).

## Team contributions

| Member | Main contributions |
|---|---|
| Faisal Yahya (S23208857) | Dataset choice, data cleaning, exploratory analysis, introduction and data sections |
| Faisal Alburti (S24109180) | Modelling pipeline, cross-validation, model comparison, results section |
| Abdulaziz Abduldaim (S241099314) | Interpretation (permutation importance, PDP), leakage check, threshold, discussion |
