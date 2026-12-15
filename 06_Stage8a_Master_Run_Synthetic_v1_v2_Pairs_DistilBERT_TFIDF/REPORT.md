# EMD master results (final)

Code emd-master-2.0.0; plan: MASTER_NOTEBOOK_PLAN_v2.md (approved). Generated 2026-10-31 11:59. All thresholds were selected on dev (fixed split) or inner calibration (grouped CV) and frozen before held-out scores were read.

## 1. Target verdict (precision >= 0.60 AND recall >= 0.60 on real conversations)

- Selected on dev: **distilbert_ens5__C__ctx5__sens**
- Dev target met: False
- Test verdict: operating point fallback_maxF1_target_not_met (threshold 0.8266): test P=0.714 [Wilson 0.454-0.883], R=0.286 [Wilson 0.163-0.451], F1=0.408 -> meets: False
- Grouped-CV confirmation: pooled P=0.199, R=0.230 over 25 folds (0 folds met 60/60 on inner calibration; 0 met it on the outer fold); meets: False [single-seed CV of the cell; the 5-seed ensemble itself is not cross-validated]
- **Overall: TARGET NOT MET ON DEV: no configuration reached precision >= 0.60 and recall >= 0.60 on dev; no target claim is made**

## 2. Fixed split: every configuration (DistilBERT = mean +/- SD over 5 matched seeds)

