# EMD v3 results (final)

Code emd-v3-1.0.0; plan: SYNTHETIC_V3_REPORT.md section 5 (approved 2026-11-01). Generated 2026-11-01 19:43.

**Contamination notice.** Synthetic v3.0 was written from patterns mined in the dev and test splits. Fixed-split dev/test numbers for arms E and G are contaminated and marked `contaminated_dev_test`; they are excluded from dev-based selection. The clean evidence is grouped CV on held-out rows from the official TRAIN split (`clean_*` columns).

## 1. Pre-registered decision (clean grouped CV, 5 turns)

Rule: Primary question (clean): does v3.0 help on conversations it was not mined from? Grouped CV, DistilBERT, 5 turns, held-out rows from the official TRAIN split only: E (and G) vs A. v3.0 counts as helpful if mean delta AP > 0 with Nadeau-Bengio p < 0.05 and >= 18 of 25 folds positive. Secondary: same test for F vs A (multitask, no synthetic text) and for DeBERTa.

```
{
 "distilbert|E_vs_A": {
  "clean_delta_ap": 0.0062624331680014265,
  "nb_p": 0.815498095652441,
  "folds_positive": 14,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "distilbert|G_vs_A": {
  "clean_delta_ap": 0.004428844985955056,
  "nb_p": 0.8706859111249371,
  "folds_positive": 16,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "distilbert|F_vs_A": {
  "clean_delta_ap": -0.011042550520616421,
  "nb_p": 0.621590312914996,
  "folds_positive": 9,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": true
 },
 "distilbert|G_vs_E": {
  "clean_delta_ap": -0.0018335881820463684,
  "nb_p": 0.8864794855770922,
  "folds_positive": 13,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "distilbert|E_vs_B": {
  "clean_delta_ap": 0.003310790095561006,
  "nb_p": 0.9078161338471091,
  "folds_positive": 11,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "deberta|E_vs_A": {
  "clean_delta_ap": 0.018936090749226593,
  "nb_p": 0.6433716460474384,
  "folds_positive": 16,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "deberta|G_vs_A": {
  "clean_delta_ap": 0.016738756068089312,
  "nb_p": 0.6876487965419678,
  "folds_positive": 16,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 },
 "deberta|F_vs_A": {
  "clean_delta_ap": -0.005086468532740889,
  "nb_p": 0.8826808548509273,
  "folds_positive": 16,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": true
 },
 "deberta|G_vs_E": {
  "clean_delta_ap": -0.002197334681137282,
  "nb_p": 0.9386754384436915,
  "folds_positive": 14,
  "n_folds": 25,
  "passes": false,
  "fingerprint_negative_on_test": false
 }
}
```

## 2. Grouped CV: all held-out rows and the clean (train-origin) slice

