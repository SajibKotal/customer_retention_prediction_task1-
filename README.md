
# Customer Retention Prediction

A complete machine learning pipeline to predict whether a customer will churn (turnover) based on their historical data. The project focuses on understanding customer behavior, preprocessing data, designing ML/DL models, and evaluating their performance.



## Project Overview
Customer retention is critical for business success. This project aims to predict customer churn using various machine learning and deep learning models. The workflow includes data exploration, preprocessing, feature engineering, model training, and performance evaluation.

---

## Key Features
- Comprehensive data exploration and visualization (EDA)
- Proper data preprocessing and cleaning
- Feature engineering and scaling
- Training multiple models:
  - Random Forest
  - XGBoost
  - LightGBM
  - Artificial Neural Network (ANN)
- Evaluation using Precision, Recall, F1-score, Confusion Matrix, and ROC Curve

---

## Dataset
The dataset contains historical customer information, including demographic, transactional, and behavioral features. The target variable is `Churn` (whether the customer left or stayed).

---

## Workflow

### 1. Loading the Dataset
- Load the dataset into a pandas DataFrame
- Inspect basic statistics and structure

### 2. Data Understanding & Exploratory Data Analysis (EDA)
- Understand dataset features and data types
- Check for missing values and visualize them as a matrix
- Analyze feature distributions
- Visualize relationship between features and target (`Churn`)
- Identify outliers using boxplots

### 3. Data Preprocessing
- Encode categorical features using `LabelEncoder`
- Check feature correlation with target (`Churn`)
- Visualize correlations
- Drop unnecessary columns (feature engineering)
- Standardize numerical features
- Split data into training and test sets
- Apply feature scaling

### 4. Model Design and Performance Evaluation
- **Random Forest**
  - Train model and evaluate using Precision, Recall, F1-score
  - Confusion Matrix & ROC Curve
- **XGBoost**
  - Train model and evaluate
  - Confusion Matrix & ROC Curve
- **LightGBM**
  - Train model and evaluate
  - Confusion Matrix & ROC Curve
- **Artificial Neural Network (ANN)**
  - Design and train ANN
  - Evaluate model performance
  - Confusion Matrix & ROC Curve

---

## Technologies & Libraries
- Python 3.x
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- TensorFlow / Keras

---

## Setup instructions 
1. Clone the repository:
```bash
git clone <https://github.com/SajibKotal/customer_retention_prediction_task1-.git>

```
Run the jupyterNotebook kernel and install the requrement package by pip in jupyterNotebook.

## Key result

Customers with a high churn probability can be targeted with retention strategies before they actually leave 