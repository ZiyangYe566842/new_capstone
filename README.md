# Time-dependent explanations of machine learning survival models

**Extending explainable machine learning models** — Georgetown University capstone, Ziyang Ye (2023).

[Final presentation (PowerPoint)](https://docs.google.com/presentation/d/1Tbbu6daqGDwSs0euKjy8czNeE2mvfPWs/edit)

## Overview

This project studies how to interpret time-to-event predictions from survival models. It compares SurvSHAP(t) and SurvLIME for time-dependent feature explanations, using simulated survival data and a heart-failure case study. Evaluation includes feature-importance rankings, rank correlation, local accuracy and Brier-score-based predictive evaluation. The project examines existing explainability methods; it does not claim authorship of SurvSHAP(t) or SurvLIME.

## Explore the code

| Experiment | Source |
| --- | --- |
| 1: time-dependent effects and baseline hazards | [Complex](src/exp1_complex.ipynb), [exponential](src/exp1_exponential.ipynb), [non-time-dependent](src/exp1_non_td.ipynb) |
| 2: synthetic datasets and comparison of explanations | [Comparison](src/exp2.ipynb), [SurvLIME dataset 0](src/exp2_survlime_dataset0.ipynb), [SurvLIME dataset 1](src/exp2_survlime_dataset1.ipynb), [SurvSHAP dataset 0](src/exp2_survshap_dataset0.ipynb), [SurvSHAP dataset 1](src/exp2_survshap_dataset1.ipynb) |
| 3: heart-failure survival case study | [Notebook](src/exp3.ipynb) |

Additional code: [SurvLIME implementation](src/survlime.py), [simulation data generation](data_generation.R), [R plotting](plots.R).

## Reproduction notes

This is a curated archive of the December 2023 project, not a fully validated reproducibility release. Historical notebook outputs were cleared for publication; original computation cells remain intact. The original folder contains a local SHAP source tree whose modifications have not been audited, plus large serialized experiment objects. Those objects, the MNIST demonstration data, and the local SHAP tree are not included. The heart-failure CSV is excluded pending verification of its provenance and redistribution rights. Some plotting inputs are not included. Consequently, not all notebooks or plots will run from a fresh checkout.

Python dependencies inferred from source imports are listed in [requirements.txt](requirements.txt); the original exact versions are not known. R scripts use rootoned, survival, survminer, ggplot2, DALEX, ggpubr and latex2exp. Start notebooks with the working directory set to `src/` (relative paths point to `../data/` and `../results/`). Create `src/pickles/` before running cells that serialize results. Recompute caches from the corresponding notebooks rather than loading untrusted serialized objects. Some historical calculations may require additional dependencies or archived custom SHAP changes.

## References

- Krzyziński et al., *SurvSHAP(t): Time-dependent explanations of machine learning survival models*.
- Kovalev et al., *SurvLIME: A method for explaining machine learning survival models*.
- Lundberg and Lee, *A Unified Approach to Interpreting Model Predictions*.

The linked presentation provides the original study framing and references. Third-party methods and software remain the work of their respective authors.
