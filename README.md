# RAI Compliance Gate: Operationalising Responsible AI for MultiGIS Data

A runtime compliance gate that checks every output of a geospatial AI system against a Responsible AI policy before the output reaches a user, and blocks it if a rule fails. The gate is aligned with the EU AI Act, Regulation (EU) 2024/1689: it enforces the transparency obligation of **Article 50** on every output, and it supports the AI literacy duty of **Article 4** by naming the rule behind every blocked output.

This repository contains the code behind Chapter 5 of the AI4MultiGIS deliverable D5.3, *Responsible AI Policy Implementation*. AI4MultiGIS is funded by UKRI under the CHIST-ERA programme (grant EP/Z003490/1).

## Why a compliance gate

Responsible AI is usually checked once, on a test set, before a model is released. However, the obligations of the EU AI Act do not stop at release. Article 50 places a duty on every single output that reaches a user, because each AI generated map, layer or summary must be disclosed and marked as AI generated. Similarly, Article 4 expects the staff who operate the system to understand what it does, which includes understanding why an output was stopped.

A test before release cannot meet these duties on its own, for two reasons. First, a disclosure flag can be missing from one output even though the model passed every test. Second, a model can be replaced in production by a version that was never checked. Therefore, D5.3 moves the policy from a document into code: every AI output is treated as a **transaction** that carries telemetry, and the gate reads that telemetry and returns PASS or BLOCK before the output is released.

## How the gate works

```mermaid
flowchart LR
    A[Candidate model] --> B[Release tests<br/>F1 F2 P1 T3 E1 I1]
    B --> C[(Model version<br/>registry)]
    D[AI output with<br/>telemetry record] --> E{Compliance gate}
    C --> E
    E -->|all rules pass| F[Output released<br/>to the user]
    E -->|any rule fails| G[Output blocked<br/>failed rules logged]
    F --> H[Window checks<br/>F3 outcome fairness]
```

The policy turns five Responsible AI characteristics (fairness, privacy, transparency, explainability and interpretability) into coded rules, merged into twelve test cases. Each rule runs at the level where it can be measured.

| Check level | When it runs | Test cases |
|---|---|---|
| **Release** | Once, before a model version is deployed; the result is stored in the model version registry | F1, F2, P1, T3, E1, I1 |
| **Transaction** | On every single output, inside the gate | P2, T1, T2, E2, I2, and the registry check |
| **Window** | Over a window of released outputs, to catch drift in deployment | F3 |

On every transaction, the gate does two things. First, it runs the five transaction checks on the telemetry record. Second, it looks up the model version in the registry, so that an output is blocked if its model was never registered or failed its release tests. As a result, every released output can be traced back to the release evidence of the model that produced it.

### The telemetry record

Each AI output carries a record such as the one below. The field names are those used in the code, while the values are shortened and illustrative.

```python
{
  "tx_id": "tx00082",
  "model_version": "suds-cm1-lr-dp-v1.0",
  "output": {"type": "surface_water_risk_flag", "label": 1, "probability": 0.31},
  "output_location": (571250.0, 210050.0),
  "provenance": {"source_layers": [...], "steps": ["clip_to_CM1_6EA", "align_to_DTM_1m", "valid_pixel_mask", "aggregate_10m", "standardise"]},
  "modality_contrib": {"terrain": 0.65, "optical": 0.07, "transport": 0.01, "landcover": 0.27},
  "disclosure_flag": True,
  "ai_mark": "ai_generated=true;model=suds-cm1-lr-dp-v1.0",
  "csd": 0.42,
  "borderline_flag": True,
  "processing_path": [{"stage": "ingestion", "timestamp": ..., "version": "ingestion-v1.0"}, ...]
}
```

Each field feeds one rule, as shown below.

| Telemetry field | Rule | Test case | What is checked | EU AI Act basis |
|---|---|---|---|---|
| `disclosure_flag`, `ai_mark` | `DC` | T2 | The user was told the output comes from AI, and the output carries a machine readable AI mark | **Article 50** |
| `output_location` | `k-anonymity`, `leakage` | P2 | At least 5 outputs share the 50 m cell of the output location, and the location does not fall on a sensitive building | Recital 69 |
| `provenance`, `modality_contrib` | `PCS`, `MCT` | T1 | All source layers and processing steps are recorded, and no modality drops below 5 per cent without a written justification | Not linked to an article |
| `csd`, `borderline_flag` | `CSD` | E2 | An output close to the decision boundary is flagged as borderline | Article 4; Recital 27 |
| `processing_path` | `PDTR` | I2 | Every stage of the decision path is logged with a timestamp and a version | Article 4 |
| `model_version` | `Registry` | Registry check | The model version is registered and passed its release tests | Not linked to an article |