| model | arm | ctx | n_folds | outer_ap_mean | outer_ap_sd | clean_ap_mean | clean_ap_sd | outer_roc_auc_mean | clean_roc_auc_mean | outer_best_p_at_r60_mean | clean_best_p_at_r60_mean | pooled_precision | pooled_recall | clean_pooled_precision | clean_pooled_recall | n_folds_outer_meets_6060 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| deberta | A_real_only | 5 | 25 | 0.194 | 0.067 | 0.156 | 0.071 | 0.805 | 0.771 | 0.132 | 0.111 | 0.183 | 0.287 | 0.155 | 0.249 | 0 |
| deberta | E_real+v3.0 | 5 | 25 | 0.204 | 0.067 | 0.175 | 0.076 | 0.814 | 0.777 | 0.146 | 0.113 | 0.193 | 0.277 | 0.164 | 0.256 | 0 |
| deberta | F_real+aux | 5 | 25 | 0.197 | 0.068 | 0.151 | 0.061 | 0.802 | 0.769 | 0.132 | 0.104 | 0.185 | 0.286 | 0.154 | 0.249 | 0 |
| deberta | G_real+v3.0+aux | 5 | 25 | 0.214 | 0.073 | 0.173 | 0.072 | 0.825 | 0.791 | 0.155 | 0.125 | 0.200 | 0.280 | 0.157 | 0.233 | 0 |
| distilbert | A_real_only | 0 | 25 | 0.153 | 0.041 | 0.140 | 0.053 | 0.744 | 0.738 | 0.093 | 0.087 | 0.185 | 0.245 | 0.164 | 0.225 | 0 |
| distilbert | B_real+v1 | 0 | 25 | 0.168 | 0.043 | 0.148 | 0.055 | 0.753 | 0.738 | 0.104 | 0.088 | 0.196 | 0.254 | 0.175 | 0.237 | 0 |
| distilbert | C_real+v2.0 | 0 | 25 | 0.164 | 0.037 | 0.135 | 0.045 | 0.748 | 0.733 | 0.095 | 0.082 | 0.183 | 0.285 | 0.161 | 0.266 | 0 |
| distilbert | E_real+v3.0 | 0 | 25 | 0.166 | 0.043 | 0.140 | 0.046 | 0.755 | 0.742 | 0.108 | 0.091 | 0.180 | 0.252 | 0.156 | 0.223 | 0 |
| distilbert | F_real+aux | 0 | 25 | 0.156 | 0.040 | 0.136 | 0.054 | 0.749 | 0.733 | 0.094 | 0.083 | 0.152 | 0.279 | 0.132 | 0.243 | 0 |
| distilbert | G_real+v3.0+aux | 0 | 25 | 0.172 | 0.044 | 0.144 | 0.058 | 0.762 | 0.751 | 0.111 | 0.092 | 0.193 | 0.235 | 0.157 | 0.200 | 0 |
| distilbert | A_real_only | 3 | 25 | 0.180 | 0.052 | 0.154 | 0.071 | 0.793 | 0.764 | 0.113 | 0.094 | 0.186 | 0.245 | 0.148 | 0.206 | 0 |
| distilbert | E_real+v3.0 | 3 | 25 | 0.204 | 0.059 | 0.170 | 0.077 | 0.797 | 0.767 | 0.124 | 0.093 | 0.220 | 0.258 | 0.168 | 0.221 | 0 |
| distilbert | A_real_only | 5 | 25 | 0.200 | 0.070 | 0.164 | 0.075 | 0.797 | 0.767 | 0.126 | 0.102 | 0.172 | 0.294 | 0.133 | 0.239 | 0 |
| distilbert | B_real+v1 | 5 | 25 | 0.214 | 0.055 | 0.167 | 0.066 | 0.806 | 0.771 | 0.128 | 0.104 | 0.207 | 0.238 | 0.160 | 0.198 | 0 |
| distilbert | C_real+v2.0 | 5 | 25 | 0.210 | 0.058 | 0.164 | 0.069 | 0.798 | 0.767 | 0.118 | 0.095 | 0.220 | 0.257 | 0.166 | 0.212 | 0 |
| distilbert | E_real+v3.0 | 5 | 25 | 0.217 | 0.061 | 0.170 | 0.080 | 0.807 | 0.772 | 0.128 | 0.096 | 0.205 | 0.256 | 0.156 | 0.206 | 0 |
| distilbert | F_real+aux | 5 | 25 | 0.206 | 0.073 | 0.153 | 0.076 | 0.790 | 0.756 | 0.112 | 0.090 | 0.192 | 0.240 | 0.129 | 0.167 | 0 |
| distilbert | G_real+v3.0+aux | 5 | 25 | 0.219 | 0.069 | 0.169 | 0.077 | 0.815 | 0.780 | 0.137 | 0.101 | 0.213 | 0.288 | 0.157 | 0.225 | 0 |
| tfidf_lr | A_real_only | 0 | 25 | 0.110 | 0.026 | 0.113 | 0.047 | 0.699 | 0.709 | 0.067 | 0.073 | 0.117 | 0.263 | 0.107 | 0.256 | 0 |
| tfidf_lr | B_real+v1 | 0 | 25 | 0.135 | 0.038 | 0.126 | 0.051 | 0.707 | 0.712 | 0.069 | 0.076 | 0.168 | 0.236 | 0.145 | 0.210 | 0 |
| tfidf_lr | C_real+v2.0 | 0 | 25 | 0.123 | 0.027 | 0.123 | 0.049 | 0.705 | 0.706 | 0.070 | 0.071 | 0.134 | 0.211 | 0.117 | 0.192 | 0 |
| tfidf_lr | E_real+v3.0 | 0 | 25 | 0.143 | 0.037 | 0.135 | 0.057 | 0.711 | 0.713 | 0.072 | 0.081 | 0.155 | 0.239 | 0.139 | 0.216 | 0 |
| tfidf_lr | A_real_only | 1 | 25 | 0.111 | 0.039 | 0.109 | 0.050 | 0.712 | 0.722 | 0.069 | 0.072 | 0.095 | 0.248 | 0.091 | 0.247 | 0 |
| tfidf_lr | B_real+v1 | 1 | 25 | 0.128 | 0.036 | 0.117 | 0.042 | 0.733 | 0.734 | 0.082 | 0.082 | 0.151 | 0.186 | 0.127 | 0.169 | 0 |
| tfidf_lr | C_real+v2.0 | 1 | 25 | 0.120 | 0.036 | 0.116 | 0.052 | 0.720 | 0.722 | 0.074 | 0.074 | 0.127 | 0.210 | 0.114 | 0.202 | 0 |
| tfidf_lr | E_real+v3.0 | 1 | 25 | 0.135 | 0.036 | 0.130 | 0.055 | 0.733 | 0.732 | 0.081 | 0.079 | 0.142 | 0.229 | 0.125 | 0.212 | 0 |
| tfidf_lr | A_real_only | 3 | 25 | 0.132 | 0.046 | 0.118 | 0.051 | 0.747 | 0.735 | 0.084 | 0.083 | 0.134 | 0.223 | 0.114 | 0.194 | 0 |
| tfidf_lr | B_real+v1 | 3 | 25 | 0.152 | 0.050 | 0.122 | 0.052 | 0.758 | 0.746 | 0.092 | 0.087 | 0.172 | 0.243 | 0.136 | 0.198 | 0 |
| tfidf_lr | C_real+v2.0 | 3 | 25 | 0.138 | 0.046 | 0.124 | 0.057 | 0.752 | 0.740 | 0.093 | 0.089 | 0.141 | 0.231 | 0.112 | 0.192 | 0 |
| tfidf_lr | E_real+v3.0 | 3 | 25 | 0.162 | 0.052 | 0.137 | 0.060 | 0.761 | 0.746 | 0.091 | 0.087 | 0.162 | 0.227 | 0.122 | 0.171 | 0 |
| tfidf_lr | A_real_only | 5 | 25 | 0.137 | 0.043 | 0.119 | 0.045 | 0.758 | 0.733 | 0.093 | 0.083 | 0.132 | 0.245 | 0.107 | 0.202 | 0 |
| tfidf_lr | B_real+v1 | 5 | 25 | 0.159 | 0.055 | 0.130 | 0.057 | 0.771 | 0.748 | 0.099 | 0.085 | 0.142 | 0.239 | 0.115 | 0.198 | 0 |
| tfidf_lr | C_real+v2.0 | 5 | 25 | 0.142 | 0.046 | 0.125 | 0.050 | 0.761 | 0.735 | 0.099 | 0.089 | 0.125 | 0.273 | 0.104 | 0.235 | 0 |
| tfidf_lr | E_real+v3.0 | 5 | 25 | 0.167 | 0.055 | 0.140 | 0.062 | 0.770 | 0.735 | 0.097 | 0.083 | 0.143 | 0.243 | 0.120 | 0.200 | 0 |
| tfidf_lr_cw | A_real_only | 0 | 25 | 0.105 | 0.027 | 0.102 | 0.037 | 0.697 | 0.712 | 0.065 | 0.074 | 0.097 | 0.232 | 0.089 | 0.227 | 0 |
| tfidf_lr_cw | B_real+v1 | 0 | 25 | 0.125 | 0.032 | 0.115 | 0.038 | 0.705 | 0.713 | 0.072 | 0.077 | 0.145 | 0.231 | 0.122 | 0.202 | 0 |
| tfidf_lr_cw | C_real+v2.0 | 0 | 25 | 0.114 | 0.028 | 0.114 | 0.044 | 0.702 | 0.709 | 0.068 | 0.074 | 0.120 | 0.239 | 0.104 | 0.221 | 0 |
| tfidf_lr_cw | E_real+v3.0 | 0 | 25 | 0.134 | 0.037 | 0.129 | 0.054 | 0.713 | 0.717 | 0.075 | 0.078 | 0.135 | 0.268 | 0.119 | 0.243 | 0 |
| tfidf_lr_cw | A_real_only | 1 | 25 | 0.109 | 0.036 | 0.107 | 0.043 | 0.713 | 0.724 | 0.069 | 0.073 | 0.091 | 0.260 | 0.084 | 0.260 | 0 |
| tfidf_lr_cw | B_real+v1 | 1 | 25 | 0.123 | 0.032 | 0.112 | 0.034 | 0.736 | 0.740 | 0.082 | 0.082 | 0.130 | 0.206 | 0.111 | 0.186 | 0 |
| tfidf_lr_cw | C_real+v2.0 | 1 | 25 | 0.117 | 0.037 | 0.114 | 0.050 | 0.719 | 0.722 | 0.072 | 0.070 | 0.104 | 0.231 | 0.093 | 0.216 | 0 |
| tfidf_lr_cw | E_real+v3.0 | 1 | 25 | 0.132 | 0.037 | 0.123 | 0.046 | 0.735 | 0.738 | 0.080 | 0.084 | 0.147 | 0.250 | 0.123 | 0.216 | 0 |
| tfidf_lr_cw | A_real_only | 3 | 25 | 0.130 | 0.045 | 0.113 | 0.050 | 0.739 | 0.729 | 0.084 | 0.082 | 0.127 | 0.238 | 0.099 | 0.192 | 0 |
| tfidf_lr_cw | B_real+v1 | 3 | 25 | 0.147 | 0.048 | 0.119 | 0.048 | 0.753 | 0.741 | 0.090 | 0.085 | 0.168 | 0.264 | 0.134 | 0.221 | 0 |
| tfidf_lr_cw | C_real+v2.0 | 3 | 25 | 0.133 | 0.045 | 0.114 | 0.049 | 0.741 | 0.731 | 0.089 | 0.081 | 0.132 | 0.248 | 0.102 | 0.206 | 0 |
| tfidf_lr_cw | E_real+v3.0 | 3 | 25 | 0.160 | 0.050 | 0.132 | 0.060 | 0.757 | 0.746 | 0.090 | 0.088 | 0.168 | 0.223 | 0.135 | 0.181 | 0 |
| tfidf_lr_cw | A_real_only | 5 | 25 | 0.131 | 0.046 | 0.107 | 0.042 | 0.749 | 0.724 | 0.089 | 0.084 | 0.126 | 0.227 | 0.109 | 0.204 | 0 |
| tfidf_lr_cw | B_real+v1 | 5 | 25 | 0.154 | 0.055 | 0.128 | 0.055 | 0.765 | 0.745 | 0.097 | 0.085 | 0.141 | 0.252 | 0.115 | 0.214 | 0 |
| tfidf_lr_cw | C_real+v2.0 | 5 | 25 | 0.131 | 0.044 | 0.109 | 0.047 | 0.751 | 0.725 | 0.095 | 0.087 | 0.114 | 0.267 | 0.093 | 0.227 | 0 |
| tfidf_lr_cw | E_real+v3.0 | 5 | 25 | 0.164 | 0.054 | 0.134 | 0.058 | 0.765 | 0.734 | 0.093 | 0.085 | 0.143 | 0.226 | 0.113 | 0.175 | 0 |
| tfidf_svm_cw | A_real_only | 0 | 25 | 0.092 | 0.027 | 0.088 | 0.033 | 0.675 | 0.689 | 0.062 | 0.067 | 0.084 | 0.210 | 0.072 | 0.194 | 0 |
| tfidf_svm_cw | B_real+v1 | 0 | 25 | 0.109 | 0.027 | 0.098 | 0.035 | 0.688 | 0.693 | 0.065 | 0.070 | 0.113 | 0.211 | 0.099 | 0.192 | 0 |
| tfidf_svm_cw | C_real+v2.0 | 0 | 25 | 0.098 | 0.025 | 0.093 | 0.033 | 0.687 | 0.697 | 0.066 | 0.068 | 0.091 | 0.225 | 0.073 | 0.194 | 0 |
| tfidf_svm_cw | E_real+v3.0 | 0 | 25 | 0.110 | 0.033 | 0.101 | 0.036 | 0.694 | 0.689 | 0.069 | 0.070 | 0.108 | 0.221 | 0.095 | 0.204 | 0 |
| tfidf_svm_cw | A_real_only | 1 | 25 | 0.101 | 0.029 | 0.096 | 0.037 | 0.687 | 0.697 | 0.063 | 0.065 | 0.085 | 0.240 | 0.076 | 0.233 | 0 |
| tfidf_svm_cw | B_real+v1 | 1 | 25 | 0.113 | 0.030 | 0.106 | 0.033 | 0.717 | 0.722 | 0.079 | 0.081 | 0.139 | 0.190 | 0.118 | 0.175 | 0 |
| tfidf_svm_cw | C_real+v2.0 | 1 | 25 | 0.102 | 0.028 | 0.093 | 0.030 | 0.695 | 0.696 | 0.064 | 0.062 | 0.108 | 0.183 | 0.092 | 0.169 | 0 |
| tfidf_svm_cw | E_real+v3.0 | 1 | 25 | 0.120 | 0.033 | 0.108 | 0.040 | 0.712 | 0.715 | 0.073 | 0.076 | 0.124 | 0.221 | 0.104 | 0.198 | 0 |
| tfidf_svm_cw | A_real_only | 3 | 25 | 0.105 | 0.034 | 0.092 | 0.036 | 0.697 | 0.684 | 0.070 | 0.069 | 0.098 | 0.252 | 0.080 | 0.221 | 0 |
| tfidf_svm_cw | B_real+v1 | 3 | 25 | 0.130 | 0.042 | 0.118 | 0.058 | 0.723 | 0.711 | 0.078 | 0.069 | 0.147 | 0.199 | 0.115 | 0.169 | 0 |
| tfidf_svm_cw | C_real+v2.0 | 3 | 25 | 0.114 | 0.041 | 0.092 | 0.047 | 0.706 | 0.688 | 0.068 | 0.065 | 0.113 | 0.181 | 0.073 | 0.130 | 0 |
| tfidf_svm_cw | E_real+v3.0 | 3 | 25 | 0.128 | 0.033 | 0.108 | 0.034 | 0.724 | 0.713 | 0.078 | 0.073 | 0.146 | 0.198 | 0.117 | 0.161 | 0 |
| tfidf_svm_cw | A_real_only | 5 | 25 | 0.107 | 0.040 | 0.087 | 0.031 | 0.705 | 0.673 | 0.069 | 0.064 | 0.098 | 0.225 | 0.076 | 0.186 | 0 |
| tfidf_svm_cw | B_real+v1 | 5 | 25 | 0.138 | 0.048 | 0.126 | 0.059 | 0.733 | 0.715 | 0.081 | 0.074 | 0.126 | 0.202 | 0.108 | 0.186 | 0 |
| tfidf_svm_cw | C_real+v2.0 | 5 | 25 | 0.112 | 0.041 | 0.091 | 0.043 | 0.714 | 0.678 | 0.077 | 0.065 | 0.109 | 0.238 | 0.085 | 0.204 | 0 |
| tfidf_svm_cw | E_real+v3.0 | 5 | 25 | 0.135 | 0.040 | 0.109 | 0.036 | 0.735 | 0.709 | 0.078 | 0.077 | 0.129 | 0.199 | 0.104 | 0.161 | 0 |


