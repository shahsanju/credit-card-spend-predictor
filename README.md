# 💳 Credit Card Spend Predictor

A machine learning project that predicts monthly credit card consumption for banking customers using deep learning models.

---

## 📌 About the Project

This project analyzes customer financial data (transactions, loans, investments, demographics) to predict how much a customer will spend on their credit card (`cc_cons`). 

Four different neural network architectures were built, tuned, and compared to find the best performing model.

---

## 🧠 Models Built

| Model | Description |
|-------|-------------|
| **FNN** | Fully Connected Neural Network |
| **CNN** | Convolutional Neural Network |
| **LSTM** | Long Short-Term Memory Network |
| **Functional API** | Hybrid CNN + FNN model using Keras Functional API |

All models were evaluated using **RMSE (Root Mean Square Error)**.

---

## 🔧 What the Notebook Does

1. **Data Cleaning** — Removes outliers using Z-score method across multiple features
2. **Null Handling** — Fills missing values for loans, investments, and loan enquiries
3. **Feature Engineering** — Combines 4 investment columns into one, encodes categorical variables
4. **Correlation Analysis** — Selects only features with >0.1 correlation to the target
5. **Normalization** — Applies MinMax scaling to all input features
6. **Hyperparameter Tuning** — Uses GridSearchCV to find the best layers, activation functions, batch sizes, and epochs
7. **Model Training** — Trains all 4 models with Early Stopping and Model Checkpointing
8. **Evaluation** — Compares models using RMSE and visualizes actual vs predicted values

---

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib, Seaborn, SciPy

---

## 📁 Dataset

The dataset contains customer-level banking data including:
- Credit card consumption (target variable)
- Debit/credit transaction amounts (Apr, May, Jun)
- Card limit, age, gender, account type
- Loan details (personal, vehicle)
- Investment amounts

> **Note:** The dataset file (`train_and_test_data.csv`) is not included in this repository. To run the notebook, place the CSV in the same directory or update the file path in the notebook.

---

## 🚀 How to Run

1. Clone this repository
2. Place `train_and_test_data.csv` in the same folder
3. Open `Final_Project.ipynb` in Jupyter Notebook or Google Colab
4. Run all cells in order

---

## 👥 Author

- **Sanjana Shah** — [@shahsanju](https://github.com/shahsanju)
