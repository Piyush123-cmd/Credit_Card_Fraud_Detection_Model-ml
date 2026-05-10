# Credit_Card_Fraud_Detection_Model-ml
This is a Credit Card Fraud Detection Machine Learning model. It has very good accuracy and also has trained with multiple Algorithms and models. This model will help you from getting scam and will keep the transaction process safe.

# Credit Card Fraud Detection Model 💳🔍

A Machine Learning project that detects fraudulent credit card transactions using classification algorithms and preprocessing techniques.

This project focuses on:

* Data preprocessing
* Feature scaling
* One Hot Encoding
* Handling imbalanced datasets
* Model training & evaluation
* Fraud prediction

---

# 📌 Project Overview

Credit card fraud detection is an important real-world Machine Learning problem where the goal is to identify whether a transaction is fraudulent or legitimate.

In this project:

* Categorical data was encoded using One Hot Encoding
* Numerical features were scaled using StandardScaler
* Class imbalance was handled using Random Under Sampling
* Multiple ML models were trained and compared

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn

---

# 📂 Dataset Features

The dataset contains transaction-related information such as:

* Transaction Amount
* Transaction Hour
* Merchant Category
* Foreign Transaction
* Location Mismatch
* Device Trust Score
* Velocity Last 24h
* Cardholder Age
* Fraud Label (`is_fraud`)

---

# ⚙️ Preprocessing Steps

## ✅ Feature Scaling

Used `StandardScaler` on:

* amount
* transaction_hour
* device_trust_score

---

## ✅ One Hot Encoding

Encoded:

* merchant_category

using:

```python
OneHotEncoder()
```

---

## ✅ Handling Imbalanced Data

The dataset was highly imbalanced:

```python
0 -> 9849
1 -> 151
```

Used:

```python
RandomUnderSampler()
```

After resampling:

```python
0 -> 151
1 -> 151
```

---

# 🤖 Models Used

## Logistic Regression

```python
LogisticRegression()
```

## Naive Bayes Models

* GaussianNB
* MultinomialNB
* BernoulliNB

---

# 📊 Evaluation Metrics

The models were evaluated using:

* Accuracy Score
* Precision Score
* Recall Score
* F1 Score
* Confusion Matrix

---

# 🚀 Results

## Logistic Regression Performance

| Metric          | Score  |
| --------------- | ------ |
| Accuracy        | 95.08% |
| Recall Score    | 100%   |
| Precision Score | High   |
| F1 Score        | High   |

---

# 📈 Confusion Matrix

A heatmap visualization was created using Seaborn to analyze prediction performance.

---

# 🔮 Custom Prediction

The model can predict whether a custom transaction is:

* Fraudulent (1)
* Legitimate (0)

Example:

```python
lr.predict([[5, 30.53, 15, 0, 0, 79, 0, 44, 0.0, 0.0, 1.0, 0.0, 0.0]])
```

---

# 📚 Key Learnings

Through this project, I learned:

* Feature Scaling
* One Hot Encoding
* Handling Imbalanced Data
* Model Evaluation Metrics
* Confusion Matrix Analysis
* Comparing Multiple ML Models
* Real-world Fraud Detection Workflow

---

# 📌 Future Improvements

* Try SMOTE instead of Random Under Sampling
* Hyperparameter tuning
* Deploy model using Flask/Streamlit
* Use advanced algorithms like Random Forest & XGBoost

---

# 👨‍💻 Author
Piyush Patil
Made with ❤️ while learning Machine Learning and solving real-world problems.
