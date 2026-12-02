Diabetes 130-US Hospitals – Machine Learning Project

Team Members
1. Mayar Mohamed Gamal
2. Mai Ahmed Mogahed
3. Nourhan Abdelkarim Shaban

  
1. Project Overview
This project applies Machine Learning techniques to the Diabetes 130-US Hospitals dataset to analyze patient records and discover useful patterns.
The project includes three Machine Learning tasks:
Regression
Classification
Clustering
2. Dataset Information
Dataset: Diabetes 130-US Hospitals
Number of Records: 101,766
Number of Features: 50
Domain: Healthcare
3. Project Objectives
Explore and understand the dataset.
Identify missing and inconsistent values.
Detect outliers using the IQR method.
Check duplicate records.
Perform data preprocessing.
Build and evaluate Machine Learning models.
4. Machine Learning Tasks
A. Regression
Target Variable: time_in_hospital
Predict the length of a patient’s hospital stay.
B. Classification
Target Variable: readmitted
Predict the patient’s readmission status.
Classes: NO, >30, <30.
C. Clustering
Group patients based on similarities in their records.
Discover patterns in the patient data.
5. Data Preprocessing
The preprocessing stage includes:
Handling missing values.
Handling unknown and inconsistent values.
Detecting outliers.
Checking duplicate records.
Encoding categorical variables.
Feature scaling where needed.
6. Evaluation Metrics
Regression:
MAE
MSE
RMSE
R² Score
Classification:
Accuracy
Precision
Recall
F1-score
Confusion Matrix
Clustering:
Silhouette Score
7. Project Structure
ML-Capstone-Project/
│
├── data/
├── notebooks/
│   └── diabetes_project.ipynb
├── results/
├── README.md
└── project_report.pdf
8. Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Google Colab
9. How to Run
Open the notebook from the notebooks/ folder.
Open it using Google Colab.
Make sure the dataset is available.
Run all cells in order.
10. Conclusion
This project demonstrates the use of Regression, Classification, and Clustering techniques on healthcare data to analyze patient records and extract meaningful insights.
