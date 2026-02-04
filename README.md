# Digital Twin Prototype for Court Caseflow (Time to First Hearing)

This repository contains a lightweight **digital twin** prototype for a single judicial caseflow stage:  
**time from the initial act (case initiation) to the first hearing**.

The goal is to demonstrate how “digital twin thinking” can be applied in justice operations using:
1) **Monitoring** (KPI reporting)  
2) **Prediction** (a simple ML model approximating system behavior)  
3) **What-if simulation** (testing hypothetical interventions before rollout)

> Note: This is a research/experimental prototype, not a production decision system.

---

## What is the “digital twin” here?

In this project, a “digital twin” means a **data-driven representation** of a process that can:
- summarize current performance (median / p75 delays),
- estimate outcomes for new cases (time-to-first-hearing prediction),
- simulate policy levers (e.g., triage rules by claim amount or dispute type).

This is a **lightweight** twin: it uses case metadata only (no staffing/backlog/capacity logs).

---

## Data

The experiment uses an **anonymized** dataset of ~1,340 cases. IDs were modified to protect privacy.
Typical fields:
- urgency flag (YES/NO),
- legal basis of dispute (categorical),
- monetary amount (normalized to RSD),
- date of initial act,
- date of first hearing,
- derived target: days from initial act to first hearing.

**Important:** Raw datasets are not committed to this repo.

---

## Method (high level)

The notebook implements the following pipeline:
1. **Preprocessing**
   - type harmonization (dates, numeric amounts),
   - missing value handling,
   - one-hot encoding for categorical variables.
2. **Monitoring layer**
   - automated KPI report (median, p75, breakdowns by urgency and dispute type).
3. **Predictive layer**
   - Random Forest regression model,
   - interpretability via permutation importance.
4. **What-if simulation**
   - scenario KPIs (median and p75 of predicted delay) under hypothetical changes.

---

## Outputs

Depending on how you run the notebook, outputs may include:
- `digital_twin_v1_report.html` (KPI dashboard-style report)
- cleaned intermediate files (CSV)
- model metrics & feature importance tables
- scenario comparison tables (median/p75 across scenarios)

---

## Reproducibility

This project was executed in **Azure Machine Learning (notebooks + compute)**.
To rerun:
1) Open `analysis.ipynb`  
2) Upload your anonymized dataset to the workspace (or mount it)  
3) Update the input path in the notebook  
4) Run all cells

---

## Privacy & Responsible Use

- Data must be anonymized and handled according to applicable privacy rules.
- Outputs are intended for **research and process diagnostics**, not individual case decisions.
- Any real-world operational use requires governance, validation, and stakeholder review.

---

## License
 “All rights reserved” for research.