Paired grouped-CV comparisons (Nadeau-Bengio corrected t):

| model | comparison | x | y | n_folds | d_outer_ap_mean | d_outer_ap_nb_p_two_sided | d_outerclean_ap_mean | d_outerclean_ap_n_positive | d_outerclean_ap_nb_p_two_sided |
|---|---|---|---|---|---|---|---|---|---|
| deberta | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | 25 | 0.009 | 0.807 | 0.019 | 16 | 0.643 |
| deberta | F_vs_A | F_real+aux/ctx5 | A_real_only/ctx5 | 25 | 0.003 | 0.934 | -0.005 | 16 | 0.883 |
| deberta | G_vs_E | G_real+v3.0+aux/ctx5 | E_real+v3.0/ctx5 | 25 | 0.010 | 0.704 | -0.002 | 14 | 0.939 |
| deberta | G_vs_A | G_real+v3.0+aux/ctx5 | A_real_only/ctx5 | 25 | 0.020 | 0.633 | 0.017 | 16 | 0.688 |
| distilbert | E_vs_A | E_real+v3.0/ctx0 | A_real_only/ctx0 | 25 | 0.013 | 0.471 | 0.000 | 16 | 0.999 |
| distilbert | E_vs_B | E_real+v3.0/ctx0 | B_real+v1/ctx0 | 25 | -0.001 | 0.930 | -0.008 | 9 | 0.625 |
| distilbert | E_vs_C | E_real+v3.0/ctx0 | C_real+v2.0/ctx0 | 25 | 0.003 | 0.895 | 0.005 | 18 | 0.758 |
| distilbert | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.015 | 0.293 | 0.008 | 15 | 0.659 |
| distilbert | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.011 | 0.412 | -0.005 | 8 | 0.747 |
| distilbert | F_vs_A | F_real+aux/ctx0 | A_real_only/ctx0 | 25 | 0.003 | 0.851 | -0.004 | 11 | 0.789 |
| distilbert | G_vs_E | G_real+v3.0+aux/ctx0 | E_real+v3.0/ctx0 | 25 | 0.006 | 0.645 | 0.004 | 14 | 0.685 |
| distilbert | G_vs_A | G_real+v3.0+aux/ctx0 | A_real_only/ctx0 | 25 | 0.020 | 0.265 | 0.005 | 17 | 0.767 |
| distilbert | E_vs_A | E_real+v3.0/ctx3 | A_real_only/ctx3 | 25 | 0.024 | 0.261 | 0.017 | 17 | 0.487 |
| distilbert | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | 25 | 0.018 | 0.500 | 0.006 | 14 | 0.815 |
| distilbert | E_vs_B | E_real+v3.0/ctx5 | B_real+v1/ctx5 | 25 | 0.004 | 0.865 | 0.003 | 11 | 0.908 |
| distilbert | E_vs_C | E_real+v3.0/ctx5 | C_real+v2.0/ctx5 | 25 | 0.007 | 0.700 | 0.006 | 12 | 0.764 |
| distilbert | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.014 | 0.505 | 0.003 | 12 | 0.906 |
| distilbert | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.011 | 0.603 | 0.000 | 12 | 0.997 |
| distilbert | F_vs_A | F_real+aux/ctx5 | A_real_only/ctx5 | 25 | 0.006 | 0.752 | -0.011 | 9 | 0.622 |
| distilbert | G_vs_E | G_real+v3.0+aux/ctx5 | E_real+v3.0/ctx5 | 25 | 0.001 | 0.937 | -0.002 | 13 | 0.886 |
| distilbert | G_vs_A | G_real+v3.0+aux/ctx5 | A_real_only/ctx5 | 25 | 0.019 | 0.505 | 0.004 | 16 | 0.871 |
| distilbert | ctx3_vs_ctx0_A | A_real_only/ctx3 | A_real_only/ctx0 | 25 | 0.027 | 0.255 | 0.014 | 16 | 0.649 |
| distilbert | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.047 | 0.151 | 0.024 | 17 | 0.465 |
| distilbert | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.046 | 0.023 | 0.019 | 16 | 0.399 |
| distilbert | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.047 | 0.042 | 0.029 | 20 | 0.224 |
| distilbert | ctx3_vs_ctx0_E | E_real+v3.0/ctx3 | E_real+v3.0/ctx0 | 25 | 0.038 | 0.023 | 0.030 | 15 | 0.233 |
| distilbert | ctx5_vs_ctx0_E | E_real+v3.0/ctx5 | E_real+v3.0/ctx0 | 25 | 0.051 | 0.014 | 0.030 | 16 | 0.258 |
| distilbert | ctx5_vs_ctx0_F | F_real+aux/ctx5 | F_real+aux/ctx0 | 25 | 0.050 | 0.170 | 0.017 | 17 | 0.595 |
| distilbert | ctx5_vs_ctx0_G | G_real+v3.0+aux/ctx5 | G_real+v3.0+aux/ctx0 | 25 | 0.046 | 0.092 | 0.024 | 19 | 0.358 |
| tfidf_lr | E_vs_A | E_real+v3.0/ctx0 | A_real_only/ctx0 | 25 | 0.034 | 0.024 | 0.022 | 20 | 0.112 |
| tfidf_lr | E_vs_B | E_real+v3.0/ctx0 | B_real+v1/ctx0 | 25 | 0.008 | 0.639 | 0.009 | 17 | 0.610 |
| tfidf_lr | E_vs_C | E_real+v3.0/ctx0 | C_real+v2.0/ctx0 | 25 | 0.020 | 0.298 | 0.012 | 19 | 0.521 |
| tfidf_lr | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.025 | 0.071 | 0.013 | 16 | 0.433 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.014 | 0.213 | 0.010 | 15 | 0.414 |
| tfidf_lr | E_vs_A | E_real+v3.0/ctx1 | A_real_only/ctx1 | 25 | 0.024 | 0.223 | 0.020 | 18 | 0.388 |
| tfidf_lr | E_vs_B | E_real+v3.0/ctx1 | B_real+v1/ctx1 | 25 | 0.007 | 0.659 | 0.013 | 14 | 0.504 |
| tfidf_lr | E_vs_C | E_real+v3.0/ctx1 | C_real+v2.0/ctx1 | 25 | 0.015 | 0.452 | 0.014 | 17 | 0.534 |
| tfidf_lr | B_vs_A | B_real+v1/ctx1 | A_real_only/ctx1 | 25 | 0.017 | 0.259 | 0.007 | 17 | 0.685 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx1 | A_real_only/ctx1 | 25 | 0.009 | 0.304 | 0.006 | 18 | 0.569 |
| tfidf_lr | E_vs_A | E_real+v3.0/ctx3 | A_real_only/ctx3 | 25 | 0.031 | 0.106 | 0.019 | 22 | 0.184 |
| tfidf_lr | E_vs_B | E_real+v3.0/ctx3 | B_real+v1/ctx3 | 25 | 0.010 | 0.649 | 0.014 | 16 | 0.489 |
| tfidf_lr | E_vs_C | E_real+v3.0/ctx3 | C_real+v2.0/ctx3 | 25 | 0.024 | 0.246 | 0.013 | 18 | 0.419 |
| tfidf_lr | B_vs_A | B_real+v1/ctx3 | A_real_only/ctx3 | 25 | 0.020 | 0.133 | 0.005 | 14 | 0.750 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx3 | A_real_only/ctx3 | 25 | 0.007 | 0.413 | 0.006 | 15 | 0.544 |
| tfidf_lr | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | 25 | 0.030 | 0.107 | 0.022 | 18 | 0.256 |
| tfidf_lr | E_vs_B | E_real+v3.0/ctx5 | B_real+v1/ctx5 | 25 | 0.008 | 0.743 | 0.010 | 17 | 0.671 |
| tfidf_lr | E_vs_C | E_real+v3.0/ctx5 | C_real+v2.0/ctx5 | 25 | 0.024 | 0.129 | 0.015 | 15 | 0.363 |
| tfidf_lr | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.022 | 0.168 | 0.011 | 18 | 0.502 |
| tfidf_lr | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.005 | 0.537 | 0.006 | 17 | 0.506 |
| tfidf_lr | ctx1_vs_ctx0_A | A_real_only/ctx1 | A_real_only/ctx0 | 25 | 0.001 | 0.954 | -0.003 | 13 | 0.895 |
| tfidf_lr | ctx3_vs_ctx0_A | A_real_only/ctx3 | A_real_only/ctx0 | 25 | 0.022 | 0.378 | 0.005 | 10 | 0.864 |
| tfidf_lr | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.027 | 0.237 | 0.006 | 12 | 0.834 |
| tfidf_lr | ctx1_vs_ctx0_B | B_real+v1/ctx1 | B_real+v1/ctx0 | 25 | -0.007 | 0.601 | -0.009 | 10 | 0.680 |
| tfidf_lr | ctx3_vs_ctx0_B | B_real+v1/ctx3 | B_real+v1/ctx0 | 25 | 0.017 | 0.548 | -0.004 | 13 | 0.910 |
| tfidf_lr | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.024 | 0.434 | 0.004 | 13 | 0.909 |
| tfidf_lr | ctx1_vs_ctx0_C | C_real+v2.0/ctx1 | C_real+v2.0/ctx0 | 25 | -0.003 | 0.855 | -0.007 | 8 | 0.748 |
| tfidf_lr | ctx3_vs_ctx0_C | C_real+v2.0/ctx3 | C_real+v2.0/ctx0 | 25 | 0.015 | 0.534 | 0.001 | 10 | 0.963 |
| tfidf_lr | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.019 | 0.450 | 0.003 | 13 | 0.930 |
| tfidf_lr | ctx1_vs_ctx0_E | E_real+v3.0/ctx1 | E_real+v3.0/ctx0 | 25 | -0.008 | 0.609 | -0.005 | 15 | 0.828 |
| tfidf_lr | ctx3_vs_ctx0_E | E_real+v3.0/ctx3 | E_real+v3.0/ctx0 | 25 | 0.019 | 0.493 | 0.002 | 10 | 0.962 |
| tfidf_lr | ctx5_vs_ctx0_E | E_real+v3.0/ctx5 | E_real+v3.0/ctx0 | 25 | 0.023 | 0.445 | 0.006 | 12 | 0.900 |
| tfidf_lr_cw | E_vs_A | E_real+v3.0/ctx0 | A_real_only/ctx0 | 25 | 0.029 | 0.034 | 0.027 | 22 | 0.092 |
| tfidf_lr_cw | E_vs_B | E_real+v3.0/ctx0 | B_real+v1/ctx0 | 25 | 0.009 | 0.570 | 0.014 | 18 | 0.426 |
| tfidf_lr_cw | E_vs_C | E_real+v3.0/ctx0 | C_real+v2.0/ctx0 | 25 | 0.020 | 0.228 | 0.015 | 17 | 0.498 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.020 | 0.076 | 0.013 | 18 | 0.262 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.009 | 0.366 | 0.013 | 15 | 0.406 |
| tfidf_lr_cw | E_vs_A | E_real+v3.0/ctx1 | A_real_only/ctx1 | 25 | 0.023 | 0.190 | 0.016 | 16 | 0.353 |
| tfidf_lr_cw | E_vs_B | E_real+v3.0/ctx1 | B_real+v1/ctx1 | 25 | 0.008 | 0.565 | 0.010 | 15 | 0.499 |
| tfidf_lr_cw | E_vs_C | E_real+v3.0/ctx1 | C_real+v2.0/ctx1 | 25 | 0.015 | 0.419 | 0.009 | 16 | 0.596 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx1 | A_real_only/ctx1 | 25 | 0.015 | 0.198 | 0.005 | 17 | 0.738 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx1 | A_real_only/ctx1 | 25 | 0.009 | 0.307 | 0.007 | 16 | 0.597 |
| tfidf_lr_cw | E_vs_A | E_real+v3.0/ctx3 | A_real_only/ctx3 | 25 | 0.030 | 0.172 | 0.019 | 21 | 0.228 |
| tfidf_lr_cw | E_vs_B | E_real+v3.0/ctx3 | B_real+v1/ctx3 | 25 | 0.012 | 0.584 | 0.014 | 16 | 0.572 |
| tfidf_lr_cw | E_vs_C | E_real+v3.0/ctx3 | C_real+v2.0/ctx3 | 25 | 0.026 | 0.243 | 0.018 | 20 | 0.370 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx3 | A_real_only/ctx3 | 25 | 0.018 | 0.164 | 0.006 | 16 | 0.681 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx3 | A_real_only/ctx3 | 25 | 0.004 | 0.690 | 0.001 | 15 | 0.909 |
| tfidf_lr_cw | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | 25 | 0.034 | 0.192 | 0.026 | 19 | 0.172 |
| tfidf_lr_cw | E_vs_B | E_real+v3.0/ctx5 | B_real+v1/ctx5 | 25 | 0.010 | 0.690 | 0.005 | 12 | 0.818 |
| tfidf_lr_cw | E_vs_C | E_real+v3.0/ctx5 | C_real+v2.0/ctx5 | 25 | 0.033 | 0.129 | 0.025 | 20 | 0.229 |
| tfidf_lr_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.024 | 0.084 | 0.021 | 20 | 0.179 |
| tfidf_lr_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.000 | 0.979 | 0.002 | 12 | 0.844 |
| tfidf_lr_cw | ctx1_vs_ctx0_A | A_real_only/ctx1 | A_real_only/ctx0 | 25 | 0.004 | 0.825 | 0.005 | 12 | 0.800 |
| tfidf_lr_cw | ctx3_vs_ctx0_A | A_real_only/ctx3 | A_real_only/ctx0 | 25 | 0.025 | 0.363 | 0.011 | 12 | 0.684 |
| tfidf_lr_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.026 | 0.351 | 0.006 | 11 | 0.816 |
| tfidf_lr_cw | ctx1_vs_ctx0_B | B_real+v1/ctx1 | B_real+v1/ctx0 | 25 | -0.001 | 0.925 | -0.003 | 14 | 0.848 |
| tfidf_lr_cw | ctx3_vs_ctx0_B | B_real+v1/ctx3 | B_real+v1/ctx0 | 25 | 0.022 | 0.393 | 0.004 | 13 | 0.876 |
| tfidf_lr_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.030 | 0.327 | 0.013 | 14 | 0.662 |
| tfidf_lr_cw | ctx1_vs_ctx0_C | C_real+v2.0/ctx1 | C_real+v2.0/ctx0 | 25 | 0.003 | 0.870 | -0.001 | 11 | 0.971 |
| tfidf_lr_cw | ctx3_vs_ctx0_C | C_real+v2.0/ctx3 | C_real+v2.0/ctx0 | 25 | 0.019 | 0.439 | -0.000 | 12 | 0.992 |
| tfidf_lr_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.017 | 0.483 | -0.005 | 13 | 0.835 |
| tfidf_lr_cw | ctx1_vs_ctx0_E | E_real+v3.0/ctx1 | E_real+v3.0/ctx0 | 25 | -0.002 | 0.894 | -0.006 | 14 | 0.772 |
| tfidf_lr_cw | ctx3_vs_ctx0_E | E_real+v3.0/ctx3 | E_real+v3.0/ctx0 | 25 | 0.026 | 0.350 | 0.003 | 12 | 0.929 |
| tfidf_lr_cw | ctx5_vs_ctx0_E | E_real+v3.0/ctx5 | E_real+v3.0/ctx0 | 25 | 0.030 | 0.319 | 0.005 | 14 | 0.908 |
| tfidf_svm_cw | E_vs_A | E_real+v3.0/ctx0 | A_real_only/ctx0 | 25 | 0.018 | 0.168 | 0.013 | 19 | 0.283 |
| tfidf_svm_cw | E_vs_B | E_real+v3.0/ctx0 | B_real+v1/ctx0 | 25 | 0.002 | 0.895 | 0.003 | 13 | 0.843 |
| tfidf_svm_cw | E_vs_C | E_real+v3.0/ctx0 | C_real+v2.0/ctx0 | 25 | 0.012 | 0.375 | 0.007 | 17 | 0.617 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | 25 | 0.016 | 0.039 | 0.010 | 17 | 0.289 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | 25 | 0.006 | 0.411 | 0.005 | 18 | 0.527 |
| tfidf_svm_cw | E_vs_A | E_real+v3.0/ctx1 | A_real_only/ctx1 | 25 | 0.019 | 0.218 | 0.011 | 18 | 0.419 |
| tfidf_svm_cw | E_vs_B | E_real+v3.0/ctx1 | B_real+v1/ctx1 | 25 | 0.008 | 0.621 | 0.002 | 12 | 0.878 |
| tfidf_svm_cw | E_vs_C | E_real+v3.0/ctx1 | C_real+v2.0/ctx1 | 25 | 0.018 | 0.266 | 0.015 | 20 | 0.270 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx1 | A_real_only/ctx1 | 25 | 0.011 | 0.250 | 0.009 | 18 | 0.451 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx1 | A_real_only/ctx1 | 25 | 0.001 | 0.883 | -0.004 | 10 | 0.746 |
| tfidf_svm_cw | E_vs_A | E_real+v3.0/ctx3 | A_real_only/ctx3 | 25 | 0.023 | 0.227 | 0.016 | 20 | 0.287 |
| tfidf_svm_cw | E_vs_B | E_real+v3.0/ctx3 | B_real+v1/ctx3 | 25 | -0.002 | 0.915 | -0.010 | 12 | 0.661 |
| tfidf_svm_cw | E_vs_C | E_real+v3.0/ctx3 | C_real+v2.0/ctx3 | 25 | 0.015 | 0.497 | 0.016 | 19 | 0.429 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx3 | A_real_only/ctx3 | 25 | 0.025 | 0.099 | 0.026 | 19 | 0.180 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx3 | A_real_only/ctx3 | 25 | 0.008 | 0.428 | 0.000 | 15 | 0.997 |
| tfidf_svm_cw | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | 25 | 0.028 | 0.198 | 0.021 | 20 | 0.149 |
| tfidf_svm_cw | E_vs_B | E_real+v3.0/ctx5 | B_real+v1/ctx5 | 25 | -0.003 | 0.889 | -0.017 | 12 | 0.496 |
| tfidf_svm_cw | E_vs_C | E_real+v3.0/ctx5 | C_real+v2.0/ctx5 | 25 | 0.023 | 0.257 | 0.018 | 22 | 0.386 |
| tfidf_svm_cw | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | 25 | 0.031 | 0.104 | 0.039 | 23 | 0.077 |
| tfidf_svm_cw | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | 25 | 0.005 | 0.700 | 0.004 | 14 | 0.812 |
| tfidf_svm_cw | ctx1_vs_ctx0_A | A_real_only/ctx1 | A_real_only/ctx0 | 25 | 0.009 | 0.549 | 0.009 | 15 | 0.560 |
| tfidf_svm_cw | ctx3_vs_ctx0_A | A_real_only/ctx3 | A_real_only/ctx0 | 25 | 0.013 | 0.506 | 0.004 | 12 | 0.856 |
| tfidf_svm_cw | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | 25 | 0.015 | 0.513 | -0.001 | 11 | 0.972 |
| tfidf_svm_cw | ctx1_vs_ctx0_B | B_real+v1/ctx1 | B_real+v1/ctx0 | 25 | 0.004 | 0.776 | 0.008 | 15 | 0.572 |
| tfidf_svm_cw | ctx3_vs_ctx0_B | B_real+v1/ctx3 | B_real+v1/ctx0 | 25 | 0.022 | 0.322 | 0.020 | 14 | 0.499 |
| tfidf_svm_cw | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | 25 | 0.029 | 0.250 | 0.028 | 15 | 0.417 |
| tfidf_svm_cw | ctx1_vs_ctx0_C | C_real+v2.0/ctx1 | C_real+v2.0/ctx0 | 25 | 0.004 | 0.730 | -0.000 | 11 | 0.976 |
| tfidf_svm_cw | ctx3_vs_ctx0_C | C_real+v2.0/ctx3 | C_real+v2.0/ctx0 | 25 | 0.016 | 0.464 | -0.002 | 11 | 0.937 |
| tfidf_svm_cw | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | 25 | 0.014 | 0.543 | -0.002 | 10 | 0.920 |
| tfidf_svm_cw | ctx1_vs_ctx0_E | E_real+v3.0/ctx1 | E_real+v3.0/ctx0 | 25 | 0.010 | 0.415 | 0.007 | 15 | 0.638 |
| tfidf_svm_cw | ctx3_vs_ctx0_E | E_real+v3.0/ctx3 | E_real+v3.0/ctx0 | 25 | 0.018 | 0.212 | 0.007 | 13 | 0.705 |
| tfidf_svm_cw | ctx5_vs_ctx0_E | E_real+v3.0/ctx5 | E_real+v3.0/ctx0 | 25 | 0.024 | 0.213 | 0.008 | 14 | 0.726 |