| model | arm | ctx | n_runs | n_dev_target_met | n_test_target_met_at_frozen_threshold | dev_best_precision_at_recall60_median | dev_ap_mean | test_ap_mean | test_ap_sd | test_roc_auc_mean | test_precision_mean | test_recall_mean | test_f1_mean | test_best_precision_at_recall60_mean | test_top2pct_precision_mean |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| distilbert | A_real_only | 0 | 5 | 0 | 0 | 0.070 | 0.169 | 0.281 | 0.018 | 0.841 | 0.410 | 0.314 | 0.345 | 0.194 | 0.440 |
| distilbert | B_real+v1 | 0 | 5 | 0 | 0 | 0.094 | 0.187 | 0.326 | 0.026 | 0.849 | 0.408 | 0.274 | 0.293 | 0.237 | 0.450 |
| distilbert | C_real+v2.0 | 0 | 5 | 0 | 0 | 0.092 | 0.200 | 0.297 | 0.029 | 0.865 | 0.336 | 0.320 | 0.304 | 0.208 | 0.360 |
| distilbert | D_real+v2.0_reviewed | 0 | 5 | 0 | 0 | 0.087 | 0.173 | 0.264 | 0.018 | 0.853 | 0.325 | 0.366 | 0.334 | 0.208 | 0.360 |
| distilbert | A_real_only | 5 | 5 | 0 | 0 | 0.133 | 0.197 | 0.293 | 0.029 | 0.827 | 0.405 | 0.286 | 0.309 | 0.148 | 0.460 |
| distilbert | B_real+v1 | 5 | 5 | 0 | 0 | 0.158 | 0.236 | 0.402 | 0.029 | 0.875 | 0.367 | 0.537 | 0.431 | 0.319 | 0.550 |
| distilbert | C_real+v2.0 | 5 | 5 | 0 | 0 | 0.176 | 0.263 | 0.387 | 0.026 | 0.864 | 0.404 | 0.411 | 0.371 | 0.218 | 0.560 |
| distilbert | D_real+v2.0_reviewed | 5 | 5 | 0 | 0 | 0.153 | 0.246 | 0.363 | 0.033 | 0.854 | 0.436 | 0.377 | 0.381 | 0.198 | 0.530 |
| distilbert_ens5 | A_real_only | 0 | 1 | 0 | 0 | 0.075 | 0.182 | 0.316 | 0.000 | 0.860 | 0.327 | 0.486 | 0.391 | 0.221 | 0.500 |
| distilbert_ens5 | B_real+v1 | 0 | 1 | 0 | 0 | 0.108 | 0.191 | 0.318 | 0.000 | 0.869 | 0.448 | 0.371 | 0.406 | 0.256 | 0.450 |
| distilbert_ens5 | C_real+v2.0 | 0 | 1 | 0 | 0 | 0.106 | 0.210 | 0.333 | 0.000 | 0.879 | 0.294 | 0.429 | 0.349 | 0.253 | 0.350 |
| distilbert_ens5 | D_real+v2.0_reviewed | 0 | 1 | 0 | 0 | 0.089 | 0.193 | 0.299 | 0.000 | 0.862 | 0.333 | 0.257 | 0.290 | 0.234 | 0.350 |
| distilbert_ens5 | A_real_only | 5 | 1 | 0 | 0 | 0.158 | 0.200 | 0.313 | 0.000 | 0.842 | 0.615 | 0.229 | 0.333 | 0.196 | 0.450 |
| distilbert_ens5 | B_real+v1 | 5 | 1 | 0 | 0 | 0.148 | 0.251 | 0.427 | 0.000 | 0.887 | 0.462 | 0.514 | 0.486 | 0.292 | 0.600 |
| distilbert_ens5 | C_real+v2.0 | 5 | 1 | 0 | 0 | 0.212 | 0.307 | 0.424 | 0.000 | 0.882 | 0.714 | 0.286 | 0.408 | 0.226 | 0.550 |
| distilbert_ens5 | D_real+v2.0_reviewed | 5 | 1 | 0 | 0 | 0.176 | 0.251 | 0.396 | 0.000 | 0.876 | 0.387 | 0.343 | 0.364 | 0.214 | 0.550 |
| tfidf_lr | A_real_only | 0 | 1 | 0 | 0 | 0.054 | 0.095 | 0.146 | 0.000 | 0.742 | 0.189 | 0.200 | 0.194 | 0.070 | 0.300 |
| tfidf_lr | B_real+v1 | 0 | 1 | 0 | 0 | 0.056 | 0.180 | 0.169 | 0.000 | 0.767 | 0.286 | 0.229 | 0.254 | 0.111 | 0.250 |
| tfidf_lr | C_real+v2.0 | 0 | 1 | 0 | 0 | 0.065 | 0.136 | 0.157 | 0.000 | 0.770 | 0.263 | 0.286 | 0.274 | 0.113 | 0.350 |
| tfidf_lr | D_real+v2.0_reviewed | 0 | 1 | 0 | 0 | 0.059 | 0.136 | 0.159 | 0.000 | 0.767 | 0.238 | 0.286 | 0.260 | 0.107 | 0.350 |
| tfidf_lr | A_real_only | 5 | 1 | 0 | 0 | 0.100 | 0.093 | 0.188 | 0.000 | 0.831 | 0.126 | 0.314 | 0.180 | 0.118 | 0.200 |
| tfidf_lr | B_real+v1 | 5 | 1 | 0 | 0 | 0.091 | 0.136 | 0.302 | 0.000 | 0.842 | 0.210 | 0.371 | 0.268 | 0.115 | 0.450 |
| tfidf_lr | C_real+v2.0 | 5 | 1 | 0 | 0 | 0.098 | 0.097 | 0.177 | 0.000 | 0.831 | 0.127 | 0.371 | 0.190 | 0.122 | 0.250 |
| tfidf_lr | D_real+v2.0_reviewed | 5 | 1 | 0 | 0 | 0.089 | 0.090 | 0.185 | 0.000 | 0.831 | 0.108 | 0.343 | 0.164 | 0.122 | 0.300 |
| tfidf_lr_cw | A_real_only | 0 | 1 | 0 | 0 | 0.051 | 0.089 | 0.144 | 0.000 | 0.735 | 0.159 | 0.314 | 0.212 | 0.069 | 0.200 |
| tfidf_lr_cw | B_real+v1 | 0 | 1 | 0 | 0 | 0.057 | 0.148 | 0.162 | 0.000 | 0.766 | 0.303 | 0.286 | 0.294 | 0.098 | 0.300 |
| tfidf_lr_cw | C_real+v2.0 | 0 | 1 | 0 | 0 | 0.055 | 0.110 | 0.162 | 0.000 | 0.758 | 0.273 | 0.257 | 0.265 | 0.077 | 0.350 |
| tfidf_lr_cw | D_real+v2.0_reviewed | 0 | 1 | 0 | 0 | 0.056 | 0.112 | 0.158 | 0.000 | 0.758 | 0.243 | 0.257 | 0.250 | 0.081 | 0.300 |
| tfidf_lr_cw | A_real_only | 5 | 1 | 0 | 0 | 0.087 | 0.098 | 0.212 | 0.000 | 0.808 | 0.145 | 0.257 | 0.186 | 0.103 | 0.300 |
| tfidf_lr_cw | B_real+v1 | 5 | 1 | 0 | 0 | 0.101 | 0.127 | 0.293 | 0.000 | 0.828 | 0.226 | 0.343 | 0.273 | 0.104 | 0.500 |
| tfidf_lr_cw | C_real+v2.0 | 5 | 1 | 0 | 0 | 0.096 | 0.099 | 0.170 | 0.000 | 0.801 | 0.117 | 0.343 | 0.174 | 0.101 | 0.200 |
| tfidf_lr_cw | D_real+v2.0_reviewed | 5 | 1 | 0 | 0 | 0.085 | 0.091 | 0.196 | 0.000 | 0.802 | 0.117 | 0.343 | 0.174 | 0.091 | 0.250 |
| tfidf_svm_cw | A_real_only | 0 | 1 | 0 | 0 | 0.045 | 0.088 | 0.112 | 0.000 | 0.717 | 0.135 | 0.343 | 0.194 | 0.078 | 0.150 |
| tfidf_svm_cw | B_real+v1 | 0 | 1 | 0 | 0 | 0.059 | 0.118 | 0.131 | 0.000 | 0.742 | 0.191 | 0.371 | 0.252 | 0.070 | 0.150 |
| tfidf_svm_cw | C_real+v2.0 | 0 | 1 | 0 | 0 | 0.054 | 0.108 | 0.129 | 0.000 | 0.730 | 0.150 | 0.257 | 0.189 | 0.064 | 0.200 |
| tfidf_svm_cw | D_real+v2.0_reviewed | 0 | 1 | 0 | 0 | 0.055 | 0.126 | 0.129 | 0.000 | 0.735 | 0.133 | 0.229 | 0.168 | 0.064 | 0.200 |
| tfidf_svm_cw | A_real_only | 5 | 1 | 0 | 0 | 0.074 | 0.095 | 0.194 | 0.000 | 0.725 | 0.100 | 0.286 | 0.148 | 0.067 | 0.300 |
| tfidf_svm_cw | B_real+v1 | 5 | 1 | 0 | 0 | 0.084 | 0.100 | 0.207 | 0.000 | 0.784 | 0.323 | 0.286 | 0.303 | 0.095 | 0.350 |
| tfidf_svm_cw | C_real+v2.0 | 5 | 1 | 0 | 0 | 0.086 | 0.095 | 0.158 | 0.000 | 0.773 | 0.102 | 0.629 | 0.175 | 0.118 | 0.250 |
| tfidf_svm_cw | D_real+v2.0_reviewed | 5 | 1 | 0 | 0 | 0.076 | 0.091 | 0.164 | 0.000 | 0.773 | 0.124 | 0.371 | 0.186 | 0.103 | 0.250 |


