# Customer Churn Prediction using ANN

An end-to-end Deep Learning web application built with **TensorFlow/Keras** and **Streamlit** that predicts whether a bank customer is likely to churn (leave the bank) based on their demographic and account details.

---

## Live Demo
*(https://ann-churn-model-zca3pbszubp9resokhyact.streamlit.app/)*

---

## Features
- **Interactive Web Interface:** Built with Streamlit for real-time user input and instant churn probability predictions.
- **Artificial Neural Network (ANN):** Trained on customer banking data using TensorFlow/Keras with `EarlyStopping` and `TensorBoard` callbacks.
- **Complete Preprocessing Pipeline:** Automatically encodes categorical features (`Geography` via `OneHotEncoder`, `Gender` via `LabelEncoder`) and standardizes numerical inputs (`StandardScaler`).

---

## Tech Stack
- **Language:** Python 3.11+
- **Deep Learning:** TensorFlow / Keras
- **Data Processing & ML:** Pandas, NumPy, Scikit-learn
- **Web Framework:** Streamlit

---

## Project Structure
```text
ann-churn-model/
├── app.py                     # Main Streamlit web application
├── model.h5                   # Trained Keras ANN model
├── label_encoder_gender.pkl   # Fitted LabelEncoder for Gender
├── onehot.pkl                 # Fitted OneHotEncoder for Geography
├── scaler.pkl                 # Fitted StandardScaler for numerical features
├── requirements.txt           # Project dependencies
└── README.md                  # Project documentation
```

---

## Input Features
The model predicts churn probability using the following 10 customer attributes:
- **Credit Score** (300–900)
- **Geography** (France, Germany, Spain)
- **Gender** (Male, Female)
- **Age** (18–92)
- **Tenure** (0–10 years)
- **Balance** (Account balance)
- **Number of Products** (1–4)
- **Has Credit Card** (`1` = Yes, `0` = No)
- **Is Active Member** (`1` = Yes, `0` = No)
- **Estimated Salary** (Annual estimated salary)

---

## Installation & Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd ann-churn-model
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

---

## Model Training Overview
- **Architecture:** Sequential Artificial Neural Network (Dense hidden layers with `ReLU` activation and a `Sigmoid` output layer).
- **Loss Function & Optimizer:** Binary Cross-Entropy loss with Adam optimizer.
- **Callbacks:** `EarlyStopping` monitoring `val_loss` to prevent overfitting, and `TensorBoard` for training visualization.


## If you are reading this have a good day buddy !!

## Happy hustling 