## 3. Target verdict (precision >= 0.60 AND recall >= 0.60; uncontaminated arms)

- Selected on dev: **distilbert__C__ctx5__cell**
- Dev target met: False
- Test verdict: 0/5 seeds met 60/60 on dev and test (needs >= 3) -> meets: False. seed 11: TARGET_NOT_MET_ON_DEV, P=0.500, R=0.286; seed 22: TARGET_NOT_MET_ON_DEV, P=0.222, R=0.571; seed 33: TARGET_NOT_MET_ON_DEV, P=0.340, R=0.457; seed 44: TARGET_NOT_MET_ON_DEV, P=0.319, R=0.429; seed 55: TARGET_NOT_MET_ON_DEV, P=0.414, R=0.343
- Grouped-CV confirmation: pooled P=0.220, R=0.257 over 25 folds (0 folds met 60/60 on inner calibration; 0 met it on the outer fold); meets: False
- **Overall: TARGET NOT MET ON DEV: no configuration reached precision >= 0.60 and recall >= 0.60 on dev; no target claim is made**

## 4. Fixed split (transformers: mean +/- SD over matched seeds)

| model | arm | ctx | contaminated_dev_test | n_runs | n_dev_target_met | dev_best_precision_at_recall60_median | dev_ap_mean | test_ap_mean | test_ap_sd | test_roc_auc_mean | test_precision_mean | test_recall_mean | test_f1_mean | test_best_precision_at_recall60_mean | test_top2pct_precision_mean |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| deberta | A_real_only | 5 | False | 3 | 0 | 0.172 | 0.170 | 0.296 | 0.031 | 0.871 | 0.356 | 0.324 | 0.303 | 0.193 | 0.467 |
| deberta | E_real+v3.0 | 5 | True | 3 | 0 | 0.152 | 0.134 | 0.389 | 0.056 | 0.909 | 0.215 | 0.705 | 0.329 | 0.325 | 0.467 |
| deberta | F_real+aux | 5 | False | 3 | 0 | 0.122 | 0.214 | 0.328 | 0.021 | 0.880 | 0.425 | 0.371 | 0.355 | 0.230 | 0.483 |
| deberta | G_real+v3.0+aux | 5 | True | 3 | 0 | 0.138 | 0.160 | 0.443 | 0.038 | 0.912 | 0.268 | 0.590 | 0.365 | 0.295 | 0.567 |
| deberta_ens3 | A_real_only | 5 | False | 1 | 0 | 0.128 | 0.189 | 0.339 | 0.000 | 0.888 | 0.440 | 0.314 | 0.367 | 0.214 | 0.500 |
| deberta_ens3 | E_real+v3.0 | 5 | True | 1 | 0 | 0.155 | 0.140 | 0.403 | 0.000 | 0.917 | 0.250 | 0.743 | 0.374 | 0.339 | 0.550 |
| deberta_ens3 | F_real+aux | 5 | False | 1 | 0 | 0.136 | 0.220 | 0.364 | 0.000 | 0.891 | 0.526 | 0.286 | 0.370 | 0.241 | 0.500 |
| deberta_ens3 | G_real+v3.0+aux | 5 | True | 1 | 0 | 0.169 | 0.154 | 0.474 | 0.000 | 0.920 | 0.243 | 0.714 | 0.362 | 0.368 | 0.650 |
| distilbert | A_real_only | 0 | False | 5 | 0 | 0.076 | 0.141 | 0.273 | 0.031 | 0.841 | 0.342 | 0.320 | 0.306 | 0.142 | 0.390 |
| distilbert | B_real+v1 | 0 | False | 5 | 0 | 0.080 | 0.163 | 0.308 | 0.047 | 0.865 | 0.464 | 0.269 | 0.337 | 0.230 | 0.440 |
| distilbert | C_real+v2.0 | 0 | False | 5 | 0 | 0.093 | 0.208 | 0.307 | 0.035 | 0.863 | 0.391 | 0.349 | 0.340 | 0.207 | 0.430 |
| distilbert | E_real+v3.0 | 0 | True | 5 | 0 | 0.069 | 0.177 | 0.346 | 0.034 | 0.866 | 0.315 | 0.486 | 0.381 | 0.229 | 0.500 |
| distilbert | F_real+aux | 0 | False | 5 | 0 | 0.078 | 0.150 | 0.268 | 0.024 | 0.847 | 0.345 | 0.394 | 0.343 | 0.171 | 0.340 |
| distilbert | G_real+v3.0+aux | 0 | True | 5 | 0 | 0.067 | 0.155 | 0.334 | 0.037 | 0.864 | 0.287 | 0.491 | 0.357 | 0.217 | 0.510 |
| distilbert | A_real_only | 3 | False | 5 | 0 | 0.114 | 0.178 | 0.254 | 0.068 | 0.815 | 0.308 | 0.269 | 0.277 | 0.164 | 0.330 |
| distilbert | B_real+v1 | 3 | False | 5 | 0 | 0.133 | 0.247 | 0.371 | 0.016 | 0.870 | 0.443 | 0.423 | 0.424 | 0.279 | 0.490 |
| distilbert | C_real+v2.0 | 3 | False | 5 | 0 | 0.155 | 0.263 | 0.380 | 0.062 | 0.850 | 0.435 | 0.320 | 0.357 | 0.248 | 0.480 |
| distilbert | E_real+v3.0 | 3 | True | 5 | 0 | 0.124 | 0.187 | 0.349 | 0.070 | 0.872 | 0.315 | 0.526 | 0.385 | 0.279 | 0.470 |
| distilbert | F_real+aux | 3 | False | 5 | 0 | 0.122 | 0.183 | 0.315 | 0.054 | 0.838 | 0.358 | 0.297 | 0.311 | 0.178 | 0.450 |
| distilbert | G_real+v3.0+aux | 3 | True | 5 | 0 | 0.135 | 0.178 | 0.378 | 0.045 | 0.874 | 0.379 | 0.434 | 0.383 | 0.288 | 0.490 |
| distilbert | A_real_only | 5 | False | 5 | 0 | 0.130 | 0.199 | 0.246 | 0.078 | 0.803 | 0.353 | 0.269 | 0.279 | 0.124 | 0.360 |
| distilbert | B_real+v1 | 5 | False | 5 | 0 | 0.144 | 0.246 | 0.378 | 0.026 | 0.873 | 0.406 | 0.446 | 0.375 | 0.291 | 0.500 |
| distilbert | C_real+v2.0 | 5 | False | 5 | 0 | 0.218 | 0.253 | 0.381 | 0.060 | 0.841 | 0.359 | 0.417 | 0.363 | 0.197 | 0.540 |
| distilbert | E_real+v3.0 | 5 | True | 5 | 0 | 0.149 | 0.193 | 0.379 | 0.075 | 0.884 | 0.326 | 0.543 | 0.398 | 0.250 | 0.510 |
| distilbert | F_real+aux | 5 | False | 5 | 0 | 0.129 | 0.222 | 0.331 | 0.075 | 0.847 | 0.328 | 0.366 | 0.335 | 0.174 | 0.500 |
| distilbert | G_real+v3.0+aux | 5 | True | 5 | 0 | 0.138 | 0.184 | 0.408 | 0.057 | 0.893 | 0.339 | 0.543 | 0.397 | 0.301 | 0.540 |
| distilbert_ens5 | A_real_only | 0 | False | 1 | 0 | 0.076 | 0.154 | 0.294 | 0.000 | 0.859 | 0.378 | 0.400 | 0.389 | 0.171 | 0.450 |
| distilbert_ens5 | B_real+v1 | 0 | False | 1 | 0 | 0.094 | 0.182 | 0.328 | 0.000 | 0.880 | 0.385 | 0.143 | 0.208 | 0.247 | 0.450 |
| distilbert_ens5 | C_real+v2.0 | 0 | False | 1 | 0 | 0.096 | 0.222 | 0.334 | 0.000 | 0.878 | 0.327 | 0.457 | 0.381 | 0.232 | 0.450 |
| distilbert_ens5 | E_real+v3.0 | 0 | True | 1 | 0 | 0.091 | 0.188 | 0.367 | 0.000 | 0.872 | 0.316 | 0.514 | 0.391 | 0.223 | 0.550 |
| distilbert_ens5 | F_real+aux | 0 | False | 1 | 0 | 0.088 | 0.155 | 0.278 | 0.000 | 0.857 | 0.333 | 0.486 | 0.395 | 0.165 | 0.400 |
| distilbert_ens5 | G_real+v3.0+aux | 0 | True | 1 | 0 | 0.073 | 0.188 | 0.347 | 0.000 | 0.875 | 0.269 | 0.514 | 0.353 | 0.250 | 0.500 |
| distilbert_ens5 | A_real_only | 3 | False | 1 | 0 | 0.122 | 0.191 | 0.305 | 0.000 | 0.838 | 0.282 | 0.314 | 0.297 | 0.156 | 0.400 |
| distilbert_ens5 | B_real+v1 | 3 | False | 1 | 0 | 0.131 | 0.260 | 0.404 | 0.000 | 0.879 | 0.412 | 0.400 | 0.406 | 0.349 | 0.500 |
| distilbert_ens5 | C_real+v2.0 | 3 | False | 1 | 0 | 0.139 | 0.299 | 0.408 | 0.000 | 0.858 | 0.364 | 0.343 | 0.353 | 0.269 | 0.600 |
| distilbert_ens5 | E_real+v3.0 | 3 | True | 1 | 0 | 0.128 | 0.182 | 0.409 | 0.000 | 0.884 | 0.247 | 0.600 | 0.350 | 0.404 | 0.450 |
| distilbert_ens5 | F_real+aux | 3 | False | 1 | 0 | 0.122 | 0.206 | 0.334 | 0.000 | 0.862 | 0.562 | 0.257 | 0.353 | 0.169 | 0.450 |
| distilbert_ens5 | G_real+v3.0+aux | 3 | True | 1 | 0 | 0.156 | 0.180 | 0.393 | 0.000 | 0.886 | 0.361 | 0.371 | 0.366 | 0.396 | 0.450 |
| distilbert_ens5 | A_real_only | 5 | False | 1 | 0 | 0.142 | 0.207 | 0.254 | 0.000 | 0.824 | 0.438 | 0.200 | 0.275 | 0.112 | 0.350 |
| distilbert_ens5 | B_real+v1 | 5 | False | 1 | 0 | 0.156 | 0.256 | 0.412 | 0.000 | 0.880 | 0.450 | 0.514 | 0.480 | 0.267 | 0.550 |
| distilbert_ens5 | C_real+v2.0 | 5 | False | 1 | 0 | 0.185 | 0.289 | 0.420 | 0.000 | 0.854 | 0.424 | 0.400 | 0.412 | 0.204 | 0.600 |
| distilbert_ens5 | E_real+v3.0 | 5 | True | 1 | 0 | 0.195 | 0.193 | 0.401 | 0.000 | 0.895 | 0.264 | 0.657 | 0.377 | 0.296 | 0.550 |
| distilbert_ens5 | F_real+aux | 5 | False | 1 | 0 | 0.149 | 0.248 | 0.330 | 0.000 | 0.868 | 0.476 | 0.286 | 0.357 | 0.136 | 0.500 |
| distilbert_ens5 | G_real+v3.0+aux | 5 | True | 1 | 0 | 0.179 | 0.201 | 0.421 | 0.000 | 0.900 | 0.289 | 0.629 | 0.396 | 0.319 | 0.500 |
| tfidf_lr | A_real_only | 0 | False | 1 | 0 | 0.054 | 0.095 | 0.146 | 0.000 | 0.742 | 0.189 | 0.200 | 0.194 | 0.070 | 0.300 |
| tfidf_lr | B_real+v1 | 0 | False | 1 | 0 | 0.056 | 0.180 | 0.169 | 0.000 | 0.767 | 0.286 | 0.229 | 0.254 | 0.111 | 0.250 |
| tfidf_lr | C_real+v2.0 | 0 | False | 1 | 0 | 0.065 | 0.136 | 0.157 | 0.000 | 0.770 | 0.263 | 0.286 | 0.274 | 0.113 | 0.350 |
| tfidf_lr | E_real+v3.0 | 0 | True | 1 | 0 | 0.048 | 0.131 | 0.189 | 0.000 | 0.800 | 0.296 | 0.229 | 0.258 | 0.105 | 0.400 |
| tfidf_lr | A_real_only | 1 | False | 1 | 0 | 0.066 | 0.078 | 0.148 | 0.000 | 0.791 | 0.138 | 0.457 | 0.212 | 0.119 | 0.150 |
| tfidf_lr | B_real+v1 | 1 | False | 1 | 0 | 0.063 | 0.130 | 0.187 | 0.000 | 0.811 | 0.333 | 0.257 | 0.290 | 0.167 | 0.350 |
| tfidf_lr | C_real+v2.0 | 1 | False | 1 | 0 | 0.074 | 0.109 | 0.161 | 0.000 | 0.790 | 0.159 | 0.400 | 0.228 | 0.091 | 0.350 |
| tfidf_lr | E_real+v3.0 | 1 | True | 1 | 0 | 0.061 | 0.091 | 0.202 | 0.000 | 0.835 | 0.169 | 0.286 | 0.213 | 0.142 | 0.350 |
| tfidf_lr | A_real_only | 3 | False | 1 | 0 | 0.079 | 0.098 | 0.148 | 0.000 | 0.798 | 0.184 | 0.457 | 0.262 | 0.143 | 0.200 |
| tfidf_lr | B_real+v1 | 3 | False | 1 | 0 | 0.096 | 0.155 | 0.244 | 0.000 | 0.809 | 0.250 | 0.343 | 0.289 | 0.150 | 0.400 |
| tfidf_lr | C_real+v2.0 | 3 | False | 1 | 0 | 0.090 | 0.109 | 0.147 | 0.000 | 0.794 | 0.149 | 0.371 | 0.213 | 0.134 | 0.200 |
| tfidf_lr | E_real+v3.0 | 3 | True | 1 | 0 | 0.078 | 0.118 | 0.278 | 0.000 | 0.841 | 0.302 | 0.371 | 0.333 | 0.191 | 0.350 |
| tfidf_lr | A_real_only | 5 | False | 1 | 0 | 0.100 | 0.093 | 0.188 | 0.000 | 0.831 | 0.126 | 0.314 | 0.180 | 0.118 | 0.200 |
| tfidf_lr | B_real+v1 | 5 | False | 1 | 0 | 0.091 | 0.136 | 0.302 | 0.000 | 0.842 | 0.210 | 0.371 | 0.268 | 0.115 | 0.450 |
| tfidf_lr | C_real+v2.0 | 5 | False | 1 | 0 | 0.098 | 0.097 | 0.177 | 0.000 | 0.831 | 0.127 | 0.371 | 0.190 | 0.122 | 0.250 |
| tfidf_lr | E_real+v3.0 | 5 | True | 1 | 0 | 0.096 | 0.109 | 0.290 | 0.000 | 0.884 | 0.203 | 0.371 | 0.263 | 0.179 | 0.400 |
| tfidf_lr_cw | A_real_only | 0 | False | 1 | 0 | 0.051 | 0.089 | 0.144 | 0.000 | 0.735 | 0.159 | 0.314 | 0.212 | 0.069 | 0.200 |
| tfidf_lr_cw | B_real+v1 | 0 | False | 1 | 0 | 0.057 | 0.148 | 0.162 | 0.000 | 0.766 | 0.303 | 0.286 | 0.294 | 0.098 | 0.300 |
| tfidf_lr_cw | C_real+v2.0 | 0 | False | 1 | 0 | 0.055 | 0.110 | 0.162 | 0.000 | 0.758 | 0.273 | 0.257 | 0.265 | 0.077 | 0.350 |
| tfidf_lr_cw | E_real+v3.0 | 0 | True | 1 | 0 | 0.053 | 0.119 | 0.174 | 0.000 | 0.805 | 0.231 | 0.257 | 0.243 | 0.147 | 0.400 |
| tfidf_lr_cw | A_real_only | 1 | False | 1 | 0 | 0.052 | 0.081 | 0.140 | 0.000 | 0.790 | 0.147 | 0.143 | 0.145 | 0.108 | 0.150 |
| tfidf_lr_cw | B_real+v1 | 1 | False | 1 | 0 | 0.067 | 0.120 | 0.181 | 0.000 | 0.818 | 0.243 | 0.257 | 0.250 | 0.180 | 0.300 |
| tfidf_lr_cw | C_real+v2.0 | 1 | False | 1 | 0 | 0.071 | 0.104 | 0.154 | 0.000 | 0.794 | 0.176 | 0.343 | 0.233 | 0.081 | 0.300 |
| tfidf_lr_cw | E_real+v3.0 | 1 | True | 1 | 0 | 0.055 | 0.096 | 0.201 | 0.000 | 0.839 | 0.180 | 0.314 | 0.229 | 0.147 | 0.300 |
| tfidf_lr_cw | A_real_only | 3 | False | 1 | 0 | 0.087 | 0.102 | 0.165 | 0.000 | 0.788 | 0.147 | 0.429 | 0.219 | 0.090 | 0.200 |
| tfidf_lr_cw | B_real+v1 | 3 | False | 1 | 0 | 0.098 | 0.149 | 0.244 | 0.000 | 0.808 | 0.297 | 0.314 | 0.306 | 0.120 | 0.400 |
| tfidf_lr_cw | C_real+v2.0 | 3 | False | 1 | 0 | 0.083 | 0.120 | 0.150 | 0.000 | 0.780 | 0.139 | 0.286 | 0.187 | 0.097 | 0.250 |
| tfidf_lr_cw | E_real+v3.0 | 3 | True | 1 | 0 | 0.077 | 0.117 | 0.262 | 0.000 | 0.831 | 0.250 | 0.343 | 0.289 | 0.198 | 0.450 |
| tfidf_lr_cw | A_real_only | 5 | False | 1 | 0 | 0.087 | 0.098 | 0.212 | 0.000 | 0.808 | 0.145 | 0.257 | 0.186 | 0.103 | 0.300 |
| tfidf_lr_cw | B_real+v1 | 5 | False | 1 | 0 | 0.101 | 0.127 | 0.293 | 0.000 | 0.828 | 0.226 | 0.343 | 0.273 | 0.104 | 0.500 |
| tfidf_lr_cw | C_real+v2.0 | 5 | False | 1 | 0 | 0.096 | 0.099 | 0.170 | 0.000 | 0.801 | 0.117 | 0.343 | 0.174 | 0.101 | 0.200 |
| tfidf_lr_cw | E_real+v3.0 | 5 | True | 1 | 0 | 0.091 | 0.110 | 0.291 | 0.000 | 0.869 | 0.170 | 0.429 | 0.244 | 0.149 | 0.400 |
| tfidf_svm_cw | A_real_only | 0 | False | 1 | 0 | 0.045 | 0.088 | 0.112 | 0.000 | 0.717 | 0.135 | 0.343 | 0.194 | 0.078 | 0.150 |
| tfidf_svm_cw | B_real+v1 | 0 | False | 1 | 0 | 0.059 | 0.118 | 0.131 | 0.000 | 0.742 | 0.191 | 0.371 | 0.252 | 0.070 | 0.150 |
| tfidf_svm_cw | C_real+v2.0 | 0 | False | 1 | 0 | 0.054 | 0.108 | 0.129 | 0.000 | 0.730 | 0.150 | 0.257 | 0.189 | 0.064 | 0.200 |
| tfidf_svm_cw | E_real+v3.0 | 0 | True | 1 | 0 | 0.057 | 0.128 | 0.162 | 0.000 | 0.795 | 0.280 | 0.200 | 0.233 | 0.121 | 0.250 |
| tfidf_svm_cw | A_real_only | 1 | False | 1 | 0 | 0.045 | 0.080 | 0.128 | 0.000 | 0.771 | 0.111 | 0.114 | 0.113 | 0.103 | 0.200 |
| tfidf_svm_cw | B_real+v1 | 1 | False | 1 | 0 | 0.060 | 0.090 | 0.160 | 0.000 | 0.813 | 0.218 | 0.343 | 0.267 | 0.122 | 0.250 |
| tfidf_svm_cw | C_real+v2.0 | 1 | False | 1 | 0 | 0.061 | 0.105 | 0.156 | 0.000 | 0.774 | 0.169 | 0.371 | 0.232 | 0.089 | 0.300 |
| tfidf_svm_cw | E_real+v3.0 | 1 | True | 1 | 0 | 0.049 | 0.093 | 0.180 | 0.000 | 0.822 | 0.164 | 0.343 | 0.222 | 0.142 | 0.250 |
| tfidf_svm_cw | A_real_only | 3 | False | 1 | 0 | 0.084 | 0.097 | 0.147 | 0.000 | 0.723 | 0.139 | 0.314 | 0.193 | 0.075 | 0.300 |
| tfidf_svm_cw | B_real+v1 | 3 | False | 1 | 0 | 0.096 | 0.116 | 0.192 | 0.000 | 0.769 | 0.171 | 0.343 | 0.229 | 0.081 | 0.350 |
| tfidf_svm_cw | C_real+v2.0 | 3 | False | 1 | 0 | 0.100 | 0.116 | 0.160 | 0.000 | 0.742 | 0.222 | 0.229 | 0.225 | 0.072 | 0.300 |
| tfidf_svm_cw | E_real+v3.0 | 3 | True | 1 | 0 | 0.077 | 0.104 | 0.209 | 0.000 | 0.785 | 0.273 | 0.257 | 0.265 | 0.122 | 0.350 |
| tfidf_svm_cw | A_real_only | 5 | False | 1 | 0 | 0.074 | 0.095 | 0.194 | 0.000 | 0.725 | 0.100 | 0.286 | 0.148 | 0.067 | 0.300 |
| tfidf_svm_cw | B_real+v1 | 5 | False | 1 | 0 | 0.084 | 0.100 | 0.207 | 0.000 | 0.784 | 0.323 | 0.286 | 0.303 | 0.095 | 0.350 |
| tfidf_svm_cw | C_real+v2.0 | 5 | False | 1 | 0 | 0.086 | 0.095 | 0.158 | 0.000 | 0.773 | 0.102 | 0.629 | 0.175 | 0.118 | 0.250 |
| tfidf_svm_cw | E_real+v3.0 | 5 | True | 1 | 0 | 0.079 | 0.102 | 0.206 | 0.000 | 0.817 | 0.169 | 0.400 | 0.237 | 0.102 | 0.350 |