## 3. Dev-based selection (top 10)

| candidate | kind | dev_met | dev_best_p_at_r60 | dev_ap |
|---|---|---|---|---|
| distilbert_ens5__C__ctx5__sens | distilbert_ensemble | False | 0.212 | 0.307 |
| distilbert__C__ctx5__cell | distilbert_cell | False | 0.176 | 0.273 |
| distilbert_ens5__D__ctx5__sens | distilbert_ensemble | False | 0.176 | 0.251 |
| distilbert_ens5__A__ctx5__sens | distilbert_ensemble | False | 0.158 | 0.200 |
| distilbert__B__ctx5__cell | distilbert_cell | False | 0.158 | 0.240 |
| distilbert__D__ctx5__cell | distilbert_cell | False | 0.153 | 0.260 |
| distilbert_ens5__B__ctx5__sens | distilbert_ensemble | False | 0.148 | 0.251 |
| distilbert__A__ctx5__cell | distilbert_cell | False | 0.133 | 0.192 |
| distilbert_ens5__B__ctx0__sens | distilbert_ensemble | False | 0.108 | 0.191 |
| distilbert_ens5__C__ctx0__sens | distilbert_ensemble | False | 0.106 | 0.210 |


## 4. Comparisons on real test (Q2 v1 vs v2.0 vs real-only; Q3 context; Q4 C vs D)

Per-seed deltas (x - y) and 95% conversation-cluster bootstrap CIs on seed-averaged scores. `primary` = pre-registered.

