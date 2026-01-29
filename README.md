# Student Dropout Prediction

## Project Overview
This project predicts the probability of student dropout using demographic, academic, and behavioral data. The goal is to identify high-risk students early to improve intervention strategies.

## Dataset
- Source: [Your source / Kaggle / internal]
- Number of rows: 649
- Number of features: 34
- Target: `Dropped_Out` (0 = No, 1 = Yes)

## Approach
1. Data Cleaning & Preprocessing
   - Handled missing values
   - Encoded categorical variables
   - Scaled numerical features
2. Exploratory Data Analysis (EDA)
   - Visualized attendance, grades, and support features
3. Model Building
   - Logistic Regression
   - Random Forest Classifier
   - Evaluated using classification report, confusion matrix, cross-validation
4. Feature Importance
   - Identified top factors influencing dropout

## Results
- Logistic Regression Accuracy: ~95%
- Random Forest Accuracy: ~96%
- Key Features: Absences, Grades, Family & School Support

## Usage
1. Clone this repo:
   ```bash
   git clone https://github.com/yourusername/Student-Dropout-Prediction.git
