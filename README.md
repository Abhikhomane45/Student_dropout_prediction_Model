# 🎓 Student Dropout Prediction using Logistic Regression

## 📘 Project Overview  
This project focuses on predicting whether a student will **drop out** or **continue/graduate** based on various academic, demographic, and socioeconomic factors.  
The model uses **Logistic Regression**, a simple yet effective predictive algorithm, to classify students and estimate dropout probability.

---

## 🎯 Objective  
- Predict the likelihood of a student dropping out.  
- Help institutions identify at-risk students early.  
- Provide a simple prediction system for new student data.

---

## 🧩 Dataset Details  
The dataset includes various student-related features such as:  
- Academic performance (grades, evaluations)  
- Attendance type (day/evening)  
- Family and parental background  
- Economic indicators (unemployment, inflation, GDP)  
- **Target column** →  
  - `Dropout` = 1  
  - `Graduate / Enrolled` = 0  

---

## ⚙️ Methodology  
1. **Data Preprocessing:**  
   - Handled missing values.  
   - Encoded categorical columns using Label Encoding.  
   - Replaced text labels in the target column with numeric values.  

2. **Model Development:**  
   - Used **Logistic Regression** for classification.  
   - Split data into 80% training and 20% testing sets.  

3. **Evaluation:**  
   - Checked **Accuracy**, **Confusion Matrix**, and **Classification Report**.  
   - Visualized confusion matrix using **Seaborn Heatmap**.  

4. **Prediction:**  
   - Allowed prediction for any new student entry based on trained model.

---

## 🧠 Algorithm Used  
**Logistic Regression**  
- Type: Predictive / Classification algorithm  
- Output: 0 → Continue, 1 → Dropout  
- Predicts dropout probability for each student

---

## 📊 Results  
- Achieved good prediction accuracy (depends on dataset).  
- Model correctly identifies dropout-prone students.  
- Confusion matrix shows clear distinction between classes.  

---

## 🧰 Tools & Libraries  
- **Language:** Python  
- **Libraries:** pandas, numpy, seaborn, matplotlib, scikit-learn  
- **IDE:** Jupyter Notebook / Google Colab  

---

## 🚀 Future Scope  
- Try Decision Tree or Random Forest for improved accuracy.  
- Add feature importance visualization.  
- Deploy model using Flask or Streamlit for live predictions.

---

## 👨‍💻 Project By  
**Abhijeet Khomane**  
B.Tech Student | Data Science Enthusiast  
