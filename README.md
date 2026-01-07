# WIDS
Project Summary: Decode the Vision

Assignment 1: Python Fundamentals & Matrix Operations

1.Objective: To build a strong foundation in Python programming with a focus on data type handling, input validation, and manual matrix manipulation without relying on high-level linear algebra libraries.
Key Tasks & Implementation:
- Robust Input Handling:
  Implemented loops to continuously request user input until a valid floating-point number (double) is provided.
  Used try-except blocks to handle value errors gracefully.
- Array Management:
  Dynamic creation of arrays based on user-defined sizes ($n$).
  Manual population of arrays via iterative user input.
- Matrix Operations (2D Arrays):
  1.Transpose: Implemented logic to swap rows and columns ($A_{ij} \rightarrow A^T_{ji}$) for an $n \times n$ matrix.
  2.Aggregation: Constructed a $2 \times n$ summary matrix where:
                 Row 0 contains the sum of elements for every row.
                 Row 1 contains the sum of elements for every column.
Resources & Concepts Used:
Language: Python 3.13
Core Concepts: Exception Handling, Nested Loops, 2D List Comprehension.


Assignment 2: Logistic Regression from Scratch
1.Objective:
To implement a machine learning model capable of predicting the 10-year risk of Coronary Heart Disease (CHD). The core requirement was to build the mathematical engine (Gradient Descent) manually without using high-level ML frameworks like Scikit-Learn or data manipulation tools like Pandas.
- Dataset:
  File: framingham.csv
  Source: Framingham Heart Study (Kaggle)
  Target Variable: TenYearCHD (Binary: 0 or 1)
  Features: Health metrics including Age, BMI, Heart Rate, Glucose, etc.
- Key Implementation Details:
1. Data Pipeline (load_data):
   Used the csv library to parse the raw text file.
   Manual cleaning of data to handle missing values (skipping incomplete rows).
   Normalization: Implemented Z-score standardization ($\frac{x - \mu}{\sigma}$) to ensure Gradient Descent converges efficiently.
2. Mathematical Engine:
   Hypothesis: Implemented the Sigmoid function $h_\theta(x) = \frac{1}{1 + e^{-z}}$ to map predictions to probabilities between 0 and 1.
   Cost Function: Used Log Loss (Binary Cross-Entropy) to quantify error.
   Optimization: Implemented Gradient Descent to iteratively update weights (theta) and minimize the cost.
- Resources & Concepts Used:
  Libraries: numpy (for vectorization), csv (for file I/O).
  Math Concepts: Partial Derivatives, Matrix Multiplication, Sigmoid Activation, Convex Optimization.

Repository Structure
Assignment1.ipynb: Contains the Python logic for input validation and matrix transposition.
Assignment2.ipynb: Contains the load_data, train, and predict functions for the Logistic Regression model.
framingham.csv: The dataset used for training and testing the model in Assignment 2.

