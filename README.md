# lab7
# Logistic Regression Assignment

## Overview
This project uses Logistic Regression to predict whether a user clicks on an ad based on the dataset `advertising.csv`.

## Steps

1. **Import Libraries**  
   Load pandas, numpy, matplotlib, seaborn, and sklearn.

2. **Load Data**  
   Read the dataset using `pd.read_csv()`.

3. **Explore Data**  
   Use `head()`, `info()`, and `describe()` to understand the data.

4. **Visualization**  
   Create plots (histogram, jointplot, pairplot) to see patterns.

5. **Prepare Data**  
   - Features (X): Time on site, Age, Income, Internet usage, Gender  
   - Target (y): Clicked on Ad

6. **Train/Test Split**  
   Split data into training and testing sets.

7. **Train Model**  
   Train Logistic Regression using `fit()`.

8. **Predict & Evaluate**  
   - Predict using `predict()`  
   - Evaluate using confusion matrix, classification report, and accuracy

## Result
Accuracy ≈ **97%**

## Tools
Python, Pandas, Seaborn, Scikit-learn
