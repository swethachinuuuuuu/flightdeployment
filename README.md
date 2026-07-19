# ✈️ Flight Price Prediction

A machine learning regression project that predicts flight ticket prices based on airline, route, timing, and duration details, deployed as a Flask web application.

## 📌 Problem Statement

Flight ticket prices fluctuate based on airline, number of stops, time of booking, source/destination, and journey duration. This project builds a regression model to predict flight prices from these features, helping estimate fares before booking.

## 📊 Dataset

- **Source:** Historical flight fare data (`Data_Train.xlsx`, `Test_set.xlsx`)
- **Size:** ~10,000+ records
- **Features:** Airline, Date of Journey, Source, Destination, Route, Departure Time, Arrival Time, Duration, Total Stops, Additional Info
- **Target:** Price

## 🔍 Approach

**1. Data Cleaning**
- Removed null records
- Standardized duplicate location labels (e.g. "New Delhi" → "Delhi")

**2. Feature Engineering**
- Split `Date_of_Journey` → Day, Month
- Split `Dep_Time` / `Arrival_Time` → Hour, Minute
- Split `Duration` → Duration Hours, Duration Minutes
- Label encoded `Total_Stops` (ordinal: non-stop → 4 stops)
- One-hot encoded `Airline`, `Source`, `Destination`

**3. Exploratory Data Analysis**
- Airline vs. average price (Jet Airways Business had the highest fares, Trujet the lowest)
- Price trends by source and destination airport
- Correlation heatmap to check for multicollinearity among engineered features

**4. Model Building & Comparison**

| Model | R² Score |
|---|---|
| Extra Trees Regressor | 0.765 |
| Random Forest Regressor (tuned, RandomizedSearchCV) | 0.791 |
| LightGBM Regressor | 0.812 |
| **CatBoost Regressor (deployed)** | **0.828** |
| XGBoost Regressor | 0.829 |

CatBoost was selected for deployment — its performance was on par with XGBoost, with the added benefit of handling categorical features natively and needing less tuning.

**5. Deployment**
- Trained model serialized with `pickle` (`model.pkl`)
- Flask backend (`app.py`) with an HTML form for user input
- Deployed on Heroku using `gunicorn` and a `Procfile`

## 🖥️ Web App

The Flask app takes journey date, departure/arrival time, airline, source, destination, and number of stops as input, and returns the predicted fare.



## 🛠️ Tech Stack

- **Language:** Python
- **Data Handling:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Cufflinks/Plotly
- **Modeling:** Scikit-learn, CatBoost, LightGBM, XGBoost
- **Deployment:** Flask, Flask-CORS, Gunicorn, Heroku




## 📈 Key Learnings

- Feature engineering (splitting date/time fields) had a bigger impact on model performance than model choice alone
- Tree-based ensemble models (CatBoost, XGBoost, LightGBM) significantly outperformed simpler regressors on this dataset
- Deployed an ML model end-to-end using Flask, gaining hands-on experience with the full ML lifecycle from data cleaning to production deployment

