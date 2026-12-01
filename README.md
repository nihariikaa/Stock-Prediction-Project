# Stock Prediction Project

I built this to get a model all the way from a CSV file to something you can actually click on. It's a small web app for NEPSE (Nepal Stock Exchange) data. You make an account, add stocks to a portfolio, log your buy/sell transactions, and upload historical price CSVs. The backend trains an LSTM on the data and predicts the next few days, and the frontend shows the results as candlestick charts.

It's a learning project, not a trading tool. The model is a pretty standard LSTM, and I listed its weak spots at the bottom.

## What it does

- sign up and log in (bcrypt for passwords, JWT for sessions, password reset by email OTP)
- add stocks and record buy/sell transactions per user, check you don't sell more than you own
- upload one or more NEPSE CSV files; they get merged, sorted by date, and de-duplicated
- train an LSTM and get a next-day prediction plus a 5-day forecast
- the 5-day forecast runs 50 random simulations so you get a range instead of one number
- every training run is saved so you can go back to it later
- candlestick charts with Plotly and ApexCharts

## Stack

- Backend: Python, Flask, SQLAlchemy (SQLite), PyJWT, Flask-Bcrypt, Flask-Mail
- ML: TensorFlow/Keras, scikit-learn, pandas, NumPy
- Frontend: Next.js, React, TypeScript, Tailwind
- Charts: Plotly, ApexCharts

## How the model works

All of this is in `backend/lstm_model.py`.

1. Read the CSV and sort by `BUSINESS DATE`. The data doesn't have an open price, so I estimate it from the previous day's close.
2. Pick features with `SelectKBest` (`f_regression`).
3. Scale everything to 0-1 with `MinMaxScaler`.
4. Cut the series into 20-day windows. Each window predicts the next day's close, high and low.
5. The model is `LSTM(50)` then `Dropout` then `Dense(3)` then `ReLU`, trained with Adam and MSE, with early stopping.
6. Score it with R^2 on the last 20% of the data.
7. For the forecast, predict forward 5 business days. Do that 50 times with a bit of random noise added each step, then take the average and the 10th/90th percentiles for the range.
8. Save the run to the database.

## Running it

Backend:

```
cd backend
pip install flask flask-cors flask-sqlalchemy flask-bcrypt pyjwt flask-mail pandas numpy scikit-learn tensorflow plotly python-dotenv
copy .env.example .env
# fill in the values in .env
python app.py
```

It runs on http://localhost:5000 and the SQLite database is created on the first run.

The email/OTP stuff needs SMTP credentials, so set those in `.env` before testing password reset.

Frontend:

```
cd frontend
npm install
npm run dev
```

It runs on http://localhost:3000.

## API

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/api/register` | create account |
| POST | `/api/login` | get a JWT |
| POST | `/api/change-password` | change password |
| POST | `/api/request-password-reset` | email a 6-digit OTP |
| POST | `/api/reset-password` | reset password with OTP |
| POST | `/api/stocks` | add a stock |
| POST | `/api/stocks/<id>/transaction` | record a buy/sell |
| GET | `/api/stocks/<id>` | stock detail |
| GET | `/api/dashboard` | portfolio summary |
| POST | `/api/stocks/<id>/upload` | upload CSV(s) and train |
| GET | `/api/trained-models/<id>` | get a training run |
| DELETE | `/api/trained-models/<id>` | delete a training run |
| DELETE | `/api/stocks/<id>` | delete a stock and its data |

The stock and trained-model routes need the JWT in the `Authorization` header.

## Known issues

I'm keeping these here on purpose, since they're the first things I'd fix.

- No baseline to compare against (naive, ARIMA, etc.), so I can't really say the LSTM is "good".
- One 80/20 split and no walk-forward validation. The scaler and feature selector are fit before the split, so there's a bit of leakage and the R^2 is probably a little optimistic.
- I report R^2 as "accuracy" in the API, which isn't really accurate. It measures variance explained, not accuracy.
- The feature selection doesn't do anything right now because `k=3` and there are only 3 features to choose from.
- ReLU on the regression output isn't ideal. A linear output would make more sense.
- The forecast code uses module-level globals, so results pile up across runs and it wouldn't handle more than one user at a time safely.
- The security is basic. Secrets are in env vars now, but the OTP endpoint doesn't have rate limiting.

## Note

This is for learning. It's not financial advice, so don't trade based on these predictions.
