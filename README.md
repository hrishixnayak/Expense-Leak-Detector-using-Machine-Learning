💸 Expense Leak Detector using Machine Learning
📌 Overview

Tracking expenses is easy, but identifying unusual or unnecessary spending is not.
This project uses machine learning–based anomaly detection to automatically flag potential expense leaks from personal finance data.

Built as Day 19 of the 30 Days – 30 Machine Learning Projects challenge.

🎯 Problem Statement

People often overspend without realizing where and why.
This system learns normal spending behavior and detects expenses that significantly deviate from usual patterns.

🧠 Approach

Type: Unsupervised Machine Learning

Algorithm: Isolation Forest

Core Idea:
The model learns what normal expenses look like and flags rare or abnormal transactions as potential leaks.

🛠 Features Used

Expense amount

Expense category (encoded)

Day of the week

Weekend indicator

Additional category-wise statistical analysis is used to explain why an expense was flagged.

🚨 Output

Each expense is classified as:

✅ Normal expense

⚠️ Potential expense leak

For flagged expenses, the system provides a human-readable explanation, such as:

“This Food expense is 3.8× higher than your usual spending in this category.”

📊 Key Learnings

Anomaly Detection

Isolation Forest

Feature Engineering

Model Interpretability

Applying ML to real-world finance problems

🚀 Future Improvements

Streamlit web dashboard

Category-specific anomaly models

Personalized saving recommendations

Real expense data integration

🏷 Tech Stack

Python

Pandas, NumPy

Scikit-learn

📅 Project Context

This project is part of a 30 Days – 30 ML Projects self-learning challenge focused on building practical, real-world machine learning systems.
