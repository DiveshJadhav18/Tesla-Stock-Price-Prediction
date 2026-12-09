# 📈 Tesla Stock Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the next-day movement of Tesla (TSLA) stock prices using Machine Learning classification algorithms.

The objective is to analyze historical stock market data, identify useful patterns, perform feature engineering, and build classification models to predict whether the next day's closing price will increase or decrease.

## 🎯 Project Objectives

- Analyze historical Tesla stock price data.
- Perform Exploratory Data Analysis (EDA).
- Understand stock price distributions and trends.
- Apply feature engineering to create meaningful features.
- Build and compare multiple Machine Learning classification models.
- Evaluate model performance using ROC-AUC scores.

## 📂 Project Structure

```text
Stock-Price-Prediction/
│
├── Stock_Price_Prediction.ipynb
├── Tesla.csv
└── README.md
```

## 📊 Dataset Description

**Dataset:** Tesla.csv

The dataset contains historical Tesla stock market information.

Important columns include:

| Feature | Description |
|---|---|
| Date | Date of stock trading |
| Open | Opening stock price |
| High | Highest stock price |
| Low | Lowest stock price |
| Close | Closing stock price |
| Adj Close | Adjusted closing price |
| Volume | Number of shares traded |

## 🛠️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading and Inspection
- Loaded the Tesla stock dataset using Pandas.
- Examined dataset dimensions, data types, and statistical summaries.
- Checked for missing values.

### 2. Exploratory Data Analysis (EDA)
- Visualized Tesla's closing stock price over time.
- Analyzed feature distributions using distribution plots.
- Identified potential outliers using box plots.
- Examined yearly stock price trends.
- Analyzed correlations between numerical features.

### 3. Data Preprocessing and Feature Engineering

Created additional features from the original dataset:

- **Day:** Extracted day from the date.
- **Month:** Extracted month from the date.
- **Year:** Extracted year from the date.
- **Quarter End:** Identified whether a month falls at the end of a quarter.
- **Open-Close:** Difference between opening and closing prices.
- **Low-High:** Difference between lowest and highest prices.

### 4. Target Variable Creation

Created a binary target variable based on the next day's closing price:

- `1` – Next day's closing price is higher than the current day's closing price.
- `0` – Next day's closing price is not higher than the current day's closing price.

### 5. Feature Selection and Scaling

Selected the following features for model training:

- Open-Close
- Low-High
- Quarter End

Applied StandardScaler to standardize the selected features.

### 6. Model Training

Implemented and compared the following classification algorithms:

1. Logistic Regression
2. Support Vector Classifier (SVC) with Polynomial Kernel
3. XGBoost Classifier

### 7. Model Evaluation

Evaluated the models using:

- Training ROC-AUC Score
- Testing ROC-AUC Score
- Confusion Matrix

## 📈 Machine Learning Concepts Practiced

- Exploratory Data Analysis
- Feature Engineering
- Binary Classification
- Feature Scaling
- Logistic Regression
- Support Vector Machines
- Ensemble Learning (XGBoost)
- ROC-AUC Evaluation
- Confusion Matrix

## ⚙️ Installation and Usage

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Stock-Price-Prediction
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run:**

`Stock_Price_Prediction.ipynb`

Make sure `Tesla.csv` is present in the same directory as the notebook.

## 🚀 Future Improvements

- Use chronological train-test splitting for time-series data.
- Prevent data leakage during preprocessing.
- Experiment with additional technical indicators.
- Perform hyperparameter tuning.
- Compare additional classification algorithms.
- Evaluate performance using cross-validation.

## 👨‍💻 Author

**Divesh Jadhav**

Computer Engineering Student | Machine Learning Enthusiast

---

⭐ If you find this project useful, consider giving the repository a star!
