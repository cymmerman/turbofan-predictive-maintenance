# Turbofan Engine Predictive Maintenance System
### NASA C-MAPSS Dataset | Anomaly Detection | RUL Prediction | Explainable AI

## Overview

A full predictive maintenance pipeline built on NASA's turbofan engine degradation
dataset (C-MAPSS). The system ingests raw sensor time-series data from 100 jet engines,
detects anomalous behavior, predicts remaining useful life, and generates prioritized
maintenance work orders — all surfaced through an interactive fleet monitoring dashboard.

This type of analysis directly mirrors what defense and aerospace engineers perform on
flight test and ground test data for programs like the Trident II D5 Fleet Ballistic Missile.

---

## Results

| Metric | Result |
|--------|--------|
| RUL Prediction Accuracy (R2) | 0.992 |
| Mean Absolute Error | 1.7 cycles |
| Early Warning Coverage | 100/100 engines |
| Average Warning Lead Time | 49.5 cycles before failure |
| Anomaly Detection Precision | 93.7% (Isolation Forest) |
| Dataset Size | 20,631 readings · 100 engines · 26 features |

---

## System Architecture

Raw Sensor Data → Cleaning & Normalization → Feature Engineering →
Isolation Forest (Anomaly Detection) + Random Forest (RUL Prediction) + SHAP (Explainability) →
Early Warning System → Fleet Health Scoring → Maintenance Work Orders → Interactive Dashboard

---

## Components

### 1. Anomaly Detection
- Compared Isolation Forest, One-Class SVM, Local Outlier Factor
- Isolation Forest selected: precision 0.937, F1 0.372
- Z-score statistical validation at 3-sigma threshold
- 3.52% of readings flagged as anomalous

### 2. Remaining Useful Life Prediction
- Random Forest Regressor with engineered features
- Baseline: MAE 30.2 cycles, R2 0.612
- Enhanced: MAE 1.7 cycles, R2 0.992
- Rolling means and standard deviations over 5-cycle windows

### 3. SHAP Explainability
- TreeExplainer on Random Forest model
- Global feature importance across 100 engines
- Per-engine waterfall plots showing which sensors drove each prediction
- pct_life_elapsed identified as dominant feature (131 cycle impact on Engine 48)

### 4. Early Warning System
- WARNING threshold: predicted RUL < 50 cycles
- CRITICAL threshold: predicted RUL < 20 cycles
- 100/100 engines detected before failure
- Average 49.5 cycles lead time for maintenance intervention

### 5. Fleet Health Score
- Composite 0-100 score per engine
- Weighted: anomaly rate (50%) + life consumed (30%) + anomaly score (20%)
- Fleet average: 54.9/100
- 5 critical, 35 high, 60 medium priority engines identified

### 6. Predictive Maintenance Scheduler
- Auto-generates prioritized work order queue
- Assigns inspection deadlines based on health score
- Outputs CSV ready for maintenance crew handoff

### 7. Interactive Dashboard
- Browser-based fleet monitoring at localhost:8080
- Click any engine for full sensor history and RUL prediction
- Real-time health scores with color coded risk indicators
- Maintenance recommendations with hard deadlines

---

## Skills Demonstrated

- Time-series analysis on multivariate sensor data
- Unsupervised ML — anomaly detection without labeled data
- Supervised ML — regression with feature engineering
- Model evaluation — precision, recall, F1, R2, MAE
- Explainable AI — SHAP values for interpretability
- Feature engineering — rolling statistics and lifecycle features
- Data visualization — matplotlib and interactive HTML dashboard
- Operationalization — model outputs to actionable maintenance schedules

---

## Dataset

NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation)
FD001: Single operating condition, single fault mode
100 engines run to failure, 26 sensor columns, 20,631 total readings
Download: https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

---

## Key Finding

Engine 48 identified as highest risk asset (health score: 25.2).
SHAP analysis revealed failure driven by pct_life_elapsed (-131 cycles)
and elevated s14/s9 rolling means indicating thermal degradation.
Warning issued 50 cycles before failure — sufficient lead time for intervention.

---

Built as part of a portfolio targeting aerospace ML engineering roles.
Techniques applicable to flight test data analysis, ground test monitoring,
and strategic defense system health management.
