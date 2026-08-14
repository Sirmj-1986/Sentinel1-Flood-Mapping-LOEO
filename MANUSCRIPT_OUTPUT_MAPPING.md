# Manuscript-to-repository mapping

This file helps editors and reviewers identify where published outputs are reproduced.

| Manuscript component | Repository location |
|---|---|
| Study-area map (Figure 1) | Not generated; prepared separately in ArcGIS Pro |
| Sentinel-1 acquisition matching | Notebook Section 2 |
| 12 predictors and harmonisation | Notebook Section 3 |
| Reference-sample preparation | Notebook Section 4 |
| LOEO partitioning and spatial blocking | Notebook Section 5 |
| Event-specific adaptive Otsu | Notebook Section 6; `results/otsu_thresholds.csv` |
| RF/XGBoost/LightGBM development comparison | Notebook Section 7; `results/model_selection_summary.csv` |
| LightGBM held-out metrics | Notebook Section 8; `results/lightgbm_heldout_metrics.csv` |
| ROC analysis | Notebook Section 8; `figures/lightgbm_heldout_roc.png` |
| Bootstrap and McNemar inference | Notebook Section 9 |
| Flood-area and spatial agreement | Notebook Section 10 |
| Held-out TreeSHAP | Notebook Section 11 |
| 195-run seed/hyperparameter sensitivity | Notebook Section 12 |
| Threshold sensitivity | Notebook Section 12 |
| Predictor-group ablation | Notebook Section 12 |
| Prevalence-adjusted PPV/NPV | Notebook Section 12 |
| NEMA flooded-location corroboration | Notebook Section 13; optional restricted input |
| Package versions and file hashes | Notebook Section 14; `results/reproducibility_manifest.json` |
