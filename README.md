# 📈 Sales Forecasting Model — Superstore Retail Dataset

> Predicting the next 3 months of retail sales using ARIMA Time Series Forecasting  
> Built with Python | Pandas | Statsmodels | Matplotlib | Seaborn

---

## 🔍 Project Overview

This project builds an end-to-end **Sales Forecasting pipeline** using historical retail data from the Kaggle Superstore dataset. It covers data cleaning, exploratory data analysis (EDA), time series modeling with ARIMA, and visual comparison of actual vs predicted sales.

This project was built as part of my **Data Analytics & AI Portfolio** to demonstrate skills in:
- Time Series Analysis
- Forecasting & Predictive Modeling
- Data Visualization
- Model Evaluation

---

## 🎯 Objective

**Historical Sales Data → EDA → Train Forecasting Model → Predict Next 3 Months → Visualize Actual vs Predicted**

---

## 📊 Dataset

| Detail | Info |
|--------|------|
| **Source** | [Kaggle — Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| **File** | `Sample - Superstore.csv` |
| **Records** | ~9,994 rows |
| **Time Range** | 2014 – 2017 |
| **Key Columns** | Order Date, Sales, Category, Sub-Category, Region, Profit |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3** | Core programming language |
| **Pandas** | Data loading, cleaning, aggregation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Enhanced charts |
| **Statsmodels** | ARIMA time series model |
| **Scikit-learn** | Model evaluation metrics |
| **Google Colab** | Development environment |
| **GitHub** | Version control & portfolio |

---

## 📁 Project Structure

```
sales-forecasting-model/
│
├── 📓 Sales_Forecasting_Project.ipynb   # Main Jupyter Notebook
│
├── 📂 data/
│   └── Sample - Superstore.csv          # Raw dataset (from Kaggle)
│
├── 📂 outputs/
│   ├── sales_trend.png                  # Monthly sales trend chart
│   ├── yearly_sales.png                 # Yearly sales comparison
│   ├── category_sales.png              # Sales by category
│   └── actual_vs_predicted.png         # Final forecast chart
│
└── README.md                            # Project documentation
```

---

## 🔄 Project Workflow

```
📥 Load Data
     ↓
🧹 Clean & Preprocess
  (Parse dates, group by month)
     ↓
📊 Exploratory Data Analysis
  (Trends, seasonality, category breakdown)
     ↓
🔀 Train / Test Split
  (Last 3 months = test set)
     ↓
🤖 Train ARIMA Model
  (order = 1,1,1)
     ↓
🔮 Forecast Next 3 Months
     ↓
📉 Evaluate with MAE, RMSE, MAPE
     ↓
📈 Visualize Actual vs Predicted
```

---

## 📈 Key Visualizations

### 1. Monthly Sales Trend
Shows the overall trajectory of sales from 2014 to 2017, including seasonal patterns and growth trends.

### 2. Yearly Sales Comparison
Bar chart comparing total annual sales across all years in the dataset.

### 3. Sales by Category
Horizontal bar chart breaking down sales across Technology, Furniture, and Office Supplies.

### 4. Actual vs Predicted (Main Output)
The core deliverable — overlaying real sales figures with the ARIMA model's 3-month forecast.

---

## 🤖 Model Details

| Parameter | Value |
|-----------|-------|
| **Model** | ARIMA |
| **Order** | (1, 1, 1) |
| **Training Set** | All months except last 3 |
| **Test Set** | Last 3 months |
| **Forecast Horizon** | 3 months |

---

## 📏 Model Performance

| Metric | Description |
|--------|-------------|
| **MAE** | Mean Absolute Error — average $ difference |
| **RMSE** | Root Mean Squared Error — penalizes large errors |
| **MAPE** | Mean Absolute Percentage Error — % accuracy |

> ✅ A MAPE under 15% indicates a strong forecasting model.

---

## 🚀 How to Run This Project

### Option 1 — Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com)
2. Upload the notebook `Sales_Forecasting_Project.ipynb`
3. Upload `Sample - Superstore.csv` when prompted
4. Run all cells in order (Runtime → Run All)

### Option 2 — Local Setup
```bash
# Clone this repository
git clone https://github.com/YOUR_USERNAME/sales-forecasting-model.git
cd sales-forecasting-model

# Install dependencies
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter

# Launch Jupyter
jupyter notebook Sales_Forecasting_Project.ipynb
```

---

## 📦 Dependencies

```
pandas
numpy
matplotlib
seaborn
statsmodels
scikit-learn
jupyter
```

Install all at once:
```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn jupyter
```

---

## 💡 Key Learnings

- How to aggregate raw transactional data into a monthly time series
- How to use ACF and PACF plots to determine ARIMA parameters
- How to split time series data for train/test validation
- How to evaluate forecasting accuracy using MAE, RMSE, and MAPE
- How to build clear, publication-quality charts for business communication

---

## 🔮 Future Improvements

- [ ] Try SARIMA model to capture seasonal patterns
- [ ] Build Prophet model (by Meta) for comparison
- [ ] Add region-wise and category-wise forecasting
- [ ] Deploy as an interactive Power BI dashboard
- [ ] Create a Streamlit web app for real-time predictions

---

## 👩‍💻 About Me

**Chinki Choudhary**  
Final-Year B.Tech Student — AI & Machine Learning  
📍 India | 🎯 Seeking Data Analyst / BI Analyst / GenAI Roles

**Skills:** Python · SQL · Power BI · Tableau · Pandas · Machine Learning · Generative AI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/YOUR_PROFILE)
[![Portfolio](https://img.shields.io/badge/Portfolio-View-green?style=flat)](https://YOUR_PORTFOLIO_LINK)
[![Fiverr](https://img.shields.io/badge/Fiverr-Hire_Me-brightgreen?style=flat&logo=fiverr)](https://fiverr.com/YOUR_PROFILE)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ **If you found this project helpful, please give it a star!** ⭐
