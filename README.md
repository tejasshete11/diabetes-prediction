# diabetes-prediction

* Project Overview

This project aims to predict whether a person is diabetic or not using various health-related attributes such as age, gender, hypertension, heart disease, BMI, HbA1c level, blood glucose level, and smoking history.

We use Machine Learning models to analyze the dataset and predict diabetes risk, which can help in early detection and preventive healthcare.


* Dataset
Structure of the Dataset
Number of records: 100000
Number of columns: 9

The dataset used in this project contains the following features :-

Feature	Description :-

gender :- Gender of the patient (Male/Female)
age :-	Age of the patient
hypertension :-	0 = No Hypertension, 1 = Hypertension
heart_disease :- 0 = No Heart Disease, 1 = Heart Disease
smoking_history	:- Smoking status (never, former, current, No Info)
bmi :-	Body Mass Index
HbA1c_level	:- Average blood sugar over last 3 months
blood_glucose_level :-	Current blood glucose level
diabetes :- (Target)	0 = Not Diabetic, 1 = Diabetic


* Project Workflow

1. Data Preprocessing

Handling missing values

Encoding categorical variables (e.g., gender, smoking history)

Feature scaling (Standardization/Normalization)



2. Exploratory Data Analysis (EDA)

Statistical summaries

Correlation analysis

Data visualization (histograms, boxplots, heatmaps)


3. Model Building

Logistic Regression


4. Model Evaluation

Accuracy

Precision, Recall, F1-score

Confusion Matrix

ROC-AUC Curve


5. Results & Insights

Best performing model and metrics

Important features influencing diabetes prediction


* Technologies Used

Python (NumPy, Pandas, Matplotlib, Seaborn)

Scikit-learn (ML models & evaluation)

Jupyter Notebook 
