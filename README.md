# Multilinear-Regression-on-CAR-DETAILS-FROM-CAR-DEKHO
# Assignment: Predicting the Selling Price of Used Cars

##  Problem Statement
In this assignment, you will build a Machine Learning model using **Multilinear Regression (Multiple Linear Regression)** to predict the selling price of a used car based on its characteristics.

You are provided with a used-car dataset containing information such as manufacturing year, kilometres driven, fuel type, seller type, transmission type, and ownership history. Your objective is to understand the dataset, perform exploratory data analysis (EDA), preprocess the data, build a regression model, evaluate its performance, and use the trained model to predict the selling price of a new car.

---

## 💼Business Scenario
Imagine you are working as a Data Scientist for a pre-owned car marketplace (similar to CarDekho). The company wants to develop an automated pricing engine that estimates the fair market value of a used car based on its features.

Implementing this system will:
1.  **Standardize Pricing:** Remove subjectivity from car valuation.
2.  **Increase Trust:** Provide transparent, data-driven pricing for buyers and sellers.
3.  **Optimize Profit Margins:** Assist the acquisition team in purchasing cars at optimal rates.

Your task is to build and evaluate the first version of this price prediction model using multiple linear regression.

---

## 📊 Table Details & Features Schema
The dataset `CAR DETAILS FROM CAR DEKHO.csv` contains information about various used cars. Below is the description of the columns (features) in the dataset:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| **name** | Categorical (String) | The brand and model of the car (e.g., Maruti Swift, Hyundai i20). |
| **year** | Numerical (Integer) | The year of manufacture of the car. |
| **selling_price** | Numerical (Continuous) | **Target Variable:** The price at which the owner wants to sell the car (in INR). |
| **km_driven** | Numerical (Continuous) | The total distance covered by the car in kilometers. |
| **fuel** | Categorical (String) | The fuel type of the car (Petrol, Diesel, CNG, LPG, Electric). |
| **seller_type** | Categorical (String) | Whether the seller is an Individual, Dealer, or Trustmark Dealer. |
| **transmission** | Categorical (String) | The gearbox type of the car (Manual or Automatic). |
| **owner** | Categorical (String) | Ownership history (First Owner, Second Owner, Third Owner, etc.). |

---

## 🎯 Assignment Objectives
By completing this assignment, you should be able to:
*   Understand a real-world dataset and identify its features.
*   Perform data exploration and statistical analysis.
*   Identify missing values and duplicate records.
*   Perform data cleaning and preprocessing.
*   Visualize relationships between independent and dependent variables.
*   Encode categorical variables into numerical values.
*   Split the dataset into training and testing datasets.
*   Build a Multiple Linear Regression model.
*   Evaluate model performance using regression metrics.
*   Predict the selling price for a completely new car record.

---

## 📦 Final Deliverables
Every student must submit:
1.  **A Jupyter Notebook (.ipynb)** containing the complete Python implementation.
2.  All code cells must be executed and their outputs visible.
3.  EDA visualizations and interpretations.
4.  Data preprocessing and encoding steps.
5.  Trained Multiple Linear Regression model.
6.  Model evaluation metrics.
7.  Prediction for the new car record.
8.  A short conclusion explaining the model's performance.

> **Suggested GitHub Repository Name:** `Used-Car-Price-Prediction-Multilinear-Regression`
