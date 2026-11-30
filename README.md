# Mining EV Registration Patterns in Washington State

**Course:** COMP 596-003 — Data Mining, Fall 2026  
**Team:** Afsana Tasnim Juha, Mamata Joshi,  Prasanna Thapa

## Project Overview

This project examines electric vehicle registration patterns in Washington State. We follow the data mining process from data understanding and cleaning to exploratory analysis, pattern discovery, evaluation, and sensitivity analysis.

We use three distinct mining methods:

- Apriori association rule mining
- K-means clustering
- Isolation Forest anomaly detection

## Research Questions

1. Which combinations of manufacturer, vehicle type, and model-year group occur more frequently than expected under independence?
2. What ZIP-code fleet profiles emerge from sampled EV counts, vehicle-type composition, and average model year?
3. Which vehicles have unusual combinations of positive recorded range and model year within their vehicle type?
4. How does recorded electric range vary with model year for BEVs and PHEVs?

## Dataset

**Source:** Washington State Department of Licensing  
**Dataset:** [Electric Vehicle Population Data](https://data.wa.gov/Transportation/Electric-Vehicle-Population-Data/f6w7-q2d2)

| Data object | Size |
|---|---:|
| Original downloaded dataset | 299,705 records and 16 attributes |
| Random sample, seed 42 | 50,000 records |
| Washington records with valid ZIP codes | 49,873 |
| Washington ZIP codes in the sample | 509 |
| ZIP codes retained for clustering | 249 |
| Vehicles with positive range used for anomaly detection | 17,202 |

The sample is included in `data/raw/ev_sample_50k.csv`.

The original full file is not included. Regenerating the same sample requires the original 299,705-record snapshot, saved as `data/raw/ev_full.csv`. A newer download may produce different results even with the same random seed.

Attribute types, measurement scales, and data limitations are documented in `01_data_dictionary_audit.ipynb`.

## Data Preparation

The main preparation decisions were:

- Store postal codes as five-character strings.
- Retain Washington records with valid ZIP codes for mining.
- Treat zero electric ranges as unavailable rather than actual zero-mile ranges.
- Preserve the original range column and create `Electric Range Usable`.
- Retain ZIP codes with at least 30 sampled vehicles for the main clustering analysis.
- Log-transform vehicle counts and standardize clustering features.
- Create five-year model-year groups for association mining.
- Analyze BEVs and PHEVs separately for anomaly detection.

Average electric range was excluded from the final clustering features because range availability differs substantially by vehicle type and model year.

## Methods and Evaluation

| Method | Inputs | Evaluation |
|---|---|---|
| Apriori | Make, EV type, and five-year model-year group | Support, confidence, lift, and observed versus expected counts |
| K-means | Standardized log vehicle count, BEV percentage, and average model year | Silhouette, inertia, cluster sizes, interpretation, and seed stability |
| Isolation Forest | Model year and positive recorded range, separately by EV type | Review of flagged records, comparison with IQR, and seed stability |

Apriori uses 1% minimum support, at least 60% confidence, lift above 1, and itemsets of up to three items.

The main K-means result uses five clusters.

Isolation Forest uses 200 trees, a subsample size of 256, and seed 42. The main review threshold selects approximately the top 1% by anomaly score, including all ties at the cutoff.

## Main Results

- Apriori produced **45 directional rules** at the main settings.
- The highest-lift rule was **BEV + model years 2010–2014 → Nissan**, with lift **11.55** and 527 matching registrations.
- K-means summarized **249 ZIP codes** into five overlapping fleet profiles.
- The five-cluster silhouette score was **0.296**. Mean agreement across alternative random seeds was **0.937**, measured using adjusted Rand index.
- Isolation Forest flagged **77 BEVs and 149 PHEVs** at the main review threshold after including ties.

Anomaly flags identify unusual records. They do not establish that a record is incorrect or independently verified.

## Sensitivity Analysis

We examined three analytical decisions:

| Decision | Settings compared | Main finding |
|---|---|---|
| Apriori minimum support | 0.5%, 1%, and 2% | Rule counts were 69, 45, and 26 |
| Minimum sampled vehicles per ZIP | 30 and 10 | Cluster membership changed; shared-ZIP ARI was 0.515 |
| Isolation Forest review threshold | 0.5%, 1%, 2%, and 5% | Larger review budgets included more records; tied scores affected the counts |

These comparisons show how reported patterns depend on analytical choices. Retention under a fixed-score threshold does not establish robustness to a new sample.

## Repository Contents

| File or folder | Purpose |
|---|---|
| `00_make_sample.ipynb` | Create the reproducible sample from the original full dataset |
| `01_data_dictionary_audit.ipynb` | Describe attributes and audit the dataset |
| `02_data_quality_report.ipynb` | Investigate missing values, duplicates, suspicious values, and outliers |
| `03_preprocessing.ipynb` | Apply transformations and create initial features |
| `04_eda.ipynb` | Explore distributions, relationships, and candidate patterns |
| `05_prepared_dataset_and_methods_plan.ipynb` | Prepare final method inputs and document the methods plan |
| `06_Three_mining_methods_and_evaluations.ipynb` | Combined analysis and evaluation of the three mining methods |
| `06(1)_Apriori association rule.ipynb` | Separate Apriori analysis |
| `07_kmeans_zip_clustering.ipynb` | Separate K-means analysis |
| `08_isolation_forest_anomalies.ipynb` | Separate Isolation Forest analysis |
| `07_sensitivity_analysis(Apriori_method_Afsana).ipynb` | Apriori minimum-support sensitivity |
| `09_kmeans_sensitivity_zip_cutoff.ipynb` | ZIP-code cutoff sensitivity |
| `09_isolation_forest_sensitivity.ipynb` | Anomaly review-threshold sensitivity |
| `data/raw/` | Included vehicle sample |
| `data/processed/week09/` | Prepared mining inputs and metadata |
| `data/processed/mining/` | Saved cluster assignments and anomaly results |
| `data/processed/week13/` | Apriori sensitivity outputs (created when the Apriori sensitivity notebook runs) |
| `Project_Proposal.pdf` | Original project proposal |

The combined mining notebook and separate method notebooks contain overlapping analyses. They do not represent additional distinct methods.

The separate method notebooks write the same output files as the combined notebook. `07_kmeans_zip_clustering.ipynb` writes `zip_clusters_k5.csv`, and `08_isolation_forest_anomalies.ipynb` writes `isolation_forest_scores.csv` and `isolation_forest_top1pct.csv` to `data/processed/mining/`. Use the combined notebook (`06`) as the reference version.

## Setup

Clone the repository:

```bash
git clone https://github.com/Afsana-Tasnim-Juha/Data-Mining-Project-F26.git
cd Data-Mining-Project-F26
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
python -m pip install pandas numpy matplotlib scikit-learn jupyterlab ipykernel
```

Start JupyterLab from the repository root:

```bash
jupyter lab
```

Select the environment's Python kernel. Run notebook cells from top to bottom.

The package versions used during original data preparation are recorded in `data/processed/week09/preparation_metadata.json`. The installation command above does not pin those versions.

## Execution Order

### Reproduce the mining results using the included prepared data

1. Run `06_Three_mining_methods_and_evaluations.ipynb`.
2. Run `07_sensitivity_analysis(Apriori_method_Afsana).ipynb`.
3. Run `09_kmeans_sensitivity_zip_cutoff.ipynb`.
4. Run `09_isolation_forest_sensitivity.ipynb`.

The combined mining notebook creates the anomaly-score file used by the Isolation Forest sensitivity notebook.

### Review the full preparation process

Run notebooks `01` through `05` in order using the included sample. Run `00_make_sample.ipynb` only when the original full dataset is available.

The final saving cell in notebook `05` protects existing prepared files from being overwritten. It may raise `FileExistsError` when the generated metadata differs from the saved metadata, including software-version or file-hash differences. Review those differences before replacing any files. The included prepared inputs can be used directly for the mining analyses.

Run all notebooks with the repository root as the working directory so relative data paths resolve correctly.

## Limitations

- The dataset is a single registration snapshot. Model year is not a registration or sales year.
- Results come from one random sample.
- Electric range is unavailable for many recent BEVs.
- Clusters overlap and should be interpreted as descriptive summaries.
- Association rules were not tested for statistical significance.
- Verified anomaly labels are unavailable, so detection accuracy cannot be calculated.
- Sampled registration counts are not EV adoption rates.
- The findings describe associations and do not establish causation.