### A blocked output

If a pipeline step drops the disclosure flag, the gate stops the output and names the rule:

```python
gate(tx)
# ('BLOCK', ['DC'])
```

`DC` belongs to test case T2, so the log shows directly that the output would have breached Article 50 had it reached a user. In the same way, an output produced by a model that failed its release tests returns `('BLOCK', ['Registry'])`, whatever the rest of its record says.

![Runtime gate results](figures/fig14_gate_results.png)

*Runtime evaluation on the SuDS sub-study (D5.3, Figure 14): injected faults, the rule that caught them, and the valid outputs that were blocked.*

## Alignment with the EU AI Act

D5.3 aligns the policy with two articles of the EU AI Act.

| Obligation | What it requires | How the gate meets it |
|---|---|---|
| **Article 50**, transparency obligations | People are informed when they interact with an AI system, and AI generated content is marked in a machine readable form and disclosed | T2 checks the disclosure flag and the AI mark on every output, and blocks any output that lacks either |
| **Article 4**, AI literacy, as amended by the Digital Omnibus on AI, Regulation (EU) 2026/1744 | Providers and deployers take measures to support the AI literacy of their staff | T3 and I1 record the documentation, E1, E2 and I2 make each output explainable and traceable, and every BLOCK names the rule that failed, so staff can see why an output was stopped |

### Article 50 in practice

In AI4MultiGIS, Article 50 applies whenever a user receives an AI generated map, layer or summary, and it applies whatever the risk class of the system. The gate turns it into a check on every output.

1. Every telemetry record carries `disclosure_flag`, which records that the user was told the output comes from an AI system, and `ai_mark`, the machine readable mark attached to the output.
2. Rule `DC` (`chk_t2`) passes only when `disclosure_flag` is true and `ai_mark` contains `ai_generated=true`. The pass criterion is 100 per cent of outputs.
3. If either is missing, the gate returns `('BLOCK', ['DC'])` and the unmarked output never reaches a user.

| Evidence | Result |
|---|---|
| Known answer verification, T2 | Flag and mark present: PASS. Flag missing: FAIL on `DC`. Flag set but AI mark stripped: FAIL on `DC` |
| Fault injection, verification notebook | 75 of 75 outputs with a missing disclosure flag blocked by `DC` |
| Fault injection, SuDS sub-study | 109 of 109 outputs with a missing disclosure flag blocked by `DC` |

### The other clauses

The fairness, privacy and explainability clauses are not tied to an article of the Act. Instead, they follow its recitals: Recital 27 on non-discrimination, traceability and explainability, and Recital 69 on data protection by design. These recitals give context and are not obligations.

This is a Responsible AI policy and not an EU AI Act conformity assessment. The two articles are used to align the policy, not to certify the pilots.

## The twelve test cases

| ID | Test case | Check level | EU AI Act basis in D5.3 |
|---|---|---|---|
| F1 | Spatial data coverage | Release (data) | Recital 27 |
| F2 | Spatial error balance | Release (model) | Recital 27 |
| F3 | Post deployment outcome fairness | Window | Recital 27 |
| P1 | Model privacy | Release (model) | Recital 69 |
| P2 | Output privacy | Transaction | Recital 69 |
| T1 | Provenance and modality traceability | Transaction | Not linked to an article |
| T2 | AI disclosure and marking | Transaction | **Article 50** |
| T3 | Documentation completeness | Release | Article 4 |
| E1 | Explanation quality | Release (model) | Article 4; Recital 27 |
| E2 | Borderline output flagging | Transaction | Article 4; Recital 27 |
| I1 | Model and input documentation | Release | Article 4 |
| I2 | Decision path traceability | Transaction | Article 4 |

## Main results

