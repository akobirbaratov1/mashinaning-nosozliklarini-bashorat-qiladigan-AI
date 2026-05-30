# Machine Failure Prediction AI

This repository contains an Artificial Intelligence project designed to predict machine failures and analyze operation parameters such as torque. By leveraging machine learning models, this tool can help in predictive maintenance, reducing downtime and improving industrial efficiency.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Key Features](#key-features)
- [Data Preprocessing](#data-preprocessing)
- [Machine Learning Models](#machine-learning-models)
  - [Regression Tasks](#regression-tasks)
  - [Classification Tasks](#classification-tasks)
- [Results](#results)
- [Installation and Usage](#installation-and-usage)

## Overview
The goal of this project is twofold:
1. **Regression**: Predicting the **Torque [Nm]** based on other operational parameters.
2. **Classification**: Predicting **Machine failure** to identify potential issues before they occur.

## Dataset
The project uses the `ai.csv` dataset, which includes 10,000 records of machine operations. The dataset consists of the following features:
- **Type**: Quality of the product (L: Low, M: Medium, H: High).
- **Air temperature [K]**: Ambient temperature.
- **Process temperature [K]**: Temperature during the machining process.
- **Rotational speed [rpm]**: The speed at which the tool rotates.
- **Torque [Nm]**: The rotational force applied.
- **Tool wear [min]**: Time the tool has been used.
- **Machine failure**: Binary indicator of whether a failure occurred.
- **Specific Failure Modes**: TWF (Tool Wear Failure), HDF (Heat Dissipation Failure), PWF (Power Failure), OSF (Overstrain Failure), RNF (Random Failure).

## Key Features
- **Data Visualization**: Analysis of feature distributions and correlations using Seaborn and Matplotlib.
- **Outlier Removal**: Refining the dataset by filtering extreme values in rotational speed.
- **Feature Engineering**: Transforming categorical data (Product Type) into numerical format using one-hot encoding.
- **Model Comparison**: Evaluating multiple algorithms to find the most accurate prediction method.

## Data Preprocessing
- Removed redundant identifiers like `UDI` and `Product ID`.
- Filtered `Rotational speed [rpm]` to focus on values ≤ 1750 to remove outliers.
- Applied scaling to ensure all features contribute equally to the models.
- Balanced the dataset for classification to improve detection of the minority "failure" class.

## Machine Learning Models

### Regression Tasks
Used to predict the continuous variable **Torque**:
- **Gradient Boosting Regressor**
- **Random Forest Regressor**
- **Linear Regression**
- **Decision Tree Regressor**

### Classification Tasks
Used to predict the binary **Machine failure**:
- **Logistic Regression**
- **Support Vector Classifier (SVC)**
- **Gradient Boosting Classifier**

## Results

### Regression Performance
| Model | Test R2 | Test MSE |
| :--- | :--- | :--- |
| Random Forest Regression | 0.7821 | 0.2189 |
| Gradient Boosting Regression | 0.7811 | 0.2199 |
| Linear Regression | 0.7786 | 0.2226 |
| Decision Tree Regression | 0.5495 | 0.4528 |

### Classification Performance
The **Gradient Boosting Classifier** showed the best performance for identifying machine failures:
- **Accuracy**: 99%
- **Failure Class Precision**: 0.98
- **Failure Class Recall**: 0.81
- **F1-Score**: 0.88

## Installation and Usage
1. Clone the repository.
2. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```
3. Open and run the `Untitled2.ipynb` notebook to see the full analysis and model training process.