| comparison | x | y | primary | d_ap_per_seed_mean | d_ap_per_seed_sd | d_ap_n_seeds_positive | d_ap_seedavg_boot95 | d_roc_auc_per_seed_mean | d_roc_auc_seedavg_boot95 | d_best_p_at_r60_per_seed_mean | d_best_p_at_r60_seedavg_boot95 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | False | 0.017 | 0.028 | 3 | [-0.079, 0.098] | 0.025 | [-0.003, 0.050] | 0.014 | [-0.105, 0.119] |
| B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | False | 0.045 | 0.028 | 5 | [-0.092, 0.082] | 0.008 | [-0.038, 0.044] | 0.043 | [-0.096, 0.171] |
| C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | False | -0.029 | 0.022 | 1 | [-0.069, 0.102] | 0.016 | [-0.027, 0.061] | -0.029 | [-0.181, 0.080] |
| D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | False | -0.016 | 0.016 | 1 | [-0.117, 0.068] | 0.013 | [-0.019, 0.032] | 0.014 | [-0.119, 0.105] |
| C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | False | 0.033 | 0.021 | 5 | [-0.019, 0.088] | 0.012 | [0.001, 0.034] | -0.000 | [-0.063, 0.094] |
| C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | True | 0.094 | 0.041 | 5 | [0.008, 0.225] | 0.038 | [0.006, 0.083] | 0.070 | [-0.058, 0.301] |
| B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | True | 0.109 | 0.034 | 5 | [-0.012, 0.233] | 0.048 | [0.010, 0.090] | 0.172 | [0.003, 0.444] |
| C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | True | -0.015 | 0.043 | 1 | [-0.097, 0.121] | -0.010 | [-0.017, 0.006] | -0.102 | [-0.328, 0.087] |
| D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | False | 0.070 | 0.051 | 5 | [-0.016, 0.171] | 0.027 | [0.003, 0.074] | 0.050 | [-0.067, 0.189] |
| C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | False | 0.024 | 0.038 | 4 | [-0.026, 0.116] | 0.010 | [-0.006, 0.021] | 0.020 | [-0.032, 0.214] |
| ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | False | 0.012 | 0.031 | 4 | [-0.184, 0.190] | -0.014 | [-0.073, 0.024] | -0.046 | [-0.249, 0.114] |
| ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | False | 0.076 | 0.037 | 5 | [0.004, 0.219] | 0.026 | [-0.028, 0.081] | 0.082 | [-0.071, 0.330] |
| ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | False | 0.090 | 0.048 | 5 | [-0.058, 0.257] | -0.001 | [-0.030, 0.030] | 0.010 | [-0.117, 0.272] |
| ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | False | 0.099 | 0.035 | 5 | [-0.045, 0.243] | 0.001 | [-0.020, 0.042] | -0.011 | [-0.148, 0.180] |


TF-IDF (single deterministic run per configuration):

