# Monthly Hydroclimatic Forecasting - Huanta, Peru

Reproducible Deep Learning pipeline (Hybrid Residual GRU + Linear Connection) for predicting monthly precipitation (`PRECTOTCORR`) in Huanta, Ayacucho, Peru (1986–2026), integrating NASA POWER meteorological data and NOAA Oceanic Niño Index (ONI).

## 1. Honest Report & Benchmark Results
Evaluated across **5 fixed random seeds** (`[42, 100, 2024, 7, 99]`) on a strict chronological 80/20 train-test split (no random shuffling, scalers fitted exclusively on training data):

| Model | MAE (mm/month) | RMSE (mm/month) | R² | NSE |
| :--- | :---: | :---: | :---: | :---: |
| **Hybrid GRU (5 Seeds)** | **19.26 ± 0.17** | **28.78 ± 0.15** | **0.6773 ± 0.0034** | **0.6773 ± 0.0034** |
| **Ridge Baseline** | - | 33.74 | 0.5581 | - |

* **Net Deep Learning Gain:** `+14.7%` RMSE reduction compared to the simple Ridge Regression baseline.
* **Dataset Fingerprint:** `487` monthly records | `SHA-256: 672afa20ac29`
* **Validity & Preprocessing Disclosure:** Two historical precipitation anomalies were manually smoothed during quality control (Row 469 capped at `238.39 mm`; Row 473 imputed via local neighbor mean at `11.78 mm`). Future multi-year projections rely on historical monthly climatology and an ONI decay factor (`0.92`).

## 2. How to Reproduce ("The Stranger Test")

### Step 1: Clone the repository
```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <YOUR_REPO_FOLDER>
```

### Step 2: Install exact dependencies
```bash
pip install -r requirements.txt
```
### Step 3: Run the pipeline
Open the Jupyter Notebook (`.ipynb`) in Google Colab or JupyterLab and run all cells sequentially (`Runtime -> Run all`). 
*Note: All random seeds (`PYTHONHASHSEED`, Python `random`, `NumPy`, and `TensorFlow`) are fixed per run to guarantee identical metrics across executions.*

## 3. Repository Structure
* `Dataset_Huanta_1.csv`: Quality-controlled hydroclimatic dataset (NASA POWER + NOAA ONI).
* `requirements.txt`: Pinned library versions (`Python 3.13.18`).
* `README.md`: Reproducibility protocol and honest evaluation metrics.