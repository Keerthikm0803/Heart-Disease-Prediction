# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Overview

Heart Disease Prediction is a machine learning project that predicts whether a patient is at risk of heart disease based on medical attributes. The project compares multiple classification algorithms to identify the model that provides the best prediction accuracy.

## 🚀 Features

* Predicts the likelihood of heart disease.
* Data preprocessing and feature selection.
* Trains and compares multiple machine learning models.
* Evaluates models using standard classification metrics.
* Easy-to-understand prediction workflow.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## 📂 Dataset

The dataset contains patient health information, including:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Resting ECG
* Maximum Heart Rate
* Exercise-Induced Angina
* ST Depression (Oldpeak)
* Slope of ST Segment
* Number of Major Vessels
* Thalassemia

**Target Variable:**

* **0** → No Heart Disease
* **1** → Heart Disease

## 🤖 Machine Learning Models

* Logistic Regression
* Random Forest Classifier

## 📊 Model Evaluation

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

The best-performing model is selected based on its evaluation metrics.

## 📁 Project Structure

```
Heart-Disease-Prediction/
│── dataset/
│── notebooks/
│── models/
│── heart_disease_prediction.ipynb
│── requirements.txt
│── README.md
```

## ▶️ Installation

```bash
git clone https://github.com/your-username/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
pip install -r requirements.txt
```

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open **heart_disease_prediction.ipynb** and execute all cells to train the model and make predictions.

## 📈 Future Enhancements

* Add XGBoost and LightGBM models.
* Deploy the model using Flask or Streamlit.
* Improve prediction accuracy through hyperparameter tuning.
* Integrate real-time patient data input.

## 👨‍💻 Author

**Keerthi KM**

* GitHub: https://github.com/Keerthikm0803

---

⭐ If you found this project useful, consider giving it a **star** on GitHub!
