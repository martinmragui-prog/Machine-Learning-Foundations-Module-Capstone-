# MACHINE LEARNING PROJECT PROPOSAL

## Used Car Price Prediction Using Supervised Regression Machine Learning Algorithms

**Student:** Martin Ragui
**Course:** Machine Learning Foundations
**Institution:** Zindua School
**Project Area:** Machine Learning, Predictive Analytics and Automotive Industry
**Project Type:** Supervised Machine Learning – Regression
**Dataset:** Craigslist Cars and Trucks Data
**Dataset Source:** Kaggle
**Year:** 2026

---

## 1. Introduction

The used car market is an important part of the automotive industry, providing buyers and sellers with opportunities to trade previously owned vehicles. However, determining the appropriate selling price of a used vehicle can be challenging because vehicle prices depend on several factors, including manufacturing year, mileage, manufacturer, vehicle condition, fuel type, transmission and engine specifications.

Traditional methods of estimating vehicle prices may rely on personal experience, market comparisons and manual assessments. These approaches may result in inconsistent price estimations.

Machine learning provides an opportunity to analyse historical vehicle listing data and identify relationships between vehicle characteristics and their advertised prices.

This project will apply supervised machine learning regression techniques to develop models capable of predicting used-car prices using the Craigslist Cars and Trucks Dataset. Multiple regression algorithms will be trained, evaluated and compared to identify the model that produces the most accurate predictions.

## 2. Problem Statement

Determining the appropriate selling price of a used vehicle is a challenge for both buyers and sellers. Vehicle prices are influenced by multiple factors, including manufacturing year, mileage, manufacturer, vehicle condition, fuel type and transmission.

Without a systematic approach to analysing these factors, sellers may advertise vehicles at unrealistic prices, while buyers may struggle to determine whether advertised prices are reasonable.

This project seeks to address this problem by developing machine learning regression models that use historical vehicle listing information to predict used-car advertised prices. The project will investigate the relationship between vehicle characteristics and prices and compare different regression algorithms to identify an effective predictive model.

## 3. Project Objectives

### 3.1 Main Objective

To develop and evaluate supervised machine learning regression models for predicting used-car advertised prices using vehicle characteristics from the Craigslist Cars and Trucks Dataset.

### 3.2 Specific Objectives

1. To obtain and understand the Craigslist Cars and Trucks Dataset.
2. To perform data cleaning and preprocessing to improve data quality.
3. To conduct exploratory data analysis to identify patterns and relationships between vehicle characteristics and advertised prices.
4. To identify relevant independent variables that contribute to used-car price prediction.
5. To implement different supervised regression algorithms for predicting vehicle prices.
6. To optimise model performance using cross-validation and hyperparameter tuning.
7. To evaluate and compare the regression models using appropriate evaluation metrics.
8. To identify the most suitable regression model for predicting used-car advertised prices.

## 4. Research Questions

The project will address the following research questions:

1. Which vehicle characteristics have the greatest influence on used-car advertised prices?
2. What relationships exist between vehicle characteristics and advertised prices?
3. How accurately can supervised regression algorithms predict used-car prices?
4. Which regression algorithm provides the best predictive performance?
5. How does regularisation affect the performance of regression models?

## 5. Dataset Description and Source

The project will use the publicly available Craigslist Cars and Trucks Dataset, originally compiled by Austin Reese and hosted on Kaggle.

**Dataset details:**

