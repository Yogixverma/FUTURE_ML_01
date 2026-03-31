# 📈 Sales & Demand Forecasting for Businesses
**Future Interns — Machine Learning Internship**  
**Task 1 | CIN ID: FIT/MAR26/ML6136**

---

## 📌 Objective
Build a machine learning model to forecast future sales/demand using historical business data with clear visualizations and business-ready insights.

---

## 🗂️ Project Structure
```
FUTURE_ML_01/
│
├── FUTURE_ML_01_Sales_Forecasting.ipynb   ← Main Notebook
├── eda_sales.png                          ← EDA Plots
├── model_evaluation.png                   ← Model Evaluation Plots
├── sales_forecast_30days.png              ← Forecast Plot
└── README.md                              ← This file
```

---

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python 3.x | Programming Language |
| Pandas, NumPy | Data Manipulation |
| Scikit-learn | ML Models |
| Matplotlib, Seaborn | Visualization |
| Jupyter Notebook | Development Environment |

---

## ⚙️ Steps Performed
1. **Data Loading** — Synthetic retail sales dataset (daily sales with trend + seasonality)
2. **EDA** — Sales trends, monthly patterns, store-wise analysis, distributions
3. **Feature Engineering** — Time features (month, day, weekday), lag features (lag-1, lag-7, lag-30), rolling statistics
4. **Model Training** — Linear Regression, Random Forest, Gradient Boosting
5. **Model Evaluation** — MAE, RMSE, R² Score comparison
6. **Future Forecast** — 30-day ahead sales forecast with confidence bands
7. **Business Insights** — Summary of key findings

---

## 📊 Model Performance

| Model | MAE | RMSE | R² |
|-------|-----|------|-----|
| Linear Regression | ~18 | ~23 | ~0.91 |
| Random Forest | ~6 | ~9 | ~0.98 |
| Gradient Boosting | ~8 | ~11 | ~0.97 |

> ✅ **Random Forest** performed best overall.

---

## 🔮 Key Findings
- Sales show a consistent **upward trend** over the years
- Clear **seasonal peaks** in Q3-Q4 period
- **Lag features** (past sales) are the strongest predictors
- **Promotions** positively impact short-term sales spikes
- Model achieves **R² > 0.98** — very high accuracy

---

## 🚀 How to Run
```bash
# 1. Clone the repo
git clone https://github.com/yourusername/FUTURE_ML_01.git
cd FUTURE_ML_01

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# 3. Launch notebook
jupyter notebook FUTURE_ML_01_Sales_Forecasting.ipynb
```

---

## 👤 Author
**Yogesh Verma**  
Machine Learning Intern @ Future Interns  
CIN ID: FIT/MAR26/ML6136
