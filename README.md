# Blood Donation Prediction

A beginner-friendly machine learning project that predicts whether a donor will give blood again (`Made Donation in March 2007`) using past donation history from the Taiwan Blood Transfusion Service dataset.

## Dataset Features
- Recency (`Months since Last Donation`)
- Frequency (`Number of Donations`)
- Monetary (`Total Volume Donated`)
- Time (`Months since First Donation`)
- Target (`Made Donation in March 2007`: `1` = donated, `0` = did not donate)
- Drop `Unnamed: 0` before training

## What's Inside the Notebook
- **Task 1 (EDA):** Shape, missing-value/duplicate checks, target balance, summary stats, and correlation heatmap
- **Task 2 (Modeling):** Train/test split, class-imbalance handling, model comparison, hyperparameter tuning, and saving the best model with `pickle`
- **Reports:** Model comparison report (with production pick) and report on data challenges

## Tools Used
- Python, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-Learn, Pickle
```[cite: 3
