# 🍷 Wine Quality Prediction Using Machine Learning

## 📌 Project Overview

Wine Quality Prediction is a Machine Learning project that predicts the quality of wine based on its physicochemical properties.

The project uses the Wine Quality Dataset, which contains different chemical characteristics of wine, such as fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, density, pH, sulphates, and alcohol.

A **Random Forest model** is trained to learn patterns from the dataset and predict wine quality based on the given input features.

A predictive system is also developed to make predictions on new wine samples.

## 🎯 Objectives

- Understand and analyze the Wine Quality Dataset.
- Perform data preprocessing and cleaning.
- Conduct Exploratory Data Analysis (EDA).
- Understand relationships between different wine features.
- Build a Machine Learning model using Random Forest.
- Evaluate the model's performance.
- Develop a predictive system for new wine samples.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📊 Dataset Description

The dataset contains 12 columns, including 11 input features and one target variable.

### Input Features

| Feature | Description |
|---|---|
| Fixed Acidity | Amount of fixed acids in wine |
| Volatile Acidity | Amount of volatile acids |
| Citric Acid | Amount of citric acid |
| Residual Sugar | Amount of sugar remaining after fermentation |
| Chlorides | Amount of salt in wine |
| Free Sulfur Dioxide | Free sulfur dioxide content |
| Total Sulfur Dioxide | Total sulfur dioxide content |
| Density | Density of wine |
| pH | Acidity or alkalinity level |
| Sulphates | Sulphate content |
| Alcohol | Alcohol content |

**Target Variable:** `quality`

The target variable represents the quality score of the wine.

### Sample Dataset

| Fixed Acidity | Volatile Acidity | Citric Acid | Alcohol | Quality |
|---:|---:|---:|---:|---:|
| 7.4 | 0.70 | 0.00 | 9.4 | 5 |
| 7.8 | 0.88 | 0.00 | 9.8 | 5 |
| 7.8 | 0.76 | 0.04 | 9.8 | 5 |
| 11.2 | 0.28 | 0.56 | 9.8 | 6 |
| 7.4 | 0.70 | 0.00 | 9.4 | 5 |

*The table displays selected columns from the first five records.*

## ⚙️ Project Workflow

### 1. Data Collection
- Load the Wine Quality Dataset using Pandas.
- Examine the dataset's shape, columns, and data types.
- Display the first five records.

### 2. Data Preprocessing
- Check for missing values.
- Identify duplicate records.
- Separate input features and target variable.
- Split the dataset into training and testing sets.

### 3. Exploratory Data Analysis (EDA)
- Analyze the distribution of wine quality.
- Understand the relationship between different features.
- Visualize feature correlations using heatmaps.
- Explore important patterns in the dataset.

### 4. Model Building

**Algorithm: Random Forest**

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to generate predictions.

It helps capture relationships between wine characteristics and quality scores.

### 5. Model Evaluation

Evaluate the trained model using appropriate performance metrics to understand how well it predicts wine quality.

### 6. Predictive System

A predictive system is developed using the trained Random Forest model.

- Accepts input values for the 11 wine characteristics.
- Processes the input features.
- Uses the trained model to make predictions.
- Returns the predicted wine quality score.

This allows predictions on new wine samples without retraining the model.

## 📁 Project Structure

```text
Wine-Quality-Prediction/
│
├── wine_quality_prediction.ipynb
├── dataset.csv
└── README.md
```

*Update the filenames according to your actual repository.*

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Shivangi42/Wine-Quality-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Wine-Quality-Prediction
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 4. Run the Project

Open the Jupyter Notebook or Google Colab notebook and execute the cells sequentially.

## 📚 Key Learnings

- Data analysis and preprocessing using Pandas and NumPy.
- Exploratory Data Analysis and data visualization
