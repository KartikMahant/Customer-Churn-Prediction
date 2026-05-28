# 📊 Customer Churn Prediction

A complete machine learning project for predicting customer churn using advanced machine learning techniques. This project demonstrates an end-to-end ML workflow including data preprocessing, exploratory data analysis (EDA), handling class imbalance with SMOTE, model training using XGBoost, evaluation, and feature importance analysis.

---

# 🚀 Project Overview

Customer churn prediction is a critical business problem that helps organizations identify customers who are likely to discontinue their services. By predicting churn early, companies can take proactive retention measures and improve customer satisfaction.

This project uses the **Customer Churn Dataset** and applies machine learning techniques to build a high-performing classification model.

---

# 🔑 Features

- Complete machine learning pipeline
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Feature engineering
- Handling imbalanced datasets using SMOTE
- Model training with XGBoost
- Cross-validation and performance evaluation
- Confusion matrix visualization
- ROC-AUC analysis
- Feature importance visualization

---

# 📁 Dataset Information

### Dataset Details

- **Dataset Name:** Telco Customer Churn
- **Records:** 7043 customers
- **Features:** 21 columns
- **Target Variable:** `Churn`

### Common Features

| Feature | Description |
|--------|-------------|
| gender | Customer gender |
| SeniorCitizen | Whether customer is senior citizen |
| Partner | Whether customer has partner |
| Dependents | Whether customer has dependents |
| tenure | Number of months customer stayed |
| PhoneService | Phone subscription |
| InternetService | Internet provider type |
| Contract | Contract type |
| PaymentMethod | Payment method |
| MonthlyCharges | Monthly bill amount |
| TotalCharges | Total charges |
| Churn | Target variable |

---

# 🛠️ Technologies Used

## Programming Language

- Python 3.x

## Libraries & Frameworks

### Data Manipulation
- pandas
- numpy

### Visualization
- matplotlib
- seaborn

### Machine Learning
- scikit-learn
- xgboost
- imbalanced-learn (SMOTE)

### Model Saving
- joblib

---

# 📂 Project Structure

```bash
customer-churn-prediction/
│
├── customer_churn_prediction.ipynb
├── README.md
├── requirements.txt
├── dataset.csv
└── models

```

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
```

---

## 2️⃣ Create Virtual Environment (Optional)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / Mac

```bash
python -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

### Using requirements.txt

```bash
pip install -r requirements.txt
```

### Manual Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn joblib
```

---

# ▶️ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```bash
customer_churn_prediction.ipynb
```

Run all notebook cells sequentially.

---

# 📊 Project Workflow

---

## 1. Import Libraries

The project starts by importing required Python libraries for:

- Data analysis
- Visualization
- Machine learning
- Evaluation metrics

---

## 2. Load Dataset

Dataset is loaded using pandas:

```python
df = pd.read_csv("dataset.csv")
```

Tasks performed:
- Inspect dataset shape
- Check missing values
- Verify data types
- Understand feature distributions

---

## 3. Exploratory Data Analysis (EDA)

EDA helps understand customer behavior patterns.

### Visualizations Included

- Churn distribution
- Correlation heatmaps
- Contract type analysis
- Monthly charges distribution
- Tenure analysis
- Payment method insights

### Key Business Insights

- Month-to-month customers churn more
- Long tenure customers are more loyal
- Fiber optic users show higher churn
- Electronic check users churn more frequently

---

# 🔧 Data Preprocessing

## Data Cleaning

- Handling missing values
- Converting categorical values
- Removing inconsistencies

## Feature Encoding

Categorical variables encoded using:
- Label Encoding
- One-Hot Encoding

## Feature Scaling

Numerical features normalized using:

```python
StandardScaler()
```

---

# ⚖️ Handling Imbalanced Data

Customer churn datasets are typically imbalanced.

This project uses:

## SMOTE (Synthetic Minority Oversampling Technique)

```python
SMOTE()
```

Benefits:
- Balances churn/non-churn classes
- Prevents model bias
- Improves recall performance

---

# 🤖 Model Training

## Algorithm Used

### XGBoost Classifier

XGBoost was selected because of:
- High accuracy
- Speed and efficiency
- Excellent handling of tabular data
- Built-in regularization

### Example

```python
XGBClassifier()
```

---

# 📈 Model Evaluation

The trained model is evaluated using multiple metrics.

## Metrics Used

| Metric | Purpose |
|--------|----------|
| Accuracy | Overall correctness |
| Precision | Correct positive predictions |
| Recall | Detecting churn customers |
| F1 Score | Balance between precision & recall |
| ROC-AUC | Model discrimination ability |

---

## Confusion Matrix

Helps understand:
- True Positives
- False Positives
- True Negatives
- False Negatives

---

## ROC Curve

ROC-AUC score achieved approximately:

```text
0.83+
```

This indicates strong classification performance.

---

# 📌 Feature Importance

Feature importance analysis identifies the most influential churn factors.

### Important Features

- Contract Type
- Monthly Charges
- Tenure
- Internet Service
- Payment Method

Visualization included using XGBoost feature importance plots.

---

# 📉 Sample Results

| Metric | Score |
|--------|--------|
| Accuracy | High |
| Precision | Strong |
| Recall | Strong |
| F1 Score | Balanced |
| ROC-AUC | ~0.83 |

> Scores may vary slightly depending on train-test split and random state.

---

# 🌟 Business Insights

## Customers More Likely to Churn

- Month-to-month contract users
- Customers with high monthly charges
- Fiber optic internet users
- Electronic check payment users

## Customers Less Likely to Churn

- Long-term contract customers
- Customers with longer tenure
- Customers using bundled services

---

# ✅ Skills Demonstrated

This project demonstrates practical knowledge of:

- Machine Learning
- Data Analysis
- Data Visualization
- Feature Engineering
- Imbalanced Classification
- Model Evaluation
- Business Problem Solving

---

# 🔮 Future Improvements

Potential enhancements:

- Hyperparameter tuning using GridSearchCV
- Optuna optimization
- Streamlit dashboard deployment
- Flask/FastAPI API deployment
- SHAP explainability integration
- Docker containerization
- CI/CD pipeline setup

---

# 📦 Requirements

Example `requirements.txt`

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
imbalanced-learn
joblib
jupyter
```

---

# 🤝 Contributing

Contributions are welcome.

## Steps to Contribute

1. Fork repository
2. Create feature branch
3. Commit changes
4. Push branch
5. Open pull request

---

# 📜 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

Kartik Mahant 

---

# ⭐ Acknowledgements

- Customer Churn Dataset
- Scikit-learn Documentation
- XGBoost Documentation
- Open-source ML community