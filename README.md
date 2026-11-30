
# 💳 Credit Card Fraud Detection — Analytics & Monitoring Platform

End-to-end analytics pipeline for credit-card fraud detection, built with **Dataform on BigQuery** and visualized in **Looker Studio**.
The project transforms raw transaction and ML-prediction data into business-ready marts, and surfaces them through a two-page dashboard: one for the **fraud operations team**, and one for **ML model monitoring**.

---

## 📌 Project Overview

Fraud detection models are only as valuable as the operational layer around them. A model can produce a probability score for every transaction, but without a governed data layer and a clear dashboard, nobody knows *which* alerts to work on first, *where* the model is failing, or *how much money* was actually saved.

This project closes that gap by delivering:

1. **A modeled data layer** — raw transactions and model scores cleaned, enriched and aggregated into analytics-ready tables (Dataform / BigQuery).
2. **An operational dashboard** — a prioritized alert queue, merchant/category risk rankings, and time-based risk patterns for the fraud review desk.
3. **A model-monitoring dashboard** — Recall, Precision, F1, confusion matrix and failure analysis, calculated **exclusively on the holdout set** to avoid optimistic, leaked metrics.

### Business Goals
- Reduce **financial exposure** by surfacing high-probability fraud in a ranked work queue.
- Reduce **customer friction** by tracking false-alarm volume, not just detection rate.
- Enable **data-driven staffing** of the fraud desk using hour × weekday risk patterns.
- Provide **continuous model governance** — detect degradation before it costs money.

---

## 🛠️ Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| Data Warehouse | **Google BigQuery** | Storage and compute for all transformation layers |
| Transformation / Orchestration | **Dataform** | SQLX models, dependency graph, assertions, scheduled runs |
| Version Control | **Git / GitHub** | Source of truth for all Dataform code |
| BI & Visualization | **Looker Studio** | Two-page interactive dashboard with cross-filtering |
| ML Scoring | Model output table | `fraud_probability`, `predicted_is_fraud` per transaction |

---

## 🧱 Data Architecture
Raw transactions ─┐

├─► staging ─► intermediate ─► marts ─► Looker Studio

Model predictions ─┘

### Layers

**`staging/`** — 1:1 with source tables. Type casting, column renaming, basic cleaning. No business logic.

**`intermediate/`** — Joins transactions with model predictions and enriches each row with derived analytical dimensions:
- `trans_hour`, `Day Name` — temporal risk dimensions
- `Amount Bucket`, `Time Bucket` — behavioral bucketing
- `customer_age_group` — demographic segmentation
- `model_risk_level` — probability banded into `CRITICAL` / `HIGH` / `MEDIUM` / `LOW`
- `prediction_outcome` — classification result: `TP` / `FP` / `FN` / `TN`

**`marts/`** — Final consumption layer, directly connected to Looker Studio:

| Table | Grain | Purpose |
|---|---|---|
| `rpt_transactions_scored` | One row per transaction | Master fact table — alert queue, geo analysis, behavioral breakdowns |
| `rpt_confusion_matrix` | actual_label × predicted_label | Pre-aggregated confusion matrix for model evaluation |
| `agg_daily_fraud` | One row per day | Lightweight trend table for fast time-series rendering |
| `agg_merchant_risk` | One row per merchant | Merchant-level fraud rate, volume and risk classification |
| `agg_category_risk` | One row per category | Category-level risk vs. volume analysis |

### Key Design Decisions

- **Pre-aggregated tables for trends.** Time-series and ranking charts read from small `agg_*` tables instead of the full transaction fact table — dashboard load time drops from seconds to instant.
- **`INSUFFICIENT_DATA` risk level.** Merchants with too few transactions are explicitly labeled and excluded from risk rankings, preventing "3 transactions, 50% fraud rate" statistical noise.
- **`is_eval_set` flag.** Every row is marked as train or holdout. All model-performance metrics filter on holdout only — otherwise the model is being graded on data it already memorized.
- **`prediction_outcome` computed in the warehouse**, not in the BI tool — guaranteeing a single consistent definition of TP/FP/FN/TN across every chart and every consumer.

---

## 📊 The Dashboard

### Page 1 — Fraud Operations Overview
**Audience:** fraud review desk, operations managers.