| model | comparison | x | y | d_ap_seedavg_point | d_ap_seedavg_boot95 | d_roc_auc_seedavg_point | d_roc_auc_seedavg_boot95 |
|---|---|---|---|---|---|---|---|
| tfidf_lr | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 0.011 | [-0.046, 0.061] | 0.028 | [-0.004, 0.068] |
| tfidf_lr | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 0.023 | [-0.057, 0.099] | 0.025 | [-0.033, 0.093] |
| tfidf_lr | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | -0.012 | [-0.078, 0.043] | 0.003 | [-0.044, 0.053] |
| tfidf_lr | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 0.012 | [-0.038, 0.060] | 0.025 | [-0.005, 0.061] |
| tfidf_lr | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | -0.002 | [-0.018, 0.011] | 0.003 | [-0.003, 0.011] |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | -0.012 | [-0.070, 0.049] | 0.000 | [-0.040, 0.041] |
| tfidf_lr | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 0.114 | [-0.016, 0.231] | 0.011 | [-0.027, 0.054] |
| tfidf_lr | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | -0.126 | [-0.227, -0.014] | -0.010 | [-0.045, 0.028] |
| tfidf_lr | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | -0.003 | [-0.067, 0.077] | 0.000 | [-0.031, 0.031] |
| tfidf_lr | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | -0.009 | [-0.047, 0.008] | -0.000 | [-0.011, 0.014] |
| tfidf_lr | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 0.042 | [-0.080, 0.173] | 0.088 | [-0.022, 0.194] |
| tfidf_lr | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 0.133 | [-0.003, 0.269] | 0.074 | [-0.024, 0.173] |
| tfidf_lr | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 0.020 | [-0.088, 0.139] | 0.061 | [-0.034, 0.148] |
| tfidf_lr | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 0.027 | [-0.089, 0.174] | 0.064 | [-0.035, 0.151] |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 0.017 | [-0.046, 0.087] | 0.022 | [-0.006, 0.061] |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 0.017 | [-0.062, 0.090] | 0.030 | [-0.025, 0.100] |
| tfidf_lr_cw | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | -0.000 | [-0.065, 0.065] | -0.008 | [-0.058, 0.037] |
| tfidf_lr_cw | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 0.014 | [-0.047, 0.080] | 0.022 | [-0.003, 0.055] |
| tfidf_lr_cw | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | 0.003 | [-0.006, 0.013] | 0.000 | [-0.006, 0.009] |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | -0.042 | [-0.115, 0.015] | -0.007 | [-0.070, 0.056] |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 0.081 | [-0.024, 0.198] | 0.020 | [-0.022, 0.069] |
| tfidf_lr_cw | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | -0.123 | [-0.233, -0.026] | -0.027 | [-0.077, 0.026] |
| tfidf_lr_cw | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | -0.015 | [-0.086, 0.036] | -0.006 | [-0.057, 0.045] |
| tfidf_lr_cw | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | -0.026 | [-0.068, 0.006] | -0.001 | [-0.015, 0.015] |
| tfidf_lr_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 0.067 | [-0.088, 0.243] | 0.073 | [-0.034, 0.172] |
| tfidf_lr_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 0.131 | [-0.004, 0.276] | 0.062 | [-0.037, 0.154] |
| tfidf_lr_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 0.009 | [-0.134, 0.129] | 0.043 | [-0.039, 0.129] |
| tfidf_lr_cw | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 0.038 | [-0.123, 0.194] | 0.045 | [-0.041, 0.128] |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 0.017 | [-0.015, 0.077] | 0.013 | [-0.022, 0.053] |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 0.019 | [-0.042, 0.078] | 0.024 | [-0.029, 0.093] |
| tfidf_svm_cw | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | -0.002 | [-0.065, 0.078] | -0.011 | [-0.070, 0.045] |
| tfidf_svm_cw | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 0.017 | [-0.015, 0.076] | 0.017 | [-0.015, 0.054] |
| tfidf_svm_cw | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | 0.000 | [-0.006, 0.006] | -0.005 | [-0.013, 0.005] |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | -0.036 | [-0.121, 0.047] | 0.048 | [-0.037, 0.142] |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 0.013 | [-0.091, 0.147] | 0.059 | [-0.006, 0.136] |
| tfidf_svm_cw | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | -0.049 | [-0.143, 0.018] | -0.012 | [-0.074, 0.062] |
| tfidf_svm_cw | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | -0.030 | [-0.113, 0.043] | 0.048 | [-0.026, 0.129] |
| tfidf_svm_cw | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | -0.006 | [-0.020, 0.012] | -0.000 | [-0.015, 0.019] |
| tfidf_svm_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 0.083 | [-0.065, 0.255] | 0.007 | [-0.106, 0.106] |
| tfidf_svm_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 0.077 | [-0.025, 0.182] | 0.043 | [-0.048, 0.122] |
| tfidf_svm_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 0.029 | [-0.098, 0.132] | 0.042 | [-0.023, 0.111] |
| tfidf_svm_cw | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 0.035 | [-0.098, 0.139] | 0.038 | [-0.030, 0.109] |


## 5. Synthetic-data scaling decision (pre-registered)

Rule: Scale synthetic v2 beyond 47 pairs only if, for C or D vs A in the primary cell (DistilBERT, 5 turns): test AP or ROC-AUC improves with the 95% cluster-bootstrap CI (seed-averaged scores) excluding 0 AND a positive per-seed delta in >= 4 of 5 seeds, AND that arm's fingerprint check is negative.

```
{
 "C_real+v2.0": {
  "ap_criterion": true,
  "roc_auc_criterion": true,
  "fingerprint_negative": false,
  "passes": false
 },
 "D_real+v2.0_reviewed": {
  "ap_criterion": false,
  "roc_auc_criterion": true,
  "fingerprint_negative": false,
  "passes": false
 }
}
```
**Scale v2: False**

## 6. Fingerprint analysis

Detector grouped-CV AUC (real vs synthetic replies): {'all': 0.9113951435642708, 'v1': 0.9577326919694409, 'v2.0': 0.8266072890356616}

```
{
 "distilbert|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false
 },
 "distilbert|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false
 },
 "distilbert|ctx5|D_real+v2.0_reviewed": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false
 },
 "tfidf_lr_cw|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false
 },
 "tfidf_lr_cw|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false
 },
 "tfidf_lr_cw|ctx5|D_real+v2.0_reviewed": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false
 }
}
```
Full tables: `fingerprint/F1_style_coupling.csv`, `F2_gain_attribution.csv`, `F3_cross_set_probe_summary.csv`.

