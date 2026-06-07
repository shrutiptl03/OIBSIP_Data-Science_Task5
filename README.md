# Sales Prediction Using Machine Learning

##Project Overview
This project aims to predict product sales based on advertising expenditures across different marketing channels such as TV, Radio, and Newspaper. By analyzing historical advertising data, the machine learning model learns the relationship between marketing investments and sales performance, helping businesses make data-driven advertising decisions.

## Objective
The main objective of this project is to:
Analyze the impact of advertising on product sales.
Build a machine learning model to predict future sales.
Identify which advertising channels contribute most to sales growth.
Assist businesses in optimizing their marketing budgets.

## Dataset
The dataset contains advertising expenditure information for:
TV Advertising
Radio Advertising
Newspaper Advertising
Sales (Target Variable)

## Steps Performed
1. Data Collection
Loaded the Advertising dataset from Kaggle.
2. Data Preprocessing
Inspected dataset structure and data types.
Checked for missing values and duplicates.
Cleaned and prepared data for analysis.
3. Exploratory Data Analysis (EDA)
Visualized sales distribution.
Analyzed relationships between advertising channels and sales.
Generated a correlation heatmap to identify feature importance.
4. Feature Selection
Selected TV, Radio, and Newspaper advertising budgets as input features.
Selected Sales as the target variable.
5. Model Building
Split the dataset into training and testing sets.
Trained a Linear Regression model to learn the relationship between advertising spend and sales.
6. Model Evaluation
Evaluated model performance using:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
R² Score
7. Prediction
Used the trained model to predict sales for new advertising budgets.

## Tools and Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
KaggleHub
Machine Learning Algorithm
Linear Regression

## Outcome
The model successfully predicts product sales based on advertising expenditures. The results demonstrate that advertising investments, particularly TV and Radio campaigns, have a significant impact on sales performance. The trained model can help businesses estimate future sales and optimize marketing strategies for better revenue generation.

## Future Improvements
Implement advanced regression algorithms such as Random Forest Regressor and XGBoost.
Perform feature engineering for improved accuracy.
Deploy the model as a web application using Flask or Streamlit.
Incorporate additional business and market-related factors for more accurate predictions.
Conclusion

This project demonstrates the application of machine learning in sales forecasting. By leveraging historical advertising data, businesses can make informed marketing decisions, allocate budgets effectively, and improve overall sales performance.
