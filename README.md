# Nabil Bank Closing Price Prediction 📈

This project predicts the future **closing price of Nabil Bank** using both **classical time series analysis** and **deep learning** techniques. Traditional statistical forecasting is implemented with ARIMA to capture linear trends and seasonality, while a Long Short-Term Memory (LSTM) network is used to model complex, non-linear patterns in historical price data. The trained deep learning model is saved in .keras format for efficient reuse and deployment. This project demonstrates a comparative approach to financial time series prediction using both classical and neural network-based methods.

---

## 🔍 Project Overview

- **Domain:** Financial Time Series Forecasting  
- **Target:** Future closing price of Nabil Bank shares  
- **Models Used:**
  - **ARIMA** – for statistical time series forecasting
  - **LSTM (Long Short-Term Memory)** – for deep learning-based prediction
- **Model Format:** Trained LSTM model saved using **`.keras`**

---

## 🧠 Methodology

### 1. Data Collection & Preprocessing
- Historical stock price data of Nabil Bank
- Handling missing values
- Feature scaling (for LSTM)
- Train-test split based on time order

### 2. ARIMA Model
- Stationarity check
- Parameter selection (p, d, q)
- Model fitting and forecasting

### 3. LSTM Model
- Sequence generation for time series data
- LSTM network with Dense output layer
- Model training and evaluation
- Model saved in **`.keras`** format for reuse

---

## 🛠️ Technologies Used

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib / Seaborn**
- **Statsmodels** (ARIMA)
- **TensorFlow / Keras** (LSTM)
- **Scikit-learn**

---

## 📊 Results

- ARIMA captures linear trends and short-term patterns.
- LSTM performs better for long-term dependencies and non-linear behavior.
- Visual comparison of actual vs predicted prices is included.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/nabil-bank-time-series.git


