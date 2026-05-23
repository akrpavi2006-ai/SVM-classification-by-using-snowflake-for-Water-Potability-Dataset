This project predicts water potability using the SVM algorithm with data stored in Snowflake. It includes data preprocessing, feature scaling, model training, evaluation, and visualization using Python libraries like Pandas, Scikit-learn, Matplotlib, and Seaborn.

Overview:
The notebook performs the following tasks:
Connects to Snowflake database
Retrieves water potability dataset
Handles missing values
Splits data into training and testing sets
Applies feature scaling
Trains an SVM classification model
Evaluates model performance
Visualizes results using graphs and heatmaps

Machine Learning Workflow
Import dataset from Snowflake
Data preprocessing and null value handling
Feature scaling using StandardScaler
Train-test split
SVM model training
Model evaluation using:
Accuracy Score
Classification Report
Confusion Matrix
