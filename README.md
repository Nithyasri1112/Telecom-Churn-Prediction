# 📱 Telecom Customer Churn & Monthly Revenue Prediction

## 📌 Project Overview

This project focuses on analyzing telecom customer data using Machine Learning techniques to predict customer churn and estimate monthly charges.

The project implements two Machine Learning models using the **Random Forest algorithm**:

- **Random Forest Classifier:** Predicts whether a customer is likely to leave the telecom service or continue using it.
- **Random Forest Regressor:** Predicts the monthly charges of customers based on their service details and other attributes.

The project helps understand customer behavior and provides insights into customer retention and revenue prediction.

## 🎯 Objectives

- Analyze telecom customer data.
- Identify customers who are likely to churn.
- Predict customer monthly charges.
- Understand customer behavior and service usage patterns.
- Apply classification and regression techniques.
- Evaluate the performance of Machine Learning models.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📊 Dataset Information

**Dataset:** Telecom Customer Churn Dataset

The dataset contains customer information and service-related details.

Important attributes include:

- CustomerID
- Gender
- SeniorCitizen
- Partner
- Dependents
- Tenure
- PhoneService
- InternetService
- Contract
- PaymentMethod
- MonthlyCharges
- TotalCharges
- Churn

The dataset is used to understand customer behavior and predict churn and monthly charges.

## 🤖 Machine Learning Algorithms

### 1. Random Forest Classifier

Used to predict customer churn.

The target variable is **Churn**, which contains two categories:

- Yes – Customer is likely to leave the service.
- No – Customer is likely to continue the service.

The Yes/No values are converted into numerical values (1/0) for model training.

The classifier uses multiple Decision Trees and combines their predictions to produce the final classification.

### 2. Random Forest Regressor

Used to predict customer monthly charges based on customer information and service-related features.

The model combines predictions from multiple Decision Trees to estimate a numerical monthly charge.

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the telecom customer dataset.
3. Understand the dataset using basic exploratory data analysis.
4. Check and handle missing values.
5. Perform data preprocessing.
6. Convert categorical variables into numerical values.
7. Separate input features (X) and target variables (y).
8. Split the data into training and testing sets.
9. Build the Random Forest Classifier.
10. Predict customer churn.
11. Evaluate the classification model using accuracy, classification report and confusion matrix.
12. Visualize the Decision Tree from the Random Forest model.
13. Build the Random Forest Regressor.
14. Predict customer monthly charges.
15. Evaluate regression performance using Mean Squared Error (MSE).

## 📈 Model Evaluation

### Classification – Random Forest Classifier

- Accuracy Score
- Classification Report
- Confusion Matrix
- Decision Tree Visualization

### Regression – Random Forest Regressor

- Mean Squared Error (MSE)
- Predicted Monthly Charges

## 💡 Key Learnings

- Understanding customer churn analysis.
- Difference between classification and regression.
- Implementation of Random Forest algorithms.
- Understanding ensemble learning and bagging.
- Data preprocessing and categorical encoding.
- Model evaluation using classification and regression metrics.
- Visualizing individual Decision Trees within a Random Forest.
  
## 👩‍💻 Author

**NITHYASRI P**

Machine Learning | Python | Data Analytics
```
