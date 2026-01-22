# AI & ML Internship - Task 5
## Risk-Aware Train–Test Split & Model Evaluation
### Submitted By: Pranav S P

---

##  Project Overview

This project demonstrates a **risk-aware machine learning evaluation pipeline** using the Heart Disease dataset.

Instead of focusing only on accuracy, this project emphasizes **recall and error analysis**, which is critical in medical decision-making systems.

---

##  Problem Context

- Each row represents a patient
- Predicting heart disease is a **high-risk classification problem**
- Missing a sick patient is more dangerous than raising a false alarm

Therefore, the evaluation prioritizes **recall over accuracy**.

---

##  Project Structure

```
AI_ML_Task5/
│
├── data/
│   └── heart.csv
│
├── notebooks/
│   └── task5_risk_aware_model.ipynb
│
├── outputs/
│   ├── artifacts/
│   │   ├── dataset_head.txt
│   │   ├── feature_target_shapes.txt
│   │   ├── train_test_split_summary.txt
│   │   ├── model_training_info.txt
│   │   ├── prediction_sample.txt
│   │   ├── metrics_summary.txt
│   │   ├── confusion_matrix_summary.txt
│   │   └── evaluation_results.json
│   │
│   └── visualizations/
│       └── confusion_matrix.png
│
├── reports/
│   └── task5_risk_aware_evaluation.md
│
└── README.md
```
---

##  Methodology

### 1️. Dataset Verification
- Dataset loaded and verified
- Dataset snapshot saved for reproducibility

### 2️. Feature–Target Separation
- Features (`X`) and target (`y`) separated
- Shapes documented as artifacts

### 3️. Train–Test Split
- 80% training, 20% testing
- **Stratified split** used to preserve class balance

### 4️. Model Training
- Logistic Regression used as a baseline model
- Chosen for interpretability and suitability for binary classification

### 5️. Model Evaluation
- Metrics calculated:
  - Accuracy
  - Precision
  - Recall
- Confusion matrix generated for error analysis
- All outputs saved automatically

---

##  Key Insights

- Accuracy alone is insufficient for medical datasets
- Recall is the most critical metric to reduce false negatives
- Confusion matrix reveals dangerous prediction errors
- Risk-aware evaluation leads to more responsible ML systems

---

##  Tech Stack Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Git & GitHub

---

##  Learning Outcomes

Through this task, I learned how to:
- Perform correct train–test splitting
- Train an interpretable ML model
- Evaluate models using multiple metrics
- Analyze model errors using confusion matrix
- Apply domain-aware evaluation strategies
- Document ML experiments professionally

---

##  Final Outcome

- A fully documented ML evaluation pipeline
- Automated artifact and visualization saving
- Risk-aware interpretation of results
- Interview-ready and resume-ready project
