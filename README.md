# Customer Churn Prediction using Artificial Neural Network (ANN)

## Overview

Customer churn prediction helps businesses identify customers who are likely to stop using their service.
In this project, I built a **Customer Churn Prediction model using Artificial Neural Networks (ANN)** to classify whether a customer will **churn or stay**.

This type of prediction helps companies **reduce customer loss and improve retention strategies**.

---

## Project Objective

1. Predict whether a customer will **churn (leave the service)** or **stay**.
2. Use **Artificial Neural Networks (ANN)** for binary classification.
3. Analyze telecom customer behavior using usage and service data.

---

## Dataset Features

The dataset includes the following features:

* **Churn** → Target variable (1 = customer leaves, 0 = customer stays)
* **AccountWeeks** → Number of weeks the customer has had the account
* **ContractRenewal** → Whether the customer renewed the contract
* **DataPlan** → Whether the customer has a data plan
* **DataUsage** → Amount of data used
* **CustServCalls** → Number of customer service calls
* **DayMins** → Total daytime call minutes
* **DayCalls** → Number of daytime calls
* **MonthlyCharge** → Monthly bill amount
* **OverageFee** → Extra charges for exceeding usage limits

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow / Keras
* Matplotlib
* Seaborn

---

## Model Used

The model is built using **Artificial Neural Networks (ANN)**.

### ANN Architecture

1. Input Layer
2. Hidden Layer (ReLU activation)
3. Hidden Layer (ReLU activation)
4. Output Layer (Sigmoid activation)

Sigmoid activation is used because this is a **binary classification problem**.

---

## Model Performance

Training Results:

* **Accuracy:** 0.9188
* **Loss:** 0.2119

Validation Results:

* **Validation Accuracy:** 0.9053
* **Validation Loss:** 0.2630

The model achieved **over 90% accuracy**, showing strong performance on unseen data.

---

## Project Workflow

1. Data preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature selection
4. Train-test split
5. ANN model building
6. Model training
7. Model evaluation

---

## Results

The ANN model successfully predicts **customer churn with high accuracy**, helping businesses identify customers who may leave the service.

---

## Future Improvements

* Hyperparameter tuning
* Add Dropout layers to reduce overfitting
* Compare with other ML models (Random Forest, XGBoost)
* Deploy the model using **Streamlit**

---

## Author

**Vishal Singh**

Aspiring Data Analyst / AI Engineer

LinkedIn:
https://www.linkedin.com/in/vishal-singh-here/

GitHub:
https://github.com/VishalIndevp