Fixed-split comparisons (seed-paired deltas and cluster-bootstrap CIs; `contaminated_test` rows involve E or G):

| model | comparison | x | y | primary | contaminated_test | d_ap_per_seed_mean | d_ap_n_seeds_positive | d_ap_seedavg_boot95 | d_roc_auc_seedavg_boot95 |
|---|---|---|---|---|---|---|---|---|---|
| deberta | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | False | True | 0.092 | 3 | [-0.100, 0.233] | [-0.010, 0.080] |
| deberta | F_vs_A | F_real+aux/ctx5 | A_real_only/ctx5 | False | False | 0.032 | 2 | [-0.115, 0.172] | [-0.020, 0.026] |
| deberta | G_vs_E | G_real+v3.0+aux/ctx5 | E_real+v3.0/ctx5 | False | True | 0.055 | 2 | [-0.022, 0.157] | [-0.017, 0.021] |
| deberta | G_vs_A | G_real+v3.0+aux/ctx5 | A_real_only/ctx5 | False | True | 0.147 | 3 | [-0.030, 0.301] | [-0.004, 0.079] |
| distilbert | E_vs_A | E_real+v3.0/ctx0 | A_real_only/ctx0 | False | True | 0.073 | 5 | [-0.020, 0.167] | [-0.036, 0.058] |
| distilbert | E_vs_B | E_real+v3.0/ctx0 | B_real+v1/ctx0 | False | True | 0.038 | 5 | [-0.044, 0.123] | [-0.055, 0.043] |
| distilbert | E_vs_C | E_real+v3.0/ctx0 | C_real+v2.0/ctx0 | False | True | 0.040 | 4 | [-0.045, 0.115] | [-0.060, 0.034] |
| distilbert | B_vs_A | B_real+v1/ctx0 | A_real_only/ctx0 | False | False | 0.035 | 3 | [-0.036, 0.105] | [-0.013, 0.049] |
| distilbert | C_vs_A | C_real+v2.0/ctx0 | A_real_only/ctx0 | False | False | 0.033 | 4 | [-0.049, 0.133] | [-0.007, 0.062] |
| distilbert | F_vs_A | F_real+aux/ctx0 | A_real_only/ctx0 | False | False | -0.005 | 3 | [-0.081, 0.069] | [-0.026, 0.024] |
| distilbert | G_vs_E | G_real+v3.0+aux/ctx0 | E_real+v3.0/ctx0 | False | True | -0.012 | 2 | [-0.063, 0.017] | [-0.010, 0.019] |
| distilbert | G_vs_A | G_real+v3.0+aux/ctx0 | A_real_only/ctx0 | False | True | 0.061 | 5 | [-0.040, 0.151] | [-0.029, 0.062] |
| distilbert | E_vs_A | E_real+v3.0/ctx3 | A_real_only/ctx3 | False | True | 0.095 | 5 | [-0.059, 0.246] | [0.006, 0.102] |
| distilbert | E_vs_B | E_real+v3.0/ctx3 | B_real+v1/ctx3 | False | True | -0.022 | 2 | [-0.082, 0.095] | [-0.018, 0.035] |
| distilbert | E_vs_C | E_real+v3.0/ctx3 | C_real+v2.0/ctx3 | False | True | -0.031 | 2 | [-0.102, 0.085] | [-0.003, 0.056] |
| distilbert | B_vs_A | B_real+v1/ctx3 | A_real_only/ctx3 | False | False | 0.117 | 5 | [-0.037, 0.211] | [0.005, 0.085] |
| distilbert | C_vs_A | C_real+v2.0/ctx3 | A_real_only/ctx3 | False | False | 0.126 | 5 | [-0.026, 0.226] | [-0.021, 0.069] |
| distilbert | F_vs_A | F_real+aux/ctx3 | A_real_only/ctx3 | False | False | 0.061 | 4 | [-0.015, 0.067] | [-0.014, 0.064] |
| distilbert | G_vs_E | G_real+v3.0+aux/ctx3 | E_real+v3.0/ctx3 | False | True | 0.029 | 4 | [-0.064, 0.025] | [-0.024, 0.028] |
| distilbert | G_vs_A | G_real+v3.0+aux/ctx3 | A_real_only/ctx3 | False | True | 0.124 | 5 | [-0.060, 0.214] | [-0.003, 0.116] |
| distilbert | E_vs_A | E_real+v3.0/ctx5 | A_real_only/ctx5 | True | True | 0.133 | 5 | [0.002, 0.313] | [0.034, 0.119] |
| distilbert | E_vs_B | E_real+v3.0/ctx5 | B_real+v1/ctx5 | True | True | 0.001 | 3 | [-0.108, 0.118] | [-0.009, 0.043] |
| distilbert | E_vs_C | E_real+v3.0/ctx5 | C_real+v2.0/ctx5 | False | True | -0.002 | 2 | [-0.146, 0.115] | [0.005, 0.078] |
| distilbert | B_vs_A | B_real+v1/ctx5 | A_real_only/ctx5 | False | False | 0.132 | 5 | [0.031, 0.295] | [0.028, 0.093] |
| distilbert | C_vs_A | C_real+v2.0/ctx5 | A_real_only/ctx5 | False | False | 0.135 | 5 | [0.043, 0.307] | [-0.018, 0.082] |
| distilbert | F_vs_A | F_real+aux/ctx5 | A_real_only/ctx5 | True | False | 0.086 | 5 | [0.018, 0.152] | [0.009, 0.077] |
| distilbert | G_vs_E | G_real+v3.0+aux/ctx5 | E_real+v3.0/ctx5 | False | True | 0.029 | 5 | [-0.044, 0.061] | [-0.005, 0.016] |
| distilbert | G_vs_A | G_real+v3.0+aux/ctx5 | A_real_only/ctx5 | True | True | 0.162 | 5 | [0.026, 0.318] | [0.037, 0.129] |
| distilbert | ctx3_vs_ctx0_A | A_real_only/ctx3 | A_real_only/ctx0 | False | False | -0.019 | 2 | [-0.152, 0.196] | [-0.080, 0.029] |
| distilbert | ctx5_vs_ctx0_A | A_real_only/ctx5 | A_real_only/ctx0 | False | False | -0.028 | 2 | [-0.186, 0.133] | [-0.083, 0.009] |
| distilbert | ctx3_vs_ctx0_B | B_real+v1/ctx3 | B_real+v1/ctx0 | False | False | 0.062 | 5 | [-0.040, 0.188] | [-0.040, 0.046] |
| distilbert | ctx5_vs_ctx0_B | B_real+v1/ctx5 | B_real+v1/ctx0 | False | False | 0.069 | 5 | [-0.029, 0.204] | [-0.047, 0.058] |
| distilbert | ctx3_vs_ctx0_C | C_real+v2.0/ctx3 | C_real+v2.0/ctx0 | False | False | 0.073 | 5 | [-0.069, 0.222] | [-0.060, 0.014] |
| distilbert | ctx5_vs_ctx0_C | C_real+v2.0/ctx5 | C_real+v2.0/ctx0 | False | False | 0.074 | 4 | [-0.066, 0.250] | [-0.069, 0.020] |
| distilbert | ctx3_vs_ctx0_E | E_real+v3.0/ctx3 | E_real+v3.0/ctx0 | False | True | 0.003 | 2 | [-0.092, 0.171] | [-0.036, 0.067] |
| distilbert | ctx5_vs_ctx0_E | E_real+v3.0/ctx5 | E_real+v3.0/ctx0 | False | True | 0.032 | 4 | [-0.092, 0.181] | [-0.018, 0.081] |
| distilbert | ctx3_vs_ctx0_F | F_real+aux/ctx3 | F_real+aux/ctx0 | False | False | 0.047 | 4 | [-0.108, 0.224] | [-0.038, 0.048] |
| distilbert | ctx5_vs_ctx0_F | F_real+aux/ctx5 | F_real+aux/ctx0 | False | False | 0.064 | 4 | [-0.097, 0.224] | [-0.035, 0.053] |
| distilbert | ctx3_vs_ctx0_G | G_real+v3.0+aux/ctx3 | G_real+v3.0+aux/ctx0 | False | True | 0.044 | 4 | [-0.099, 0.178] | [-0.028, 0.060] |
| distilbert | ctx5_vs_ctx0_G | G_real+v3.0+aux/ctx5 | G_real+v3.0+aux/ctx0 | False | True | 0.074 | 5 | [-0.077, 0.225] | [-0.016, 0.080] |