- **Dataset name:** Craigslist Cars and Trucks Data
- **Dataset creator:** Austin Reese
- **Source platform:** Kaggle
- **Dataset website:** [https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- **Dataset file:** `vehicles.csv`
- **File format:** CSV
- **Data type:** Structured vehicle listing data

The commonly distributed version contains approximately 426,880 records and 26 columns. The actual number of records and variables will be verified after downloading and inspecting the dataset.

The dataset contains vehicle advertisement information collected from Craigslist across different locations in the United States. It includes vehicle characteristics, technical specifications and advertised prices.

### 5.1 Dependent Variable

The dependent variable will be:

- **Price (`price`):** The advertised selling price of a used vehicle, measured in US dollars.

### 5.2 Independent Variables

The project will investigate the following potential independent variables:

| Variable     | Description                       |
| ------------ | --------------------------------- |
| Year         | Vehicle manufacturing year        |
| Odometer     | Distance travelled by the vehicle |
| Manufacturer | Vehicle manufacturer or brand     |
| Fuel         | Vehicle fuel type                 |
| Transmission | Transmission category             |
| Condition    | General vehicle condition         |
| Cylinders    | Engine cylinder information       |
| Drive        | Vehicle drivetrain                |
| Type         | Vehicle body type                 |
| Size         | Vehicle size category             |
| Paint Color  | Vehicle exterior colour           |
| State        | Location of the vehicle listing   |

The final independent variables will be selected based on data quality, relevance and exploratory analysis.

### 5.3 Dataset Limitations

The dataset represents used car advertisements from the United States. Therefore, the predicted prices will reflect the characteristics of the dataset's market rather than the Kenyan used car market.

Additionally, advertised prices may differ from the final transaction prices agreed upon by buyers and sellers.

## 6. Project Methodology

The project will follow a structured machine learning workflow.

### 6.1 Data Collection

The Craigslist Cars and Trucks Dataset will be downloaded from Kaggle in CSV format and imported into Python using Pandas.

### 6.2 Data Understanding

Initial data inspection will involve:

- Examining dataset dimensions.
- Identifying column names and data types.
- Reviewing statistical summaries.
- Identifying missing values.
- Checking duplicate records.
- Investigating unusual values.

### 6.3 Data Cleaning and Preprocessing

The dataset will be prepared through:

- Handling missing values.
- Removing duplicate records where appropriate.
- Investigating invalid and unrealistic prices.
- Investigating unusual mileage values.
- Handling inconsistent categorical values.
- Converting variables into appropriate data types.
- Encoding categorical variables.
- Scaling numerical features where required.

### 6.4 Exploratory Data Analysis

Exploratory Data Analysis will be conducted using Pandas, Matplotlib and Seaborn.

The analysis will include:

- Distribution of used-car prices.
- Relationship between manufacturing year and price.
- Relationship between mileage and price.
- Price differences across manufacturers.
- Price distribution by fuel type.
- Price differences by vehicle condition and transmission.
- Correlation analysis of numerical variables.

### 6.5 Feature Engineering and Selection

Relevant features will be selected to improve model performance.

Potential engineered features will include:

- Vehicle age, calculated from manufacturing year.
- Log-transformed price where appropriate.
- Log-transformed mileage where appropriate.

Feature selection will be performed using exploratory analysis and model evaluation.

### 6.6 Model Development

The dataset will be divided into training and testing subsets.

The training data will be used to develop the regression models, while the testing data will be used to evaluate their performance on unseen observations.

The following algorithms will be implemented:

**1. Linear Regression**

Used as the baseline model to establish the initial relationship between vehicle characteristics and advertised prices.

**2. Polynomial Regression**

Used to investigate nonlinear relationships between selected numerical vehicle characteristics and prices.

**3. Ridge Regression**

Uses L2 regularisation to reduce overfitting and control large model coefficients.

**4. Lasso Regression**

Uses L1 regularisation to reduce the influence of less useful features and perform feature selection.

**5. Decision Tree Regression**

Used to identify nonlinear relationships and interactions between vehicle characteristics.

**6. Random Forest Regression**

Combines multiple decision trees to improve prediction performance and reduce the limitations of an individual decision tree.

### 6.7 Model Optimisation

Cross-validation will be used to assess model consistency across different training subsets.

Hyperparameter tuning will be conducted using GridSearchCV or RandomizedSearchCV to identify suitable model parameters.

Regularisation parameters for Ridge and Lasso Regression will also be investigated.

## 7. Model Evaluation Metrics

The regression models will be evaluated using the following metrics:

### 7.1 Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted vehicle prices.

### 7.2 Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted vehicle prices.

### 7.3 Root Mean Squared Error (RMSE)

Measures prediction error while giving greater weight to larger errors.

### 7.4 R-squared (R²)

Measures the proportion of variation in vehicle prices explained by the regression model.

The evaluation metrics will be used to compare model performance and identify the most suitable algorithm.

## 8. Tools and Technologies

The project will use the following tools:

| Tool                            | Purpose                         |
| ------------------------------- | ------------------------------- |
| Python                          | Programming language            |
| Jupyter Notebook / Google Colab | Development environment         |
| Pandas                          | Data manipulation               |
| NumPy                           | Numerical computation           |
| Matplotlib                      | Data visualisation              |
| Seaborn                         | Statistical visualisation       |
| Scikit-learn                    | Machine learning and evaluation |

## 9. Expected Outcomes

The project is expected to produce:

1. A cleaned and prepared used-car dataset.
2. An exploratory analysis of factors associated with used-car advertised prices.
3. A set of selected predictive features.
4. Six trained regression models.
5. A comparison of regression model performance.
6. An optimised regression model with evaluated predictive performance.
7. A Python notebook documenting the complete machine learning process.
8. Conclusions and recommendations based on the findings.

## 10. Project Scope

The project will focus exclusively on supervised machine learning regression techniques.

It will investigate the prediction of used-car advertised prices based on vehicle characteristics.

The project will not cover classification, clustering, image recognition or deep learning.

The models will be developed and evaluated using historical Craigslist vehicle listing data. The project will not claim to predict actual transaction prices or represent the entire global used-car market.

## 11. Conclusion

This project will demonstrate how supervised machine learning regression algorithms can be applied to a real world vehicle pricing problem.

Through data preprocessing, exploratory analysis, feature engineering, model development and evaluation, the project will investigate the factors associated with used car advertised prices and compare the predictive performance of different regression algorithms.

The findings are expected to provide an understanding of how regression techniques can support data-driven vehicle price estimation and identify an effective model for predicting used-car advertised prices.

##
