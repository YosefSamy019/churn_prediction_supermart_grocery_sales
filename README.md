# Churn Prediction Pipeline

## Overview

This project builds an end-to-end customer churn prediction pipeline from raw transactional sales data. It covers data cleaning, feature engineering, churn label generation using time windows, exploratory analysis, model training with Bayesian hyperparameter optimization, evaluation, and model persistence.

---

## Step-by-Step Workflow

### 1. Environment & Dependencies

* Required Python libraries for data processing, visualization, machine learning, and Bayesian optimization are installed and imported.
* Scikit-learn is used for modeling and evaluation.
* Scikit-optimize is used for Bayesian hyperparameter tuning.

---

### 2. Utility Functions

* Helper functions are defined to save and load objects (models, scalers) using pickle for reuse and caching.

---

### 3. Dataset Loading

* Transactional sales data is loaded from a CSV file.
* The dataset represents invoices, customers, products, quantities, prices, and timestamps.

---

### 4. Data Exploration

* Initial inspection of the dataset structure using:

  * Sample records (head, random samples, tail)
  * Summary statistics
  * Data types and unique value counts
* This step helps identify data quality issues and feature types.

---

### 5. Data Preprocessing

#### 5.1 Feature Categorization

* Features are grouped into:

  * Numeric features
  * Categorical features
  * Date features

#### 5.2 Data Type Fixing

* Date columns are converted to datetime format.
* Numeric columns are cast to floating-point values.
* Categorical columns are cast to strings.

#### 5.3 Text Normalization

* All categorical values are converted to uppercase to ensure consistency.

#### 5.4 Duplicate Handling

* Duplicate rows are detected and removed.

#### 5.5 Missing Value Handling

* Common missing-value annotations are standardized to null values.
* Rows with missing categorical identifiers are dropped.
* Missing value statistics are reported before and after cleaning.

---

### 6. Visualization & Exploratory Analysis

#### 6.1 Sales Trend Analysis

* Time-series visualization of total sales amount to understand overall revenue trends.

#### 6.2 Customer Analysis

* Customers are ranked by:

  * Number of transactions
  * Total monetary contribution
* Both top and bottom contributors are analyzed.

---

### 7. Churn Dataset Generation

#### 7.1 Time-Window Strategy

* Churn is defined using rolling time windows:

  * Input (history) window: 180 days
  * Output (future) window: 90 days

#### 7.2 Feature Engineering (RFM-style)

For each customer within a time window, the following features are computed:

* Frequency (number of invoices)
* Total quantity purchased
* Average unit price
* Total monetary value
* Average transaction amount
* Recency (days since last purchase)
* Tenure (customer lifespan)
* Purchase rate
* Monetary value per purchase

#### 7.3 Churn Label Definition

* A customer is labeled as churned if they do not appear in the future window.

#### 7.4 Rolling Dataset Construction

* Churn datasets are generated monthly using a sliding time window.
* All samples are concatenated into a single churn dataset.

---

### 8. Churn Data Preprocessing

#### 8.1 Feature Selection

* Only engineered churn-related features and the churn label are retained.

#### 8.2 Duplicate Removal

* Duplicate churn records are identified and removed.

#### 8.3 Class Imbalance Check

* The distribution of churned vs non-churned customers is analyzed.

#### 8.4 Feature Distribution Analysis

* Feature distributions are visualized separately for churned and non-churned customers.

---

### 9. Correlation Analysis

* A correlation matrix is computed for input features.
* Highly correlated features are identified.
* One or more highly correlated features are dropped to reduce redundancy.

---

### 10. Train/Test Preparation

#### 10.1 Data Splitting

* The dataset is split into training and testing sets.
* Stratified sampling is used to preserve class distribution.

#### 10.2 Feature Scaling

* Min–Max scaling is applied to all input features.
* The scaler is saved for future inference consistency.

---

### 11. Model Encapsulation & Caching

* A custom model wrapper is used to:

  * Handle training and prediction
  * Cache trained models on disk
  * Reload existing models to avoid retraining

---

### 12. Model Selection & Hyperparameter Optimization

The following classifiers are trained using Bayesian optimization:

* Logistic Regression
* Decision Tree
* Random Forest

Key characteristics:

* Class imbalance handled using balanced class weights
* Bayesian optimization searches optimal hyperparameters
* F1-score is used as the primary optimization metric
* Cross-validation is applied during tuning

---

### 13. Model Training

* Each optimized model is trained on the scaled training dataset.
* Trained models are saved automatically.

---

### 14. Prediction

* Predictions are generated for both training and testing datasets.
* Results are stored within each model instance for evaluation.

---

### 15. Model Evaluation

#### 15.1 Evaluation Metrics

Models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-score

#### 15.2 Train vs Test Comparison

* Metrics are computed separately for training and testing sets.
* Results are aggregated into a comparison table.

#### 15.3 Visualization

* Bar charts are used to compare model performance across metrics and datasets.

---

## Outcome

* A complete churn prediction pipeline from raw sales data to evaluated machine learning models.
* Optimized models with saved artifacts ready for deployment or further analysis.
* Clear insights into customer behavior, churn drivers, and model performance.

---

## Notes

* The pipeline is modular and can be extended with additional models or features.
* The rolling time-window approach allows realistic churn labeling aligned with business scenarios.