## 5. Fingerprint analysis (test split; contaminated for E and G)

Detector grouped-CV AUC (real vs synthetic replies): {'all': 0.8958630049303883, 'v1': 0.9463896515069248, 'v2.0': 0.8395159766873999, 'v3': 0.8856402261462819}

```
{
 "deberta|ctx5|E_real+v3.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "deberta|ctx5|F_real+aux": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": true,
  "contaminated_test": false
 },
 "deberta|ctx5|G_real+v3.0+aux": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "distilbert|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "distilbert|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "distilbert|ctx5|E_real+v3.0": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "distilbert|ctx5|F_real+aux": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": true,
  "contaminated_test": false
 },
 "distilbert|ctx5|G_real+v3.0+aux": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": true,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "tfidf_lr|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "tfidf_lr|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "tfidf_lr|ctx5|E_real+v3.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "tfidf_lr_cw|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "tfidf_lr_cw|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": true,
  "contaminated_test": false
 },
 "tfidf_lr_cw|ctx5|E_real+v3.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": true
 },
 "tfidf_svm_cw|ctx5|B_real+v1": {
  "F1_style_coupling_positive": true,
  "F2_gain_attribution_positive": true,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": false,
  "contaminated_test": false
 },
 "tfidf_svm_cw|ctx5|C_real+v2.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": true,
  "contaminated_test": false
 },
 "tfidf_svm_cw|ctx5|E_real+v3.0": {
  "F1_style_coupling_positive": false,
  "F2_gain_attribution_positive": false,
  "F3_cross_set_probe_positive": false,
  "fingerprint_negative": true,
  "contaminated_test": true
 }
}
```

## 6. Qwen3-8B zero-shot (cached scores, no inference)

| model | ctx | status | dev_ap | test_ap | test_roc_auc | test_precision | test_recall |
|---|---|---|---|---|---|---|---|
| qwen3_8b_zero_shot_CACHED | 0 | TARGET_NOT_MET_ON_DEV | 0.126 | 0.181 | 0.802 | 0.161 | 0.429 |
| qwen3_8b_zero_shot_CACHED | 1 |  |  |  |  |  |  |
| qwen3_8b_zero_shot_CACHED | 3 | TARGET_NOT_MET_ON_DEV | 0.125 | 0.163 | 0.856 | 0.168 | 0.600 |
| qwen3_8b_zero_shot_CACHED | 5 | TARGET_NOT_MET_ON_DEV | 0.112 | 0.191 | 0.875 | 0.183 | 0.686 |

