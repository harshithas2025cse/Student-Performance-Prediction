# Student Academic Performance Prediction Using Machine Learning

## Project Overview
This project uses supervised machine learning to predict student academic outcomes based on academic, social and personal information.

A Decision Tree Classifier is used to classify students into two categories: Pass and Fail.

## Dataset
- Source: UCI Machine Learning Repository
- Dataset: Student Performance (Mathematics)
- Total Records: 395
- Original Features: 33
- Target Variable: Result (Pass/Fail)

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Dataset collection and loading
2. Data exploration and analysis
3. Data preprocessing
4. Feature encoding using One-Hot Encoding
5. Creation of Pass/Fail target variable
6. Training and testing using an 80:20 split
7. Decision Tree model training
8. Model evaluation and visualization
9. Saving the trained model

## Machine Learning Algorithm
**Decision Tree Classifier**

The model was trained using 80% of the dataset and evaluated using the remaining 20%.

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 86.08% |

Additional evaluation was performed using precision, recall, F1-score and a confusion matrix.

## Visualizations
- Student Pass vs Fail Distribution
- Decision Tree Confusion Matrix
- Feature Importance

## Project Outcome
The project demonstrates how supervised machine learning can be used to predict student academic outcomes using historical student data.

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `Student_Performance_Prediction.ipynb` in Jupyter Notebook.
4. Ensure `student-mat.csv` is in the project directory.
5. Run the notebook cells sequentially.

## Author
Machine Learning Project – Predictive Modeling Using Machine Learning
