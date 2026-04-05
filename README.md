# Height to Weight Prediction using Linear Regression

## Overview
This project uses a Linear Regression model to predict a person's weight based on their height.

## Dataset
- Dataset: SOCR Height-Weight dataset
- Features:
  - Height (inches)
  - Weight (pounds)

## Steps Performed
1. Loaded dataset using pandas
2. Split data into training and testing sets
3. Trained Linear Regression model
4. Evaluated using:
   - Mean Squared Error (MSE)
   - R² Score
5. Predicted weight for a new height input

## Example Prediction
Input: Height = 65 inches  
Output: Predicted Weight ≈ (based on model)

## How to Run
1. Install dependencies:
   pip install -r requirements.txt

2. Run the notebook:
   Open in Jupyter Notebook / VS Code

## Model Used
- Linear Regression (scikit-learn)