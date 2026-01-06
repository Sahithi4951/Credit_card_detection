💳 ## Credit Card Fraud Detection using Machine Learning

This project detects fraudulent credit card transactions using a Random Forest Classifier.
Because fraud cases are extremely rare, the project focuses on precision, recall, and F1-score rather than accuracy alone.

---

📌 ## Dataset

Source: Credit Card Fraud Dataset (Kaggle)

Total Transactions: ~284,000

Fraud Cases: ~0.17% (highly imbalanced)

Columns:

Time

V1 to V28 → anonymized features (PCA transformed)

Amount

Class

0 → Legit transaction

1 → Fraud transaction

---

⚙️ ## Workflow

Load the dataset

Separate features (X) and target (y)

Split data into training and testing sets

Scale features using StandardScaler

Train a Random Forest Classifier

Evaluate using proper classification metrics

---

🧠 ## Model Used

Random Forest Classifier

Captures complex, non-linear patterns

Performs well on imbalanced datasets

📊 Model Output
✅ Accuracy
0.9995611109160493

🔢 Confusion Matrix
[[56862     2]
 [   23    75]]


True Negatives (Legit correctly classified): 56862

False Positives (Legit → Fraud): 2

False Negatives (Fraud missed): 23

True Positives (Fraud correctly detected): 75

📋 Classification Report
              precision    recall  f1-score   support

           0       1.00      1.00      1.00     56864
           1       0.97      0.77      0.86        98

    accuracy                           1.00     56962
   macro avg       0.99      0.88      0.93     56962
weighted avg       1.00      1.00      1.00     56962

---

🧠 ## Why Accuracy Is Not Enough

Fraud transactions are extremely rare, so a model can achieve very high accuracy by predicting everything as legitimate.

That’s why this project emphasizes:

Precision → How many predicted frauds were actually fraud

Recall → How many real frauds were detected

F1-score → Balance between precision and recall

---

🛠️ ## Libraries Used

pandas

numpy

scikit-learn

---

👩‍💻 ## Author

Sahithi Bashetty
bashettysahithi@gmail.com