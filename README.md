# Salary_Pred
This project uses machine learning algorithms to predict salaries based on various factors such as years of experience, education level, and job position. It includes data preprocessing, model training, and performance evaluation.


💰 Salary Prediction using Machine Learning
📌 Project Overview

This project aims to predict employee salaries based on various factors such as company name, job title, location, and employment status using multiple machine learning regression models.

The project includes data preprocessing, feature encoding, model training, evaluation, and comparison of different regression algorithms.

📊 Dataset
Dataset contains salary-related information
Features include:
Company Name
Job Title
Location
Employment Status
Job Roles
Ratings
Target Variable:
Salary
⚙️ Data Preprocessing
Handled missing values:
Categorical columns → filled with mode
Numerical columns → filled with mean
Converted categorical data using Label Encoding
Split dataset into:
Training set (80%)
Testing set (20%)
🤖 Machine Learning Models Used

The following regression models were implemented and compared:

Linear Regression
Support Vector Regression (SVR)
K-Nearest Neighbors (KNN)
Decision Tree Regression
Random Forest Regression
📈 Evaluation Metrics

Models were evaluated using:

Mean Absolute Error (MAE)
Mean Squared Error (MSE)
Root Mean Squared Error (RMSE)
R² Score
📊 Model Comparison

A comparison of all models was performed to identify the best-performing algorithm based on evaluation metrics.

💾 Model Saving

The best model (Linear Regression) was saved using:

linear_regression_model.pkl
🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
🚀 How to Run the Project

Clone the repository:

git clone <your-repo-link>

Install dependencies:

pip install pandas numpy scikit-learn matplotlib seaborn

Run the script:

python modelbuildingmicrosoft.py
📌 Results
Multiple models were tested and compared
Performance was evaluated using standard regression metrics
The model can predict salary based on input features with good accuracy
🔮 Future Improvements
Use advanced models like XGBoost or LightGBM
Perform hyperparameter tuning
Deploy the model using Flask or Streamlit
Improve feature engineering
👨‍💻 Author

Harshal Hivarkar

GitHub: (https://github.com/HarshalHivarkar033)
LinkedIn: (https://www.linkedin.com/in/harshal-hivarkar-266999269/)
