
X-MOSAIC COMPLETE RESEARCH EXPERIMENTAL RESULTS
================================================

Research Title:
An Explainable Workload-Aware Multi-Objective Scheduling
and Adaptive Admission Control Framework for Large
Language Model Inference Services.

DATA SOURCE
-----------
1. Azure conversational inference trace.
2. Azure code-completion inference trace.

PACKAGE CONTENTS
----------------

1. Results/
   - EDA descriptive statistics.
   - Dataset summary.
   - Prediction performance.
   - Feature importance.
   - SHAP explainability figures.
   - Scheduling performance comparison.
   - Admission-control sensitivity.
   - Ablation study results.
   - Request-level simulation outputs.
   - All generated research figures.

2. Processed_Datasets/
   - Engineered workload dataset.
   - Modeling dataset.
   - Simulation workload.
   - DuckDB database, if generated.

3. Trained_Models/
   - XGBoost generated-token prediction model.

4. X_MOSAIC_Consolidated_Results.xlsx
   - Consolidated experimental CSV tables.
   - Each eligible CSV is stored in a separate worksheet.

5. X_MOSAIC_Research_Summary.txt
   - Main experiment configuration and prediction results.

IMPORTANT RESEARCH NOTE
-----------------------
GPU utilization and service times produced by the initial
trace-driven simulator are simulated estimates, not direct
measurements from the Azure production traces.

Verify experimental configurations, data splits, model
versions, GPU calibration, and statistical significance
before reporting results in an IEEE journal submission.
