# Reproduction code: ML discrimination of eczema vs psoriasis from routine blood biomarkers (NHANES 2005–2006)

## Quick start
```bash
pip install -r requirements.txt
python data/download_nhanes.py      # 7 .XPT files -> data/raw/
python run_all.py                   # paper settings: 27 runs, 10/5 repeats, B=2000, 1000 permutations
```
The full run takes about 2 hours on 8 CPUs (the paper reports 115.8 min). Set
`REPRO_JOBS` to change the number of workers. For a smoke test that finishes in
about 5 minutes on 2 CPUs, run `REPRO_QUICK=1 python run_all.py`. Results land in
`outputs/` (cohort, predictions, results, `figures/*.png|pdf`, `tables/*.csv|md|tex`).

## Modules (same layout as Section 16 of the paper)
| Module | Role |
|---|---|
| `common.py` | Paths, settings, the 25 pre-specified predictors, feature sets, families, and the 27 runs (Table 6) |
| `data/download_nhanes.py` | Downloads DEMO_D, DEQ_D, AGQ_D, CBC_D, AL_IGE_D, CRP_D, BMX_D |
| `preprocessing/build_cohort.py` | Merge, outcome definitions (DEQ053/AGQ180), derived indices, participant flow audit |
| `experiments/run_nested_cv.py` | Repeated nested CV (Algorithm 1), models/grids (Table 5), training-only thresholds, TreeSHAP |
| `evaluation/evaluate.py` | AUROC/AUPRC/Brier/calibration/balanced accuracy, bootstrap CIs, paired tests + Holm, ROC/PR/DCA, SHAP summaries, Table 4 tests |
| `evaluation/summaries.py` | Prevalence, no-skill Brier, net benefit |
| `extended/extended_analyses.py` | Error analysis, subgroups, permutation test, learning curve, Riley sample size, selection optimism |
| `extended/make_extended_figures.py` | Figs 9–15 |
| `extended/make_extended_tables.py` | Tables 7, 11, 13, 14 |
| `figure_generation/*` | Figs 1–8 and the shared style |
| `table_generation/make_tables.py` | Tables 3, 4, 5, 6, 8, 9, 10, 12, 16, 17 |
| `run_all.py` | Runs everything in order (`--skip-cv` re-evaluates stored predictions) |

## Assumptions where the paper is not explicit
* **Feature families** (Appendix Table 16 isn't in the text): neutrophil/lymphocyte = WBC, neutrophils, lymphocytes, NLR, dNLR, PLR, SII; monocyte = monocytes, MLR, SIRI; eosinophil = eosinophils, basophils; platelet = platelets, MPV; red-cell = RBC, Hb, Hct, MCV, MCH, MCHC, RDW; plus IgE, CRP, and demographics (age, sex). You can change this in `common.FAMILIES`.
* **"Has a CBC"** means WBC is non-missing.
* **Permutation test and learning curve** use the most frequently selected hyperparameters from the nested CV (the paper reports depth 2, learning rate 0.03, 100 trees). The permutation test uses one stratified 5-fold split (seed 0). The learning curve uses an 80/20 stratified split per seed, subsampling the training data to 20–100%, which gives about 10–48 psoriasis cases.
* **Expected shrinkage** = 1 + p / (n·ln(1 − R²_CS)), with R²_CS = 15% of the maximum. With n = 257 and 60 events this gives the paper's values: 0.07, 2,136 (499), and 1,002 (234).
* **NHANES survey weights** are not used, as stated in the paper.

## tests/ (not part of the analysis)
`tests/make_synthetic_nhanes.py` writes fake files in the NHANES layout. `tests/xgb_stub/` is a stand-in
for xgboost, used only to smoke-test the code where xgboost can't be installed. Never put
`tests/xgb_stub` on `PYTHONPATH` for real results.