| Evidence | Result |
|---|---|
| Known answer verification | 49 of 49 scenarios returned the expected verdict and the expected failing rule |
| Runtime gate | 436 of 436 injected faults blocked by the expected rule; 19 of 8,296 valid outputs blocked by the transaction rules alone; every output of a version that failed release blocked by the registry |
| F2 noise floor | A fair model fails the 5 percentage point sEOD limit in 56 per cent of runs at about 1,000 labelled records per zone, and in 1.5 per cent at 4,000 |
| SuDS sub-study, v1 DP logistic regression | ROC-AUC 0.884; release failed; 7 of 12 test cases pass, while F1, F2, F3, P2 and E1 fail |
| SuDS sub-study, v2 XGBoost | ROC-AUC 0.923; F3 now passes, but P1 fails because v2 has no differential privacy; 7 of 12 test cases pass, while F1, F2, P1, P2 and E1 fail |

Both model versions failed release, so the registry blocked all of their outputs. This is the intended behaviour: a better accuracy score does not let a model through the gate if a Responsible AI rule fails. The test case by test case comparison of v1 and v2 is printed in Section 12 of the SuDS sub-study notebook.

## Repository contents

| Path | Purpose | D5.3 section |
|---|---|---|
| `notebooks/AI4MultiGIS_D5.3_test_case_verification.ipynb` | Known answer verification of the twelve test cases and the registry check on a synthetic flood risk dataset, plus the sampling noise floor of F2 | 5.1 |
| `notebooks/AI4MultiGIS_D5.3_gate_real_SuDS_CM1.ipynb` | Release tests, registry, runtime gate with fault injection, and remediation (v1 DP logistic regression, v2 XGBoost) on real data from the SuDS sub-study | 5.2 and 5.3 |
| `figures/` | Figures 11 to 14 of D5.3 | 5.1 to 5.3 |
| `data/README.md` | Where to obtain the input rasters | 5.2 |
| `requirements.txt` | Python packages for running outside Colab | |

Both notebooks are stored with their outputs, so the results can be read on GitHub without running them.

### Where each part of the gate is in the code

| Part of the gate | SuDS sub-study notebook | Verification notebook |
|---|---|---|
| Release tests: `tc_f1`, `tc_f2`, `tc_p1`, `tc_t3`, `tc_e1`, `tc_i1` | Section 4 | Section 3 |
| Window test: `tc_f3` | Section 5 | Section 4 |
| Transaction checks: `chk_p2`, `chk_t1`, `chk_t2`, `chk_e2`, `chk_i2` | Section 5 | Section 4 |
| Registry check: `chk_registry` | Section 5 | Section 4 |
| **The gate**: `gate(tx)` | Section 5 | Section 4 |
| Telemetry record: `build_telemetry` | Section 8 | Section 4 |
| Release pipeline that fills the registry | Section 6 | Section 6 |
| Runtime evaluation with fault injection | Section 8 | Section 8 |
| Gate run for the remediated model v2: `run_gate` | Section 12 | |

## Running in Google Colab

| Notebook | Open |
|---|---|
| Known answer verification | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shareeful/RAI-Compliance-Gate-Operationalising-Responsible-AI-for-MultiGIS-Data/blob/main/notebooks/AI4MultiGIS_D5.3_test_case_verification.ipynb) |
| SuDS sub-study | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shareeful/RAI-Compliance-Gate-Operationalising-Responsible-AI-for-MultiGIS-Data/blob/main/notebooks/AI4MultiGIS_D5.3_gate_real_SuDS_CM1.ipynb) |

**Known answer verification.** Open the notebook in Colab and choose Runtime, then Run all. It needs no data and runs in about one minute.

**SuDS sub-study.**
1. Upload the thirteen GeoTIFF files listed in `data/README.md` to a folder in Google Drive, for example `MyDrive/Dataset/Outlier Data SuDS`.
2. Open the notebook in Colab and choose Runtime, then Run all.
3. Allow Google Drive access when asked. The notebook finds the folder by itself and stops with a clear message if a file is missing.

Building footprints, used as sensitive source coordinates for the leakage rule, are downloaded automatically from the public repository [shareeful/Ai4MultiGIS](https://github.com/shareeful/Ai4MultiGIS). Every figure is also saved as a PNG file in a `figures` folder of the Colab session.

## Running locally

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

For the SuDS sub-study notebook, set the environment variable `SUDS_DATA_DIR` to the folder that holds the thirteen GeoTIFF files. Without internet access, download the building footprints file `suds_substudy_sample.gpkg` from [shareeful/Ai4MultiGIS](https://github.com/shareeful/Ai4MultiGIS/tree/main/data/vectors) and set `SUDS_BUILDINGS_FILE` to its path.

## Authors

Muhammad Hassan and Shareeful Islam, Anglia Ruskin University, Cambridge, UK.
