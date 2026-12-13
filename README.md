# Car Price Predictor

Estimates the price of a used car from its name, company, year, distance driven and fuel type.

## How it works

- Data: `Data/car.csv`, cleaned to `Data/car_cleaned.csv` (842 cars)
- One-hot encoding and linear regression in a scikit-learn pipeline
- Flask web app in `WebSite/`

## Result

R² of 0.73 on a held-out 20% split. The score varies a lot with how the data is split.

## Run it

```bash
pip install flask flask-cors pandas scikit-learn
cd WebSite
python main.py
```
