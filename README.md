# RAI Compliance Gate: Operationalising Responsible AI for MultiGIS Data

This repository contains the code behind Chapter 5 of the AI4MultiGIS deliverable D5.3, *Responsible AI Policy Implementation*. The policy turns five Responsible AI characteristics (fairness, privacy, transparency, explainability and interpretability) into coded rules, merges them into twelve test cases, and enforces them at runtime through a compliance gate that reads the telemetry of every AI output, together with a model version registry that links each output to the release tests of the model that produced it.

AI4MultiGIS is funded by UKRI under the CHIST-ERA programme (grant EP/Z003490/1).

## Contents

| Path | Purpose | D5.3 section |
|---|---|---|
| `notebooks/AI4MultiGIS_D5.3_test_case_verification.ipynb` | Known answer verification of the twelve test cases and the registry check on a synthetic flood risk dataset, plus the sampling noise floor of F2 | 5.1 |
| `notebooks/AI4MultiGIS_D5.3_gate_real_SuDS_CM1.ipynb` | Release tests, registry, runtime gate with fault injection, and remediation (v1 DP logistic regression, v2 XGBoost) on real data from the SuDS sub-study | 5.2 and 5.3 |
| `figures/` | Figures 11 to 14 of D5.3 | 5.1 to 5.3 |
| `data/README.md` | Where to obtain the input rasters | 5.2 |
| `requirements.txt` | Python packages for running outside Colab | |

Both notebooks are stored with their outputs, so the results can be read on GitHub without running them.

## Running in Google Colab

**Known answer verification.** Open the notebook in Colab and choose Runtime, then Run all. It needs no data and runs in about one minute.

**SuDS sub-study.**
1. Upload the thirteen GeoTIFF files listed in `data/README.md` to any folder in Google Drive.
2. Open the notebook in Colab and choose Runtime, then Run all.
3. Allow Google Drive access when asked. The notebook finds the folder by itself and stops with a clear message if a file is missing.

Building footprints, used as sensitive source coordinates for the leakage rule, are downloaded automatically from the public repository [shareeful/Ai4MultiGIS](https://github.com/shareeful/Ai4MultiGIS). Every figure is also saved as a PNG file in a `figures` folder of the Colab session.

## Main results

| Evidence | Result |
|---|---|
| Known answer verification | 49 of 49 scenarios returned the expected verdict and the expected failing rule |
| F2 noise floor | A fair model fails the 5 percentage point sEOD limit in 56 per cent of runs at about 1,000 labelled records per zone, and in 1.5 per cent at 4,000 |
| SuDS sub-study, v1 DP logistic regression | ROC-AUC 0.884; release failed, 7 of 12 test cases pass |
| SuDS sub-study, v2 XGBoost | ROC-AUC 0.923; F3 now passes, but F2, E1 and P1 (no differential privacy) fail; 7 of 12 test cases pass |
| Runtime gate | 436 of 436 injected faults blocked by the expected rule; 19 of 8,296 valid outputs blocked by the transaction rules alone; every output of a version that failed release blocked by the registry |

## Running locally

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

For the SuDS sub-study notebook, set the environment variable `SUDS_DATA_DIR` to the folder that holds the thirteen GeoTIFF files.

## Authors

Muhammad Hassan and Shareeful Islam, Anglia Ruskin University, Cambridge, UK.