| Section | Visualization | What it answers |
|---|---|---|
| Controls | Date range + category / state / risk level drop-downs (report-level) | "Show me only my slice of the business" |
| KPI row | 6 scorecards with period-over-period comparison | Volume, confirmed frauds, fraud rate, exposure, prevented loss, open alerts |
| Fraud Over Time | Time-series combo + trendline | Is fraud increasing? More cases, or more expensive cases? |
| Hour × Weekday | Pivot heatmap | When exactly should the review desk be reinforced? |
| Top 15 Risky Merchants | Table with bars + conditional formatting | Which merchants require investigation or blocking? |
| Category Risk | Scatter (volume × fraud rate × avg amount) | Which categories are both high-risk *and* high-volume? |
| Geographic Map | Geo chart by `customer_state` | Where is fraud geographically concentrated? |
| Behavioral Analysis | 2 bar charts (amount bucket, age group × time bucket) | What is the profile of a fraudulent transaction? |
| **Priority Alert Queue** | Table, sorted by `fraud_probability` desc | **The actual work queue** — which transaction to review next |

**Cross-filtering is enabled on all charts**, turning the report into an investigation tool: clicking a category instantly filters the merchant table, the heatmap and the alert queue. The merchant table also supports **drill-down** from `merchant` → `category`.

### Page 2 — Model Health (ML Monitoring)
**Audience:** data scientists, risk management.

All visuals on this page apply a saved filter — **`Holdout Only` (`is_eval_set = true`)**.

| Section | Visualization | What it answers |
|---|---|---|
| Model KPI row | 5 scorecards with alert thresholds | Recall, Precision, F1, false-alarm count, missed fraud ($) |
| Confusion Matrix | Pivot table with heatmap | Where exactly do predictions and reality diverge? |
| Performance over time | Time series | Is the model degrading (drift)? |
| Failure analysis | Pivot heatmap: category × prediction_outcome (% of row) | Which categories does the model systematically miss? |
| Top Missed Frauds | Table filtered to `prediction_outcome = FN` | The data scientist's concrete to-do list — money that leaked through |
| Probability Distribution | Stacked bars by probability bin, log Y-axis | Is the model confident, or constantly undecided? |

> **Why Accuracy is deliberately excluded:** with ~99.4% legitimate transactions, a model that always predicts "not fraud" scores 99.4% accuracy while being completely worthless. Accuracy is not displayed anywhere in this project.

---

## 📐 Key Metric Definitions

**Fraud Rate %**
SUM(is_fraud) / COUNT(trans_num)

**Recall (Detection Rate)**— of all real frauds, how many were caught
TP / (TP + FN)

**Precision**— of all alerts raised, how many were real
TP / (TP + FP)

**F1 Score**— harmonic mean of Precision and Recall
2 * TP / NULLIF(2 * TP + FP + FN, 0)

**Money Saved** → amount of transactions correctly flagged (TP)
**Money Missed** → amount of frauds the model failed to flag (FN)

**F1 interpretation in this domain:** `0.70–0.85` = good · `0.60–0.70` = acceptable · `< 0.60` = requires intervention.
A low F1 never tells you *which* side broke — always read Precision and Recall alongside it.

---

## 🚀 Getting Started

**1. Clone the repository**

git clone  <repository-url>

cd  <repository-folder>

**2. Install Dataform CLI (if running locally**)

npm i -g @dataform/cli

**3. Configure credentials for BigQuery**

dataform init-creds bigquery

**4. Validate the project compiles and the dependency graph is valid**

dataform compile

**5. Run the full pipeline**

dataform run

Run a single model and everything downstream of it

dataform run --actions rpt_transactions_scored --include-dependents


Environment settings (GCP project, dataset names, location) are defined in `workflow_settings.yaml` / `dataform.json`.

---

## 📁 Repository Structure
definitions/
├── sources/ # declarations of raw source tables
├── staging/ # cleaned 1:1 staging models
├── intermediate/ # joins + derived analytical dimensions
├── marts/ # rpt_* and agg_* tables consumed by Looker Studio
└── assertions/ # data quality tests (uniqueness, non-null, value ranges)
includes/ # reusable JS constants and SQL helpers
workflow_settings.yaml


---

## ✅ Data Quality

Dataform assertions guard the pipeline:
- Uniqueness of `trans_num` in the fact table
- Non-null checks on `fraud_probability`, `is_fraud`, `predicted_is_fraud`
- `fraud_probability` constrained to the `[0, 1]` range
- Referential consistency between transactions and model scores

Failing assertions stop the downstream run, preventing corrupted data from reaching the dashboard.

---

## 🔭 Future Work

- Daily scheduled Dataform release + workflow configuration
- Model drift alerting (notify when Recall drops below threshold)
- Feature-level analysis to explain *why* specific FN cases were missed
- Feedback loop: write fraud-desk review outcomes back into the warehouse as new labels
````
