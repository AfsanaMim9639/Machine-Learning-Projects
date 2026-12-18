# 📈 Sales Trend Forecasting Using Linear Regression

A time series project that forecasts weekly sales using date-based feature engineering and a Linear Regression model.

---

## 📊 Project Overview

This project analyzes weekly sales data (2015 onward, 417 records) collected from Kaggle, builds time-based features from the date column, and trains a Linear Regression model to forecast sales trends through 2025.

### ✨ Key Highlights

- 📅 Date-based feature engineering (Day of Week, Week of Year, Month, Year, Day of Year)
- ⏳ Chronological 80/20 train-test split (no shuffling, no data leakage)
- 🤖 Linear Regression model with **95.31% R² score**
- 🎯 RMSE of **27.58** (only **1.47%** of mean test sales)
- 📉 Residual analysis (scatter plot and histogram)
- 🔮 Long-range weekly trend forecast from 2023-01-01 to 2025-12-31
- 📊 Visualization of actual, predicted and forecasted sales

---

## 📁 Dataset

| Property | Details |
|----------|---------|
| **Source** | Kaggle (Sales data) |
| **Total Records** | 417 |
| **Columns** | `Date`, `Sales` |
| **Frequency** | Weekly (Sundays) |
| **Missing Values** | None |

---

## 🛠️ Technology Stack

**Language:** Python

**Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib

**Environment:** Jupyter Notebook / Google Colab

---

## ⚙️ Methodology

```
Data Loading → Cleaning → Date Parsing → Feature Engineering → Time-based Split → Model Training → Evaluation → Residual Analysis → Forecasting
```

1. **Data Cleaning** – Dropped unused index column, converted `Date` to datetime
2. **Feature Engineering** – Extracted DayOfWeek, WeekOfYear, Month, Year and DayOfYear from the date
3. **Visualization** – Plotted weekly sales trend over time
4. **Train/Test Split** – First 80% of records for training, last 20% for testing
5. **Model Training** – Linear Regression
6. **Evaluation** – MSE, RMSE and R² score
7. **Residual Analysis** – Scatter plot (residuals vs. predicted) and histogram of residuals
8. **Forecasting** – Predicted weekly sales trend for 2023-01-01 to 2025-12-31

---

## 🏆 Results

| Metric | Value |
|--------|:-----:|
| **R² Score** | 95.31% |
| **Mean Squared Error** | 760.92 |
| **RMSE** | 27.58 |
| **RMSE as % of Mean Sales** | 1.47% |

✅ The model captures the strong upward trend in sales and generalizes well on the held-out test set.

> **Note:** Linear Regression models the overall trend but does not capture seasonality, so this project is best described as trend-based forecasting.

---

## 🚀 Setup & Installation

### Prerequisites

- Python 3.8+
- Jupyter Notebook or Google Colab

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/AfsanaMim9639/<your-repo-name>.git

# 2. Navigate to the project directory
cd <your-repo-name>

# 3. Install dependencies
pip install pandas numpy scikit-learn matplotlib

# 4. Add the dataset (Sales data.csv) to the project folder

# 5. Launch the notebook
jupyter notebook Time_Series_Forcasting.ipynb
```

---

## 📂 Project Structure

```
├── Time_Series_Forcasting.ipynb
├── Sales data.csv
└── README.md
```

---

## 🔭 Future Improvements

- Try ARIMA, SARIMA, Prophet and LSTM models to capture seasonality
- Add lag and rolling-average features
- Use time series cross-validation
- Compare multiple models using RMSE and MAPE

---

## 👩‍💻 Developer

**Afsana Mim**

[![GitHub](https://img.shields.io/badge/GitHub-AfsanaMim9639-black?style=for-the-badge&logo=github)](https://github.com/AfsanaMim9639)

---

## 🙏 Acknowledgments

- Kaggle (dataset source)
- [Scikit-learn](https://scikit-learn.org/)
