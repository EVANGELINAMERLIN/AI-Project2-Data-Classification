# 🤖 AI Project 2 – Data Classification Using Decision Tree

## 📌 Project Overview

This project demonstrates a basic supervised machine learning workflow using a Decision Tree Classifier. The model is trained on an e-commerce order dataset to predict the order status based on customer and order-related features.

The project covers data preprocessing, feature engineering, model training, prediction, and evaluation.

---

## 🎯 Objectives

- Load and understand the dataset
- Preprocess the data
- Convert categorical data into numerical format
- Split the dataset into training and testing sets
- Train a Decision Tree Classification model
- Evaluate the model using performance metrics

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- OpenPyXL
- Joblib
- Jupyter Notebook

---

## 📂 Dataset

**Dataset:** Dataset for Data Analytics (1).xlsx

The dataset contains customer order information such as:

- Date
- Customer ID
- Product
- Quantity
- Unit Price
- Shipping Address
- Payment Method
- Items in Cart
- Coupon Code
- Referral Source
- Total Price
- Order Status (Target Variable)

---

## 📊 Machine Learning Workflow

1. Import required libraries
2. Load the dataset
3. Explore the dataset
4. Preprocess the data
5. Convert categorical features using Label Encoding
6. Extract Year, Month, and Day from the Date column
7. Split the dataset into training and testing sets
8. Train the Decision Tree Classifier
9. Make predictions
10. Evaluate the model using:
   - Accuracy Score
   - Confusion Matrix
   - Classification Report
11. Visualize feature importance
12. Save the trained model

---

## 📈 Results

The model was successfully trained using the Decision Tree algorithm and evaluated using standard machine learning metrics.

Performance was measured using:

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 📁 Project Structure

```
AI-Project2-Data-Classification/
│── classification_model.ipynb
│── Dataset for Data Analytics (1).xlsx
│── decision_tree_model.pkl
│── prediction_results.csv
│── requirements.txt
└── README.md
```

---

## 🚀 Future Improvements

- Compare Decision Tree with Random Forest
- Hyperparameter tuning
- Cross-validation
- Feature selection
- Deploy the model using Streamlit or Flask

-