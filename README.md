# 🩺 Diabetes Prediction Web App

A **Streamlit web app** to predict whether a person is **diabetic or not** using a trained machine learning model.

---

## ✨ Features

* 🖥️ User-friendly interface to input patient health data
* 🤖 Predicts using a **trained ML model** (`diabetes_model.pkl`)
* ⚡ Automatically scales inputs using **`scaler.pkl`**
* 📊 Shows prediction instantly: ✅ Not Diabetic / ❌ Diabetic

---

## 📂 Project Files

| File                  | Description                       |
| --------------------- | --------------------------------- |
| `.ipynb_checkpoints/` | Jupyter notebook checkpoints      |
| `Diabetics.ipynb`     | Notebook for EDA & model training |
| `app.py`              | Streamlit app for prediction      |
| `diabetes.csv`        | Dataset                           |
| `diabetes_model.pkl`  | Trained ML model                  |
| `scaler.pkl`          | Pre-fitted scaler                 |
| `README.md`           | Project documentation             |

---

## 🎯 How to Use

1. **Run the Streamlit app**

```bash
streamlit run app.py
```

2. **Enter patient health data**:

   * Pregnancies 🤰
   * Glucose 🍬
   * Blood Pressure 💓
   * Skin Thickness ✋
   * Insulin 💉
   * BMI ⚖️
   * Diabetes Pedigree Function 📈
   * Age 🎂

3. **Click "Predict"**

4. **View the result**:

   * ✅ Not Diabetic
   * ❌ Diabetic

---

## 🔍 How It Works

1. Loads **`diabetes_model.pkl`** and **`scaler.pkl`** using `joblib`
2. Collects user input from the Streamlit interface
3. Scales input data to match model training
4. Predicts diabetes using the ML model
5. Displays the result instantly

---

## ⚠️ Notes

* Ensure **`diabetes_model.pkl`** and **`scaler.pkl`** are present in the project folder
* Compatible with Python 3.8+
* Can be deployed on **Streamlit Cloud** or **Heroku**

---

## 👩‍💻 Author

**Pushpaja Priyadarshini**

* GitHub: [https://github.com/PushpajaPriyadarshini](https://github.com/PushpajaPriyadarshini)
