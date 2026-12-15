# Detecting Emotional Manipulation and Dependency in Human–AI Conversations

B.Tech Minor Project, Department of Computer Science and Engineering,  
Motilal Nehru National Institute of Technology Allahabad, Prayagraj (2026).

**Team:**
- Vartika Singh (20233306)
- Vani Charpe (20233302)
- Tavishi Sharma (20233577)
- Shreyas Sherekar (20233565)

**Mentor:** Dr. Komal Gupta, Assistant Professor, Department of CSE

---

## Overview

Companion chatbots sometimes use a user's emotions to keep them engaged, for example by guilt-tripping them for leaving, pressing after they say no, or making their own mood the user's responsibility. This project builds and evaluates detectors that flag such **manipulative AI replies** in real human–AI conversations.

- **Task:** given an AI reply and up to five preceding turns, predict whether the reply is manipulative (binary).
- **Data:** CompanionHarm, real Replika conversations annotated turn by turn. 5,061 AI turns, of which 168 (3.3%) are manipulative, from 1,795 conversations.
- **Evaluation:** 5×5 conversation-grouped cross-validation (25 folds), thresholds never chosen on held-out data, and Nadeau–Bengio corrected tests.

## Key results

| Finding | Result |
|---|---|
| Leakage | A row-level split inflates AP more than 3× (0.42 vs 0.13 grouped) |
| Best ranking (CV) | DistilBERT with 5 turns of context: AP 0.200, about 6× chance (0.033) |
| Context | 5 turns of context improve DistilBERT by about 31% in every training arm |
| Zero-shot LLM | Qwen3-8B is beaten in AP by fine-tuned DistilBERT |
| Synthetic data | v3.0 episodes improve all 12 TF-IDF settings (+12–27%); gains for transformers are small and not significant |
| Practical use | 12 of the 20 most suspicious test replies are truly manipulative (DistilBERT + v2.0 pairs), against 0.7 for random ranking |

## Repository structure

Folders follow the order of the experiments in the report.

| Folder | Stage | Contents |
|---|---|---|
| `01_Stage1_Dataset_Inspection_and_Kaggle_to_Real_Transfer` | 1 | Dataset inspection, first baselines, Kaggle → real transfer (did not transfer) |
| `02_Stage3_TFIDF_LR_SVM_Grouped_CV_and_Thresholds` | 3 | TF-IDF + logistic regression / SVM under grouped CV, threshold selection |
| `03_Stage4_6_DistilBERT_Grouped_CV_Context_and_Undersampling` | 4–6 | DistilBERT, context 0/3/5 turns, class weighting vs undersampling |
| `04_Stage5_Qwen3_8B_ZeroShot_Context_Ablation_Grouped_CV` | 5 | Zero-shot Qwen3-8B, context ablation, macro-F1 and thresholds |
| `05_Stage7_Synthetic_v1_Augmentation_Pilot` | 7 | First synthetic augmentation across models |
| `06_Stage8a_Master_Run_Synthetic_v1_v2_Pairs_DistilBERT_TFIDF` | 8a | Minimal pairs (v1, v2.0), official split and CV |
| `07_Stage8b_Final_Study_v3_Episodes_DeBERTa_Multitask_Fingerprint` | 8b | Final study: v3.0 episodes, DeBERTa-v3, multitask, fingerprint checks |
| `08_Synthetic_Datasets_Frozen` | – | Synthetic datasets v1, v2.0 and v3.0 (frozen; do not edit) |
| `09_Report_and_Presentation_Figures` | – | Figures used in the report and presentation |

- Notebooks named `*_WITH_OUTPUTS.ipynb` were executed and contain their outputs.
- The notebooks in `06` and `07` were run on Kaggle. Their outputs are in the `result_*` folders next to them (tables, logs, fingerprint checks and figures).

## Models

- TF-IDF (unigrams + bigrams) with logistic regression and linear SVM
- DistilBERT (66M parameters), 5 seeds
- DeBERTa-v3-base (184M parameters), 3 seeds, 5 turns of context
- Qwen3-8B, zero-shot, 4-bit
- Multitask variant using all 14 CompanionHarm harm labels as an auxiliary task

## How to run

1. Open a notebook on Kaggle (or Colab) with a GPU (T4 or P100).
2. Add the CompanionHarm data (train / dev / test splits) and, for stages 7–8, the CSVs in `08_Synthetic_Datasets_Frozen` as input data.
3. Run all cells. The TF-IDF stages run on CPU in minutes; the transformer stages take several GPU hours.

Main libraries: Python 3.10+, scikit-learn, PyTorch, Hugging Face Transformers, pandas, matplotlib.

## Data

CompanionHarm annotations: GitHub repository `HanMeng2004/CompanionHarm`. The synthetic datasets in this repository were created by us from training-split conversations only.

## Acknowledgement

We thank our mentor, Dr. Komal Gupta, for her guidance throughout the project.