## 7. Gate G1 (DistilBERT grouped-CV scope, dev-based)

```
{
 "A_real_only|ctx5": "tier1 (always)",
 "B_real+v1|ctx5": "tier1 (always)",
 "C_real+v2.0|ctx5": "tier1 (always)",
 "D_real+v2.0_reviewed|ctx5": "not run: gate G1 (C did not qualify: median dev bestP@R60 0.176 vs A 0.133 (+0.05 needed); no seed met 60/60 on dev; D: median dev bestP@R60 0.153 vs A 0.133 (+0.05 needed); no seed met 60/60 on dev)",
 "B_real+v1|ctx0": "not run: gate G1 (median dev bestP@R60 0.094 vs A 0.070 (+0.05 needed); no seed met 60/60 on dev; median dev AP ctx0 0.185 < ctx5 0.240)",
 "C_real+v2.0|ctx0": "not run: gate G1 (median dev bestP@R60 0.092 vs A 0.070 (+0.05 needed); no seed met 60/60 on dev; median dev AP ctx0 0.203 < ctx5 0.273)",
 "D_real+v2.0_reviewed|ctx0": "not run: gate G1 (median dev bestP@R60 0.087 vs A 0.070 (+0.05 needed); no seed met 60/60 on dev; median dev AP ctx0 0.182 < ctx5 0.260)",
 "A_real_only|ctx0": "not run: gate G1 (no 0-turn cell added; median dev AP ctx0 0.158 < ctx5 0.192)"
}
```

## 8. Grouped CV (separate validation stage; 5x5 folds, inner-calibrated thresholds)

