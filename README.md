# Used Car Price Prediction

**Course:** BBF304E Learning From Data — 2025/2026 Spring  
**Team:** Defne Yıldırım (150230727) · Mehmet Arda Öncel (150230312)  
**University:** Istanbul Technical University, Dept. of AI and Data Engineering

---

## Dataset

Austin Reese — *Craigslist Cars & Trucks Data* (2021)  
**Download:** <https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data>  
Place the downloaded `vehicles.csv` in `data/vehicles.csv` before running.

The dataset is publicly available and contains no personal identifiers; no anonymisation is required.

---

## Setup & Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/main_analysis.ipynb
```

Open the notebook and run **Kernel → Restart & Run All**.  
All hyperparameters are in **Section 0** (first code cell).

---

## Project Structure

```
project/
├── data/
│   └── vehicles.csv        # Download from Kaggle (see above)
├── notebooks/
│   └── main_analysis.ipynb # All code inline — run this
├── report/
│   ├── report.tex          # IEEE LaTeX report
│   ├── references.bib
│   └── figures/
├── requirements.txt
└── README.md
```

---

## Key Notes

- Random seed: `42` everywhere for reproducibility
- Target: `log1p(price)` for training; `expm1()` to convert back to dollars
- Target encoding computed on train set only (no data leakage)
- XGBoost uses raw features; Ridge/Lasso/MLP use `StandardScaler`-normalised features
- MLP trained with 5 random seeds; best selected by validation score
- 80/10/10 train/val/test split, stratified by log-price deciles
