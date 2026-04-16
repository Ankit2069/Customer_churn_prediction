# Customer Churn Prediction

A machine learning project that predicts whether a customer is likely to churn (leave the service) using a Streamlit web application.

## Quick Start

### Prerequisites
- Python 3.12+

### Installation

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Train the model (optional):**
   ```bash
   python train_model.py
   ```

3. **Run the app:**
   ```bash
   streamlit run streamlit_app.py
   ```

4. Open `http://localhost:8501` in your browser.

## Project Structure

```
customer-churn-prediction/
├── streamlit_app.py                    # Streamlit web application
├── train_model.py                      # Model training script
├── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Dataset
├── requirements.txt                    # Python dependencies
├── customer-churn-prediction.ipynb     # Jupyter Notebook (EDA & experiments)
└── README.md                           # This file
```

## Model

The model uses an ensemble of three algorithms:
- Gradient Boosting Classifier
- Logistic Regression
- AdaBoost Classifier

Accuracy: **81.66%**

## Features

The model takes customer information including:
- Demographics (gender, senior citizen status, etc.)
- Services (phone, internet, streaming, etc.)
- Account details (tenure, contract, monthly charges, etc.)

The app provides a real-time prediction of churn probability.