# Predicting residual periodontal pocket burden from longitudinal SPT records

Analysis code for the manuscript *Predicting Residual Periodontal Pocket Burden From Longitudinal Clinical Records: A Comparative Modeling Study* (Yu Zhang, Shike Liu, Houwei Zhu; submitted to *Medicine*).

The code compares persistence, ridge regression, gradient boosting, GRU, and NCDE models (13 configurations) for predicting the percentage of sites with probing pocket depth of at least 5 mm at the next supportive periodontal therapy (SPT) examination, using patient-grouped nested cross-validation.

## Data

The data are not included in this repository. Download *Supportive Periodontal Therapy Clinical Examination Data*, version 1.0.0, from PhysioNet (open access, CC BY 4.0):
https://physionet.org/content/supportive-periodontal-therapy/1.0.0/ (doi:10.13026/cn9b-2632)

Unzip it into a `dataset` folder next to `code`:

```
perio-spt-burden-prediction/
├── code/
└── dataset/
    └── supportive-periodontal-therapy-clinical-examination-data-1.0.0/
        ├── 01_initial_periodontal_therapy_data.csv
        └── 02_supportive_periodontal_therapy_data.csv
```

The check step verifies both files against the SHA256 checksums of the v1.0.0 release.

## Environment

Python 3.12 and the packages in `requirements.txt` (CPU only; no GPU is needed):

```
pip install -r requirements.txt
```

Tested environment: Windows 11, Python 3.12.14, NumPy 2.5.4, pandas 3.0.6, SciPy 1.18.1, scikit-learn 1.9.1, PyTorch 2.15.0 (CPU), Matplotlib 3.11.2.

## Running

```
cd code
python run_all.py --check   # 5-15 min: environment, data checksums, data pipeline, synthetic tests
python run_all.py           # full analysis; about 9 h on an 8-core laptop CPU
```

The full run is resumable: if it is interrupted, run the same command again. Results are written to `rerun_results/` and packed into `rerun_results_upload.zip`.

## Outputs and manuscript items

| Output (in `rerun_results/`) | Manuscript item |
|---|---|
| `supplement/flow_diagram_counts.json` | Figure 1 |
| `section3_1/` | Section 3.1, Figure 3 |
| `results_3_2/table3_model_comparison.csv`, `figure3_paired_mae.pdf` | Table 2, Figure 4 |
| `results_3_3/table4_history_performance.csv`, `figure4_history_comparison.pdf`, `history_length_paired_atleast3.csv` | Table 3, Figure 5, Table S5 |
| `results_3_4/table5_followup_performance.csv`, `figure5_followup_subgroups.pdf`; `stage1_fast_results/current_burden_subgroups.csv` | Table 4, Figure 6 |
| `study_results/burden/subgroup_metrics.csv`, `solver_checks.csv` | Section 3.5 |
| `supplement/` (other files) | Supplemental Digital Content 1, Tables S1–S6 and Figure S1 |
| `supplement/comparison_with_manuscript.csv` | Every number reported in the manuscript next to the reproduced value |

Output file names follow the order of the analysis scripts, not the final figure and table numbers. The figures in the manuscript were restyled for the journal (explanatory notes moved to the legends).

## Reproducibility notes

Persistence, ridge regression, gradient boosting, and L1 gradient boosting reproduced the reported values exactly in every environment tested. Results of the neural models (GRU, NCDE, Huber GRU) can differ slightly between library versions and CPUs; the full-history NCDE, which integrates long sequences with a fourth-order Runge–Kutta solver, is the most sensitive.

## Code structure

| File | Purpose |
|---|---|
| `study_data.py` | Data loading, prediction windows, preprocessing (fitted on training patients only) |
| `study_models.py` | Ridge, gradient boosting, GRU, and NCDE models |
| `study_evaluation.py` | Patient-weighted metrics, patient-cluster bootstrap, subgroups, calibration |
| `run_study.py` | Configuration of the main nested cross-validation (11 configurations) |
| `study_resume.py` | Resumable driver for the main study (identical computation to `run_study.py`) |
| `run_stage1_fast.py` | Additional configurations: L1 gradient boosting and Huber GRU |
| `section3_1_descriptives.py` | Descriptive statistics and Figure 3 |
| `plot_results_3_2.py`, `plot_results_3_3.py`, `plot_results_3_4.py` | Tables and figures of Sections 3.2–3.4 |
| `supplement_analyses.py` | Flow-diagram counts, supplementary tables, calibration, comparison with the manuscript |
| `self_check.py` | Tests on synthetic data |
| `run_all.py` | Runs all of the above in order |

## License

MIT License (see `LICENSE`).

## Citation

To be added after publication.
