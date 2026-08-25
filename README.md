# Car Price Prediction

A machine-learning web application that estimates the price of a used car from its manufacturer, model, variant, fuel type, body type, transmission, manufacture year, mileage, kilometres driven, ownership history, seating capacity, and city.

## Features

- Interactive Streamlit interface
- Dependent selections for manufacturer, model, body type, fuel type, seats, and variant
- Predicts the estimated used-car price in Indian rupees
- Calculates car age and mileage-normalized efficiency
- Uses saved label encoders and feature scalers for preprocessing
- Filters the dataset to show only relevant options for the selected vehicle

## Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- scikit-learn
- Joblib

## Project Structure

```text
Car_Price-Prediction/
├── app.py
├── used_Car.ipynb
├── car_price_prediction_model.pkl
├── label_encoders.pkl
├── scalers.pkl
├── car_cleaned_dataset_Raw.csv
├── requirements.txt
└── README.md
```

## Input Features

The prediction uses the following information:

- Original equipment manufacturer (OEM)
- Car model and variant
- Body type
- Fuel type
- Transmission
- Year of manufacture
- Number of previous owners
- Kilometres driven
- Mileage
- Number of seats
- City

The application also derives `car_age`, `brand_popularity`, and `mileage_normalized` before prediction.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Mugeshst007/Car_Price-Prediction.git
cd Car_Price-Prediction
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

Streamlit will display a local URL, normally `http://localhost:8501`.

## Model Files

The trained model and preprocessing objects are stored as Joblib/Pickle files:

- `car_price_prediction_model.pkl`
- `label_encoders.pkl`
- `scalers.pkl`

The model file is stored using Git Large File Storage (Git LFS) because it exceeds GitHub's regular file-size limit.

## Important Note

The predicted price is an estimate produced from the training data and selected vehicle details. Actual resale prices may differ because of vehicle condition, service history, location, demand, insurance status, and market changes.

## Author

**Mugesh**  
[GitHub](https://github.com/Mugeshst007)
