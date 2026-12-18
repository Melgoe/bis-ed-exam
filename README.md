# Patient Treatment in the Emergency Department – Process Mining

Code for the practical exam report of **Business Information Systems** (Prof. Paolo Ceravolo, Università degli Studi di Milano), exam call of 18 December 2026.

Author: Melahat Gozaydin (matricola V14103)

## Contents

| File | Description |
|---|---|
| `BIS_ED_PatientTreatment.ipynb` | The complete analysis (Knowledge Uplift Trail). Every code cell has an identifier `[Cx.y]` cited in the report. |
| `requirements.txt` | Python packages and versions |

| Section | Content | Assignment |
|---|---|---|
| C0 | Setup and reproducibility | – |
| C1 | Data understanding | 1 |
| C2 | Cleaning (preprocessing pipeline) | 1 |
| C3 | Filtering (preprocessing pipeline) | 1 |
| C4 | Performance analysis | 2 |
| C5 | Process discovery and conformance checking | 3 |
| C6 | Variant analysis with pattern-based features | 5 |

## Data (not included)

The event log is anonymised but **not public**: it may be used only for the exam and is therefore **not included** in this repository, and the notebook is stored **without outputs**. The results are reported in the exam report.

To reproduce the analysis, download `ExamCall181226_dataset_for_exam.csv.zip` from the Ariel platform (*Teaching materials*) and extract `dataset_for_exam.csv`.

## How to run

**Google Colab:** upload the CSV to Google Drive in `My Drive/BIS_data/`, open the notebook in Colab and choose *Runtime → Run all*. Cell [C0.1] installs PM4Py and cell [C0.3] mounts Google Drive.

**Locally:** `pip install -r requirements.txt`, set the environment variable `BIS_DATA` to the path of the CSV (or place it in `../data/raw/` relative to the notebook), and run the notebook from top to bottom (about one minute).

Tested with Python 3.10, PM4Py 2.7.23.7, pandas 2.3, NumPy 2.2, SciPy 1.15, statsmodels 0.15, Matplotlib 3.10. Random seed 42; the outputs in the report were produced with `PYTHONHASHSEED=0`.
