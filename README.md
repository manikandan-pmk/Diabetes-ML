# 🩺 Diabetes Prediction using Machine Learning  

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)

---

## 📌 Overview  
This project predicts whether a patient has **diabetes** based on medical attributes using machine learning.

It includes:
- Data analysis (EDA)
- Data preprocessing pipeline
- Handling imbalanced data
- Model training & evaluation

---

## 📂 Dataset  
- File: `diabetes.csv`  
- Target: **Outcome**
  - `0` → Non-diabetic  
  - `1` → Diabetic  

---

## 🔍 Exploratory Data Analysis  

✔ Checked missing values  
✔ Replaced invalid `0` values with `NaN`  
✔ Analyzed feature distributions  
✔ Correlation heatmap  

---

## ⚙️ Preprocessing Pipeline  

- Missing value handling → **Median Imputation**  
- Feature scaling → **StandardScaler**  
- Implemented using **Pipeline + ColumnTransformer**

```python
num_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

preprocessing = ColumnTransformer([
    ("num", num_pipeline, X.columns)
])
```

---

## 🔀 Train-Test Split  

- 80% Training  
- 20% Testing  
- `random_state=42`

---

## 🤖 Models Used  

### 🔹 Logistic Regression
- `class_weight="balanced"`
- `max_iter=1000`

### 🔹 Random Forest
- `n_estimators=200`
- Handles non-linearity better

---

## 📊 Evaluation Metrics  

- Accuracy  
- Confusion Matrix  
- Precision / Recall / F1-score  

---

## 📉 Sample Results  

| Metric        | Value |
|--------------|------|
| Accuracy      | ~70% |
| Recall (Class 1) | ~71% |
| F1-score      | ~0.63 |

---

## ⚠️ Key Insights  

- Dataset is **imbalanced**  
- Accuracy alone is misleading  
- Recall is critical (medical use-case)  
- Model misses some diabetic cases → needs improvement  

---

## 🚀 Improvements Done  

✔ Used `class_weight="balanced"`  
✔ Tried Random Forest  
✔ Evaluated using proper metrics  

---

## 🔮 Future Improvements  

- Apply **SMOTE (oversampling)**  
- Hyperparameter tuning  
- ROC-AUC optimization  
- Deploy using Flask / FastAPI  
- Build frontend UI  

---

## 🛠️ Tech Stack  

- Python  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  
- Scikit-learn  

---

## ▶️ How to Run  

```bash
git clone https://github.com/your-username/diabetes-prediction.git
cd diabetes-prediction
pip install -r requirements.txt
jupyter notebook
```

---

## 📁 Project Structure  

```
ML_Project/
│── diabetes.csv
│── project.ipynb
│── main.py
│── requirements.txt
│── README.md
```

---

## 🤝 Contributing  

Contributions are welcome!  
Feel free to fork and submit a PR.

---

## 📜 License  

This project is licensed under the MIT License.

---

## 👨‍💻 Author  

**ManiKandan**
