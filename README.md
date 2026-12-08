# Sales Prediction Using Multiple Linear Regression

## Overview

This project implements a Machine Learning model using Multiple Linear Regression to predict sales based on product quantity and discount.

The project uses the Sample Superstore dataset to analyze sales information, train a regression model, generate predictions, and evaluate model performance.

The main objective is to understand how multiple independent variables influence sales and apply regression techniques to predict sales values.

## Project Objectives

- Analyze and understand the Superstore dataset.
- Perform data inspection and check for missing values.
- Identify independent and dependent variables.
- Build a Multiple Linear Regression model.
- Predict sales using product quantity and discount.
- Compare actual sales with predicted sales.
- Evaluate model performance using regression metrics.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Dataset Description

**Dataset:** Sample Superstore

The dataset contains retail sales information, including customer details, product information, order details, quantity, discount, sales, and profit.

### Selected Features

| Variable | Description |
|---|---|
| Quantity | Number of products ordered |
| Discount | Discount applied to the product |
| Sales | Target variable to be predicted |

## Machine Learning Algorithm

### Multiple Linear Regression

Multiple Linear Regression is a supervised machine learning algorithm used to predict a dependent variable based on two or more independent variables.

In this project:

- Independent Variables (X): Quantity, Discount
- Dependent Variable (Y): Sales

The model learns the relationship between these variables and predicts sales values.

## Project Workflow

1. Import required Python libraries.
2. Load the Superstore dataset.
3. Explore dataset columns, data types, and statistical information.
4. Check for missing values.
5. Select independent and dependent variables.
6. Split the dataset into training and testing sets.
7. Create and train the Multiple Linear Regression model.
8. Extract model coefficients and intercept.
9. Generate sales predictions.
10. Compare actual and predicted sales.
11. Evaluate the model using MSE and R² Score.
12. Visualize actual vs predicted sales.

## Model Evaluation

The model is evaluated using the following metrics:

**1. Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted sales values. Lower values indicate smaller prediction errors.

**2. R-squared Score (R²)**

Measures how much of the variation in sales is explained by the regression model. A higher score generally indicates a better fit.

## Visualization

The project includes an Actual vs Predicted Sales scatter plot to visualize the relationship between actual sales values and model predictions.

## Project Structure

```text
Sales-Prediction-Using-Multi-Linear-Regression/
│
├── Sample-superstore.csv
├── multiLineararreg.ipynb
├── SLR.ipynb
├── demo.ipynb
├── app.py
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install pandas scikit-learn matplotlib jupyter
```

## How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open the project folder in Visual Studio Code.

3. Install the required dependencies.

4. Open `multiLineararreg.ipynb`.

5. Make sure the Superstore CSV dataset is available in the project folder.

6. Run the notebook cells sequentially.

## Future Enhancements

- Include additional relevant features to improve predictions.
- Experiment with different regression algorithms.
- Improve model performance through feature engineering.
- Develop an interactive sales prediction application using Streamlit.

## Author

**Varalakshmi K**

B.Sc. Computer Science with Artificial Intelligence

## License

This project is developed for educational and learning purposes.
