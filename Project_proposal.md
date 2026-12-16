MACHINE LEARNING
PROJECT PROPOSAL
Customer Behaviour Analysis and
Sales Forecasting Using Machine Learning
Student: Martin Ragui
Course: Machine Learning Foundations
Institution: Zindua School
Project Area: Marketing, Sales and E-commerce
Dataset: UCI Online Retail II

2026
 
1. Introduction
Businesses collect large amounts of customer transaction data through their daily operations. This data contains valuable information about customer purchasing patterns, product preferences, spending behaviour and sales performance. However, understanding historical transactions alone may not be sufficient for businesses to make effective marketing and sales decisions. Machine learning provides techniques that can identify patterns, predict customer behaviour and estimate future business performance. This project will apply machine learning techniques to historical retail transaction data to analyse customer purchasing behaviour, identify customer segments, predict repeat purchases and forecast future sales revenue. The project will explore supervised and unsupervised learning techniques, including regression, classification, clustering and dimensionality reduction.
2. Problem Statement
Retail businesses face challenges in identifying valuable customers, understanding purchasing behaviour and predicting future sales. Without predictive analytical techniques, marketing and sales decisions may depend primarily on historical reports rather than reliable predictions. Businesses may struggle to identify customers who are likely to return, estimate future customer spending and understand changes in purchasing patterns. This project seeks to address these challenges by applying machine learning models to historical retail transaction data to generate insights that can support customer retention, marketing decisions and sales planning.
3. Research Questions
1.	What purchasing patterns and trends can be identified from historical retail transactions?
2.	Can customers be grouped into meaningful segments based on their purchasing behaviour?
3.	Can machine learning predict whether a customer is likely to make another purchase?
4.	Can historical customer information be used to predict future customer spending?
5.	Can machine learning techniques be used to forecast future sales revenue?
6.	Which machine learning algorithms provide the best predictive performance?
4. Project Objectives
4.1 General Objective
To develop and evaluate machine learning models that analyse customer purchasing behaviour, predict repeat purchases and forecast future sales revenue using historical retail transaction data.
4.2 Specific Objectives
7.	Collect, clean and preprocess historical retail transaction data.
8.	Conduct exploratory data analysis to identify customer purchasing patterns and sales trends.
9.	Apply feature engineering and feature scaling to prepare data for machine learning.
10.	Use unsupervised learning techniques to identify customer segments.
11.	Develop classification models to predict future customer purchasing behaviour.
12.	Develop regression models to estimate future customer spending.
13.	Apply machine learning techniques to forecast sales revenue.
14.	Evaluate and compare different machine learning algorithms.
15.	Apply cross-validation and hyperparameter tuning to optimise model performance.
16.	Develop data-driven recommendations to support marketing and sales decisions.
5. Dataset Description
The project will use the Online Retail II dataset obtained from the UCI Machine Learning Repository. The dataset contains historical transactions from a UK-based online retail business. It includes information about invoices, products, quantities purchased, transaction dates, prices, customers and countries.
Dataset URL: https://archive.ics.uci.edu/dataset/502/online+retail+ii
The main variables include:
•	Invoice Number
•	Stock Code
•	Product Description
•	Quantity
•	Invoice Date
•	Unit Price
•	Customer ID
•	Country
The dataset is suitable for analysing customer purchasing behaviour, customer segmentation, sales trends and predictive modelling.
6. Project Methodology
6.1 Data Collection and Understanding
•	Obtain the Online Retail II dataset.
•	Load the dataset into Python using Pandas.
•	Examine its structure, variables and data types.
•	Identify the business questions that the data can address.
6.2 Data Cleaning and Preprocessing
•	Identify and handle missing values.
•	Identify and remove duplicate records where appropriate.
•	Investigate cancelled transactions and returns.
•	Handle invalid quantities and prices.
•	Examine outliers.
•	Encode categorical variables.
•	Apply feature scaling where necessary.
6.3 Exploratory Data Analysis
Use statistical analysis and visualisations to investigate:
•	Overall sales performance.
•	Monthly and daily sales trends.
•	Product purchasing patterns.
•	Customer purchasing frequency.
•	Customer spending behaviour.
•	Revenue distribution across countries.
6.4 Feature Engineering
Create additional variables to improve model performance, including:
•	Total transaction revenue.
•	Customer recency.
•	Purchase frequency.
•	Monetary value.
•	Average order value.
•	Customer purchase intervals.
•	Product diversity.
•	Monthly and weekly sales totals.
6.5 Customer Segmentation
Apply unsupervised learning to group customers according to their purchasing behaviour. Techniques will include:
•	RFM analysis
•	K-Means clustering
•	Hierarchical clustering
•	Principal Component Analysis (PCA) for dimensionality reduction and visualisation
6.6 Classification Modelling
Develop classification models to predict whether a customer will make another purchase within a defined future period. Algorithms to be explored include:
•	Logistic Regression
•	Naive Bayes
•	K-Nearest Neighbours
•	Support Vector Machines
•	Decision Trees
•	Random Forests
•	Ensemble learning methods
6.7 Regression Modelling
Develop regression models to predict future customer spending. Algorithms will include:
•	Linear Regression
•	Multiple Linear Regression
•	Polynomial Regression
•	Ridge Regression
•	Lasso Regression
•	Decision Tree Regression
•	Random Forest Regression
6.8 Sales Forecasting
Aggregate historical transactions into daily or weekly sales data and develop models to estimate future revenue. The analysis will consider historical trends, time-based features and previous sales values.
6.9 Model Evaluation and Optimisation
Classification metrics:
•	Accuracy
•	Precision
•	Recall
•	F1-score
•	F2-score
•	Confusion Matrix
•	ROC-AUC
Regression metrics:
•	Mean Absolute Error (MAE)
•	Mean Squared Error (MSE)
•	Root Mean Squared Error (RMSE)
•	R-squared
Additional model development techniques will include:
•	Train-test splitting.
•	Cross-validation.
•	Learning curves.
•	Bias-variance analysis.
•	Gradient descent.
•	Cost function analysis.
•	Hyperparameter tuning.
•	Model comparison and selection.
Chronological data splitting will be used for future-purchase and sales prediction to reduce data leakage.
7. Tools and Technologies
Tool	Purpose
Python	Main programming language
Jupyter Notebook / VS Code	Development environment
Pandas	Data manipulation
NumPy	Numerical operations
Matplotlib	Data visualisation
Seaborn	Statistical visualisation
Scikit-learn	Machine learning and evaluation
Tableau / Power BI	Dashboard development
GitHub	Project documentation and version control
8. Expected Outcomes
17.	A cleaned and documented retail transaction dataset.
18.	Exploratory data analysis and visualisations.
19.	Customer segmentation results.
20.	A customer repeat-purchase classification model.
21.	A customer spending prediction model.
22.	A sales forecasting model.
23.	Model evaluation and comparison reports.
24.	Hyperparameter optimisation results.
25.	A marketing and sales analytics dashboard.
26.	A final project report containing findings and recommendations.
9. Project Significance
This project will demonstrate how machine learning can be applied to practical marketing and sales problems. The findings may help businesses understand customer purchasing behaviour, identify valuable customer groups, support customer retention strategies and improve sales planning. The project will also provide practical experience in data preparation, exploratory analysis, feature engineering, supervised learning, unsupervised learning, model validation and optimisation. From a professional development perspective, the project will demonstrate practical skills relevant to Marketing Analyst, Data Analyst and Business Analyst roles.
10. Project Limitations
The selected dataset contains historical transaction information but does not include advertising expenditure, marketing campaign exposure, customer demographics or campaign responses. Consequently, the project will focus on customer behaviour and transaction-based predictions. It will not claim to measure direct advertising effectiveness or campaign return on investment. The accuracy of the predictive models will also depend on the quality, completeness and historical coverage of the available data.
11. Conclusion
This project will apply the machine learning concepts covered in the Machine Learning Foundations course to a practical retail business problem. By combining customer segmentation, classification, regression and sales forecasting, the project will demonstrate how historical transaction data can be transformed into useful predictive insights. The final outcome will be an end-to-end machine learning project that connects technical machine learning skills with real-world marketing and sales applications.