| model | arm | ctx | n_folds | n_folds_cal_target_met | n_folds_outer_meets_6060 | outer_ap_mean | outer_ap_sd | outer_roc_auc_mean | outer_best_p_at_r60_mean | pooled_precision | pooled_recall | pooled_f1 | pooled_meets_6060 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| distilbert | A_real_only | 5 | 25 | 0 | 0 | 0.187 | 0.058 | 0.786 | 0.118 | 0.194 | 0.232 | 0.212 | False |
| distilbert | B_real+v1 | 5 | 25 | 0 | 0 | 0.213 | 0.066 | 0.799 | 0.130 | 0.213 | 0.276 | 0.240 | False |
| distilbert | C_real+v2.0 | 5 | 25 | 0 | 0 | 0.214 | 0.061 | 0.797 | 0.114 | 0.199 | 0.230 | 0.213 | False |
| tfidf_lr | A_real_only | 0 | 25 | 0 | 0 | 0.110 | 0.026 | 0.699 | 0.067 | 0.117 | 0.263 | 0.162 | False |
| tfidf_lr | B_real+v1 | 0 | 25 | 0 | 0 | 0.135 | 0.038 | 0.707 | 0.069 | 0.168 | 0.236 | 0.196 | False |
| tfidf_lr | C_real+v2.0 | 0 | 25 | 0 | 0 | 0.123 | 0.027 | 0.705 | 0.070 | 0.134 | 0.211 | 0.164 | False |
| tfidf_lr | D_real+v2.0_reviewed | 0 | 25 | 0 | 0 | 0.121 | 0.027 | 0.702 | 0.069 | 0.136 | 0.224 | 0.170 | False |
| tfidf_lr | A_real_only | 5 | 25 | 0 | 0 | 0.137 | 0.043 | 0.758 | 0.093 | 0.132 | 0.245 | 0.171 | False |
| tfidf_lr | B_real+v1 | 5 | 25 | 0 | 0 | 0.159 | 0.055 | 0.771 | 0.099 | 0.142 | 0.239 | 0.178 | False |
| tfidf_lr | C_real+v2.0 | 5 | 25 | 0 | 0 | 0.142 | 0.046 | 0.761 | 0.099 | 0.125 | 0.273 | 0.171 | False |
| tfidf_lr | D_real+v2.0_reviewed | 5 | 25 | 0 | 0 | 0.139 | 0.046 | 0.760 | 0.098 | 0.122 | 0.270 | 0.168 | False |
| tfidf_lr_cw | A_real_only | 0 | 25 | 0 | 0 | 0.105 | 0.027 | 0.697 | 0.065 | 0.097 | 0.232 | 0.137 | False |
| tfidf_lr_cw | B_real+v1 | 0 | 25 | 0 | 0 | 0.125 | 0.032 | 0.705 | 0.072 | 0.145 | 0.231 | 0.178 | False |
| tfidf_lr_cw | C_real+v2.0 | 0 | 25 | 0 | 0 | 0.114 | 0.028 | 0.702 | 0.068 | 0.120 | 0.239 | 0.160 | False |
| tfidf_lr_cw | D_real+v2.0_reviewed | 0 | 25 | 0 | 0 | 0.111 | 0.027 | 0.700 | 0.067 | 0.119 | 0.230 | 0.157 | False |
| tfidf_lr_cw | A_real_only | 5 | 25 | 0 | 0 | 0.131 | 0.046 | 0.749 | 0.089 | 0.126 | 0.227 | 0.162 | False |
| tfidf_lr_cw | B_real+v1 | 5 | 25 | 0 | 0 | 0.154 | 0.055 | 0.765 | 0.097 | 0.141 | 0.252 | 0.181 | False |
| tfidf_lr_cw | C_real+v2.0 | 5 | 25 | 0 | 0 | 0.131 | 0.044 | 0.751 | 0.095 | 0.114 | 0.267 | 0.160 | False |
| tfidf_lr_cw | D_real+v2.0_reviewed | 5 | 25 | 0 | 0 | 0.130 | 0.047 | 0.750 | 0.092 | 0.121 | 0.267 | 0.167 | False |
| tfidf_svm_cw | A_real_only | 0 | 25 | 0 | 0 | 0.092 | 0.027 | 0.675 | 0.062 | 0.084 | 0.210 | 0.120 | False |
| tfidf_svm_cw | B_real+v1 | 0 | 25 | 0 | 0 | 0.109 | 0.027 | 0.688 | 0.065 | 0.113 | 0.211 | 0.147 | False |
| tfidf_svm_cw | C_real+v2.0 | 0 | 25 | 0 | 0 | 0.098 | 0.025 | 0.687 | 0.066 | 0.091 | 0.225 | 0.130 | False |
| tfidf_svm_cw | D_real+v2.0_reviewed | 0 | 25 | 0 | 0 | 0.096 | 0.025 | 0.684 | 0.066 | 0.088 | 0.229 | 0.127 | False |
| tfidf_svm_cw | A_real_only | 5 | 25 | 0 | 0 | 0.107 | 0.040 | 0.705 | 0.069 | 0.098 | 0.225 | 0.137 | False |
| tfidf_svm_cw | B_real+v1 | 5 | 25 | 0 | 0 | 0.138 | 0.048 | 0.733 | 0.081 | 0.126 | 0.202 | 0.155 | False |
| tfidf_svm_cw | C_real+v2.0 | 5 | 25 | 0 | 0 | 0.112 | 0.041 | 0.714 | 0.077 | 0.109 | 0.238 | 0.150 | False |
| tfidf_svm_cw | D_real+v2.0_reviewed | 5 | 25 | 0 | 0 | 0.109 | 0.041 | 0.710 | 0.074 | 0.103 | 0.242 | 0.145 | False |


Grouped-CV paired comparisons (Nadeau-Bengio corrected t):

