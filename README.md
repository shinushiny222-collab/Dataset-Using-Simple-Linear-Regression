# Simple Linear Regression Using Sample Dataset

## Project Overview

This project demonstrates the implementation of Simple Linear Regression (SLR) using Python and Machine Learning techniques. The Sample Superstore dataset is used to understand the relationship between Quantity and Sales.

The main objective is to analyze the dataset, identify independent and dependent variables, and prepare the data for building a Simple Linear Regression model.

## Dataset Description

**Dataset Name:** Sample - Superstore.csv

The dataset contains 9,994 records and 21 columns related to sales transactions.

### Important Attributes

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer Name
- Segment
- Country
- City
- State
- Region
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- Machine Learning

## Project Workflow

### 1. Import Libraries

Import the Pandas library for data manipulation and analysis.

### 2. Load Dataset

Load the Sample Superstore CSV file into a Pandas DataFrame using `read_csv()`.

### 3. Data Exploration

Explore the dataset using the following functions:

- `head()` – Displays the first five records.
- `describe()` – Displays statistical information.
- `shape` – Displays the number of rows and columns.
- `dtypes` – Displays column data types.
- `info()` – Provides dataset information.
- `isnull().sum()` – Checks missing values.

### 4. Identify Variables

The following variables are selected for Simple Linear Regression:

- **Independent Variable (X):** Quantity
- **Dependent Variable (Y):** Sales

Quantity is used to predict Sales.

### 5. Split the Dataset

The dataset is divided into training and testing data using the `train_test_split()` function.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

## Machine Learning Algorithm

**Simple Linear Regression**

Simple Linear Regression is a supervised machine learning algorithm used to identify the relationship between one independent variable and one dependent variable.

The mathematical equation is:

Y = mX + C

Where:

- Y = Dependent Variable (Sales)
- X = Independent Variable (Quantity)
- m = Slope
- C = Intercept

## Project Objectives

- Understand the Sample Superstore dataset.
- Perform basic data exploration.
- Identify independent and dependent variables.
- Understand Simple Linear Regression.
- Split the dataset into training and testing sets.
- Prepare data for machine learning model development.

## Conclusion

This project demonstrates the basic steps involved in preparing a dataset for Simple Linear Regression using Python. The relationship between Quantity and Sales is selected for analysis. Data exploration and train-test splitting are performed to prepare the dataset for machine learning.
