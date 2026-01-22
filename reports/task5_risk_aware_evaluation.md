# Task 5 — Risk-Aware Train–Test Split & Model Evaluation
## AI & ML Internship
### By: Pranav S P

---

## 1. Objective

The objective of this task is to train and evaluate a machine learning model for heart disease prediction using a **risk-aware evaluation approach**.

Since this is a medical dataset, the focus is not only on accuracy, but on understanding the **type and severity of prediction errors**, especially false negatives.

---

## 2. Dataset Description

- Dataset: Heart Disease Dataset
- Each row represents one patient
- Target Variable: `target`
  - 1 → Heart disease present
  - 0 → No heart disease

---

## 3. Methodology

### 3.1 Feature–Target Separation
- Input features were separated from the target variable.
- Shapes were documented to ensure correctness before training.

### 3.2 Train–Test Split
- Data was split into:
  - 80% training set
  - 20% testing set
- **Stratified splitting** was used to preserve class distribution.

### 3.3 Model Selection
- Logistic Regression was chosen as a baseline model because:
  - It is interpretable
  - It is suitable for binary classification
  - It is commonly used in medical ML tasks

---

## 4. Model Evaluation

The model was evaluated using the following metrics:

- **Accuracy** — Overall correctness
- **Precision** — Controls false alarms
- **Recall** — Measures ability to detect sick patients

### Risk Consideration:
In medical applications, **recall is prioritized over accuracy**, because failing to detect a heart disease patient (false negative) can be life-threatening.

---

## 5. Confusion Matrix Analysis

The confusion matrix was used to analyze prediction errors:

- True Positives: Correctly detected sick patients
- True Negatives: Correctly detected healthy patients
- False Positives: Healthy patients predicted as sick
- False Negatives: Sick patients predicted as healthy (**most critical error**)

The confusion matrix visualization was saved as an artifact for transparency.

---

## 6. Final Outcome

- The model was trained successfully.
- Evaluation metrics were calculated and documented.
- All outputs were saved as reproducible artifacts.
- The project demonstrates **responsible ML evaluation** with domain awareness.

---

## 7. Conclusion

This task highlights the importance of evaluating machine learning models beyond accuracy, especially in high-risk domains such as healthcare.

By prioritizing recall and analyzing error types, the model evaluation aligns better with real-world medical decision-making.
