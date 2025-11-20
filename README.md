

# 📈 Time Forecasting Project

### Advanced Time Series Forecasting using NeuralProphet

*Dataset generation • Seasonality • Holidays • Rolling CV • Hyperparameter Tuning • 180-day Forecast*

---

## 🚀 Project Overview

This project implements a complete **time-series forecasting workflow**, including:

* **Synthetic dataset generation** (trend + weekly + yearly seasonality + noise)
* **Multiple holiday effects**
* **NeuralProphet forecasting model** (Prophet-style deep learning)
* **Rolling-origin cross-validation**
* **Hyperparameter optimization**
* **Training the best model**
* **Final 180-day future forecast**
* **Exporting ready-to-use forecast files**

This project is built and executed entirely in **Google Colab**, optimized for environments where Prophet cannot run.

---

## 📦 Features Implemented

### ✔ 1. Dataset Generation

The time-series dataset includes:

* Linear trend
* Weekly seasonality
* Yearly seasonality
* Noise
* Holiday effects

The dataset covers:

```
2016-01-01 ➝ 2024-12-31
```

with **3,280+ observations**.

---

### ✔ 2. NeuralProphet Model

NeuralProphet is used because:

* Prophet is incompatible with Google Colab (Python 3.12 + NumPy 2.x)
* NeuralProphet has the same API as Prophet
* Supports holidays, seasonality, future forecasting
* Allows hyperparameter tuning & cross-validation

---

### ✔ 3. Rolling-Origin Cross-Validation

Custom function:

```
5 folds  
90-day horizon  
Rolling window  
RMSE scoring  
```

---

### ✔ 4. Hyperparameter Tuning

Tested multiple configs:

* Learning rate
* Epochs
* Seasonality settings

The best set is selected using **average RMSE across CV folds**.

---

### ✔ 5. Final Forecast

Model predicts **180 future days** with:

* `ds`
* `yhat1`
* Trends
* Components

---

## 🗂️ Project Structure

```
Time_forecastingProject/
│
├── dataset_timeseries.csv
├── forecast_results.csv
├── Time_forecasting.ipynb
│
├── lightning_logs/   (NeuralProphet training logs)
│
└── README.md
```

---

## 🧪 Requirements

Installed in Google Colab:

```
!pip install neuralprophet
```

Python Libraries:

* pandas
* numpy
* neuralprophet
* matplotlib

---

## ▶️ How to Run

### 1. Open the Colab notebook

Upload the `.ipynb` file or open via Google Drive.

### 2. Install NeuralProphet

```python
!pip install neuralprophet
```

### 3. Run all cells in order

Dataset → CV → Tuning → Final Model → Forecast.

---

## 📊 Outputs Included

### 📁 dataset_timeseries.csv

Generated training dataset.

### 📁 forecast_results.csv

Final 180-day predictions.

---

## 📸 Screenshots (Optional)

You can include your plots here:

* Time series plot
* Forecast plot
* Tuning results plot

---

## 🧑‍💻 Author

Vishwa

---

## 🙌 Acknowledgements

This project is built using:

* NeuralProphet
* Python
* Google Colab




