# AI-601 Research Paper Project: reproducibility package (Assignment 3)
Author: Rabbia Irfan (024158/MSSE/F26), IIUI. Paper: Leakage-Aware Comparative Evaluation of Machine Learning Models for Software Defect Prediction on PROMISE JM1: Baselines, Tree Ensembles, a Neural Network, and Shapley Explanations

## Contents
- data/jm1_csv.csv: NASA JM1 (OpenML id 1053; PROMISE/NASA MDP). Public; cite the NASA/PROMISE origin. No formal license text was found, so the file is included only to reproduce this study.
- notebooks/AI_601_JM1_Defect_Prediction.ipynb: data check (about 1 min).
- notebooks/AI601_A2_experiments.ipynb: cleaning, leakage-aware splits, 3 baselines, 3 tree ensembles, MLP, 10 seeds x 30 trials, statistics, ablation, SHAP vs permutation, error analysis (about 45-55 min on one CPU core; checkpoints let it resume).
- notebooks/AI601_A3_robustness.ipynb: sensitivity to cleaning choices and the Nadeau-Bengio corrected t-test (needs outputs_a2/results_all.csv and outputs_a2/split_leakage_proof.csv next to it; about 25 min).
- outputs_a2/, outputs_a3/: every CSV, JSON and figure used in the paper.


## Fixed settings
Seeds 0 to 9 (splits and models); StratifiedGroupKFold 5 folds, fold 0 = test; 3-fold inner CV; 30 random-search trials; PR-AUC selection; threshold chosen on out-of-fold training predictions; groups = identical 21-metric vector.
Versions used: Python 3.12.3; numpy 2.5.4; pandas 3.0.6; scipy 1.18.1; scikit-learn 1.9.1; xgboost 3.4.1; lightgbm 4.7.0; shap 0.54.1; matplotlib 3.11.2. Multi-threaded boosting can change the last digits.

## Integrity
SHA256SUMS.txt lists a checksum of every file. Code license proposed: MIT (see LICENSE).
