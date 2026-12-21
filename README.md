# DLC Assignment 1 — Robust Detectors
**Course:** Deep Learning in Cybersecurity (DLC), Weeks 1–2  
**Team / Topic:** Robust Detectors  

## 1. Dataset Setup
1. Download `MachineLearningCSV.zip` and `MachineLearningCSV.md5` from the official CIC-IDS2017 page (`CIC-IDS-2017/CSVs`).
2. Verify the archive checksum:
   ```bash
   md5sum -c MachineLearningCSV.md5
   ```
3. Extract the 8 CSV files into `data/MachineLearningCSV/` so that the folder contains:
   - `Monday-WorkingHours.pcap_ISCX.csv`
   - `Tuesday-WorkingHours.pcap_ISCX.csv`
   - `Wednesday-workingHours.pcap_ISCX.csv`
   - `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`
   - `Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv`
   - `Friday-WorkingHours-Morning.pcap_ISCX.csv`
   - `Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv`
   - `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`

> **Note:** Do **not** commit `data/` or any `.csv`/`.zip` files to Git.

## 2. Environment & Installation
Python 3.10+ is required. Install dependencies:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 3. Run Order & Commands
Run the notebook top-to-bottom:
```bash
jupyter notebook DLC_A1_Robust_Detectors.ipynb
```
Or execute headlessly:
```bash
jupyter nbconvert --to notebook --execute --inplace DLC_A1_Robust_Detectors.ipynb
```

All tasks are executed sequentially in `DLC_A1_Robust_Detectors.ipynb`:
1. **Task 1:** Data Audit
2. **Task 2:** Cleaning and Leakage-Free Splits (saves `outputs/split_manifest.json`)
3. **Task 3:** Classical Baselines (Logistic Regression & HistGradientBoostingClassifier)
4. **Task 4:** MLP in PyTorch (3 seeds, early stopping on val PR-AUC)
5. **Task 5:** Evaluation, Comparison & Error Analysis on untouched test set
6. **Task 6:** Leakage Experiment (naive vs. clean pipeline)

## 4. Reproducibility Details
- **Random Seeds:** `42` (primary split & baselines); `[42, 123, 2024]` (MLP multi-seed evaluation).
- **Hardware Used:** *(Fill in your CPU/RAM, e.g., Intel Core i7 / 16 GB RAM, CPU-only)*
- **Expected Run Time:** ~10–20 minutes end-to-end on CPU (depending on RAM/CPU speed).