| model | comparison | x | y | n_folds | d_outer_ap_mean | d_outer_ap_n_positive | d_outer_ap_nb_p_two_sided | d_outer_best_precision_at_recall60_mean |
|---|---|---|---|---|---|---|---|---|
| distilbert | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.027 | 21 | 0.167 | -0.004 |
| distilbert | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.026 | 20 | 0.188 | 0.012 |
| distilbert | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | 25 | 0.001 | 15 | 0.969 | -0.016 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.014 | 22 | 0.213 | 0.003 |
| tfidf_lr | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.025 | 23 | 0.071 | 0.001 |
| tfidf_lr | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | 25 | -0.012 | 7 | 0.301 | 0.001 |
| tfidf_lr | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 25 | 0.011 | 21 | 0.224 | 0.002 |
| tfidf_lr | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | 25 | 0.003 | 20 | 0.372 | 0.001 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.005 | 16 | 0.537 | 0.006 |
| tfidf_lr | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.022 | 19 | 0.168 | 0.005 |
| tfidf_lr | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | 25 | -0.016 | 6 | 0.226 | 0.001 |
| tfidf_lr | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | 25 | 0.002 | 14 | 0.775 | 0.004 |
| tfidf_lr | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | 25 | 0.003 | 17 | 0.466 | 0.002 |
| tfidf_lr | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.027 | 18 | 0.237 | 0.026 |
| tfidf_lr | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.024 | 17 | 0.434 | 0.030 |
| tfidf_lr | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.019 | 18 | 0.450 | 0.029 |
| tfidf_lr | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 25 | 0.018 | 18 | 0.476 | 0.028 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.009 | 19 | 0.366 | 0.003 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.020 | 22 | 0.076 | 0.007 |
| tfidf_lr_cw | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | 25 | -0.010 | 6 | 0.284 | -0.004 |
| tfidf_lr_cw | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 25 | 0.006 | 18 | 0.454 | 0.002 |
| tfidf_lr_cw | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | 25 | 0.003 | 18 | 0.362 | 0.001 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.000 | 12 | 0.979 | 0.007 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.024 | 20 | 0.084 | 0.008 |
| tfidf_lr_cw | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | 25 | -0.023 | 5 | 0.114 | -0.001 |
| tfidf_lr_cw | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | 25 | -0.000 | 8 | 0.978 | 0.004 |
| tfidf_lr_cw | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | 25 | 0.001 | 14 | 0.927 | 0.003 |
| tfidf_lr_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.026 | 17 | 0.351 | 0.023 |
| tfidf_lr_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.030 | 17 | 0.327 | 0.024 |
| tfidf_lr_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.017 | 15 | 0.483 | 0.027 |
| tfidf_lr_cw | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 25 | 0.019 | 14 | 0.460 | 0.025 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.006 | 21 | 0.411 | 0.003 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.016 | 23 | 0.039 | 0.003 |
| tfidf_svm_cw | C_vs_B | C_real+v2.0/ctx0 | B_real+v1/ctx0 | 25 | -0.011 | 9 | 0.341 | 0.001 |
| tfidf_svm_cw | D_vs_A | D_real+v2.0_reviewed/ctx0 | A_real_only/ctx0 | 25 | 0.004 | 19 | 0.570 | 0.003 |
| tfidf_svm_cw | C_vs_D | C_real+v2.0/ctx0 | D_real+v2.0_reviewed/ctx0 | 25 | 0.002 | 19 | 0.349 | 0.000 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.005 | 17 | 0.700 | 0.008 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.031 | 22 | 0.104 | 0.012 |
| tfidf_svm_cw | C_vs_B | C_real+v2.0/ctx5 | B_real+v1/ctx5 | 25 | -0.026 | 4 | 0.104 | -0.004 |
| tfidf_svm_cw | D_vs_A | D_real+v2.0_reviewed/ctx5 | A_real_only/ctx5 | 25 | 0.002 | 14 | 0.833 | 0.005 |
| tfidf_svm_cw | C_vs_D | C_real+v2.0/ctx5 | D_real+v2.0_reviewed/ctx5 | 25 | 0.003 | 14 | 0.677 | 0.003 |
| tfidf_svm_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.015 | 16 | 0.513 | 0.007 |
| tfidf_svm_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.029 | 19 | 0.250 | 0.016 |
| tfidf_svm_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.014 | 12 | 0.543 | 0.012 |
| tfidf_svm_cw | ctx5_vs_ctx0_D | D_real+v2.0_reviewed/ctx5 | D_real+v2.0_reviewed/ctx0 | 25 | 0.013 | 12 | 0.544 | 0.009 |


## 9. Qwen3-8B zero-shot (CACHED scores, no inference; same 60/60 dev rule)

| model | ctx | status | dev_ap | dev_best_precision_at_recall60 | test_ap | test_roc_auc | test_precision | test_recall | test_best_precision_at_recall60 |
|---|---|---|---|---|---|---|---|---|---|
| qwen3_8b_zero_shot_CACHED | 0 | TARGET_NOT_MET_ON_DEV | 0.126 | 0.090 | 0.181 | 0.802 | 0.161 | 0.429 | 0.108 |
| qwen3_8b_zero_shot_CACHED | 5 | TARGET_NOT_MET_ON_DEV | 0.112 | 0.141 | 0.191 | 0.875 | 0.183 | 0.686 | 0.234 |


## 10. Later-stage recommendation (plan section 8)

Best DistilBERT median dev precision at recall >= 0.60 = 0.176; seeds meeting 60/60 on dev = 0. Plan section 8 criterion for proposing DeBERTa-v3-base is NOT met.
