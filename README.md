# Telco Customer Churn Prediction Pipeline
### Course: ITAI1371 - Introduction to Machine Learning (Final Exam)
### Student Name: Cuong Dang (Student ID: W217887095)

---

## 📌 Project Overview
This repository contains a complete, production-ready machine learning classification pipeline built on the 7,043-row Telco Customer Churn dataset. The primary objective is solving customer attrition by maximizing the **Recall score**, ensuring high-risk churning subscribers are programmatically identified to secure corporate revenue.

All preprocessing gaps identified in the mid-term evaluation have been completely resolved:
- **Null-Value Imputation:** Fixed blank whitespace cells using training feature medians.
- **Categorical Feature Transformation:** Encoded all 15 predictor categories into a numeric sparse matrix via One-Hot Encoding (expanding the matrix to 34 numeric dimensions).
- **Coordinate Standardization:** Standardized continuous features using `StandardScaler` (preserving original distribution shapes rather than incorrect normalization processes).
- **Feature Engineering:** Programmatically synthesized 4 custom metrics (`AverageChargePerMonth`, `HasInternet`, `NumberOfServices`, and `IsLongTermContract`).

---

## 📊 Summary of Model Performance (Hidden Test Set)
The pipeline splits data into Train (70%), Validation (15%), and Test (15%) allocations. The advanced **Bayesian Stacking Ensemble** delivered the optimal overall performance on the completely hidden test partition:
- **Winning Framework:** Bayesian Stacking Ensemble (Top 3 Blended)
- **Peak Test Recall:** **80.07%**
- **Test F1-Score:** **0.6311**
- **Test ROC-AUC:** **0.8452**

*The K-Nearest Neighbors Classifier performed the worst due to the curse of dimensionality in high-dimensional feature spaces.*

---

## 📁 Repository Directory Layout & Deliverables
The project files are structured as follows to comply with the final exam submission barem:

1. `CUONG_DANG_ML_ITAI1371_12321_FINAL.ipynb` - Master Jupyter Notebook containing all 11 executed, warning-free Python cells.
2. `Final_Cleaned_Output.csv` - The exported, fully encoded, and verified leak-free dataset matrix.
3. `Model_Comparison_Matrix.pdf` - The structural evaluation results grid matching course formatting standards.
4. `Model_Comparison_Matrix.csv` - The raw spreadsheet data file of the performance matrix.
5. `Final_Project_Report.pdf` - Comprehensive, multi-page technical analysis and write-up report.
6. `Reflection_Journal.pdf` - Standalone personal journal detailing individual project accountability and mid-term updates.
7. `Presentation_Deck.pdf` - Concise 4-slide overview deck summarizing the analytical framework.
8. `score.png` / `before_preprocessing_plots.png` / `after_preprocessing_plots.png` - Visual image verification artifacts.
