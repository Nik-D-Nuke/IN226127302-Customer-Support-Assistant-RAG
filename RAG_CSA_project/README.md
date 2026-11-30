# Hotel Booking Cancellation Prediction

A Machine Learning project that predicts whether a hotel reservation is likely to be canceled based on booking details and customer information.

## Key Features

- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Classification using Logistic Regression and XGBoost
- Model evaluation and comparison
- Interactive prediction interface using Streamlit
- Cancellation probability estimation

## Tech Stack

Python · Pandas · NumPy · Scikit-learn · XGBoost · Streamlit

## Project Structure

- `main.ipynb` – Data analysis, preprocessing and model development
- `app.py` – Streamlit application
- `hotel_cancellation_model.pkl` – Trained XGBoost model
- `model_columns.pkl` – Model feature columns
- `hotel_bookings.csv` – Dataset

## How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
```

