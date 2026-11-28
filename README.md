# 🛺 Kolkata Fare Predictor

A Flask web app that estimates ride fares in Kolkata, built on a scikit-learn pipeline. Enter the distance, vehicle, time of day and a few trip details, and get an estimated fare in rupees.

![Kolkata Fare Predictor](screenshots/app.png)

## Features

- Predicts the fare from 7 trip details (distance, vehicle, mode, time of day, people, bags, tourist or not)
- Kolkata-themed UI: Howrah Bridge and Victoria Memorial skyline, a yellow taxi, and a fare ticket
- Quick-fill buttons for popular trips (approximate distances)
- Keeps your inputs after you predict
- Responsive layout that works on phones

## How it works

```
Raw ride details ─► ColumnTransformer ─► LinearRegression ─► Predicted fare
                    ├─ OneHotEncoder (vehicle, mode, time_of_day, is_tourist)
                    └─ StandardScaler (distance_m, people, bags)
```

The preprocessing and the model are wrapped in one scikit-learn `Pipeline`. That means:

- The encoder and scaler learn only from training data, so there is no data leakage.
- The app can pass raw text values like `"auto"` straight into `predict()`.
- Swapping in another model only needs a one-line change.

## Dataset

`rides.csv` contains 300 rides with these columns:

| Column | Type | Description |
|---|---|---|
| `distance_m` | number | Trip distance in meters (300 to 11,800) |
| `vehicle` | category | `auto`, `erickshaw`, `cycle` |
| `mode` | category | `shared` or `reserved` |
| `time_of_day` | category | `morning`, `afternoon`, `evening`, `night` |
| `people` | number | Passengers (1 to 4) |
| `bags` | number | Bags carried (0 to 3) |
| `is_tourist` | category | `yes` or `no` |
| `fare_rs` | number | **Target**: fare in rupees |

> **Note:** This is a small sample dataset used to demonstrate an end-to-end ML workflow. It is not official Kolkata fare data, and predictions outside the training range (300 m to 11.8 km) are not reliable.

## Results

Evaluated on a held-out 20% test set (`random_state=42`):

| Metric | Score |
|---|---|
| R² | 0.983 |
| MAE | ≈ ₹4.56 |

What the linear model learned (effects compared to the baseline: reserved auto in the afternoon):

- Shared rides are about ₹31 cheaper
- Night rides cost about ₹25 more
- Tourist trips cost about ₹20 more
- E-rickshaws are about ₹16 cheaper than autos

## Tech stack

Python · pandas · scikit-learn · Flask · HTML/CSS/JavaScript · joblib

## Project structure

```
kolkata-fare-predictor/
├── app.py               # Flask app
├── train.py             # trains the pipeline and saves fare_model.pkl
├── rides.csv            # dataset
├── requirements.txt
├── model_make.ipynb     # exploration notebook
├── templates/
│   └── index.html       # web UI
└── screenshots/
    └── app.png
```

## Run it locally

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/kolkata-fare-predictor.git
   cd kolkata-fare-predictor
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Train the model** (creates `fare_model.pkl`)
   ```bash
   python fare_model.ipynb
   ```

5. **Start the app**
   ```bash
   python app.py
   ```

6. Open **http://127.0.0.1:5000** in your browser.

## Possible improvements

- Compare more models (Random Forest, Gradient Boosting) with cross-validation
- Add feature engineering such as distance × vehicle interactions
- Add input validation and error messages in the UI
- Collect more and real-world data
- Deploy online

## Author

**Soumyadip**, B.Tech CSE student, Techno India University, Kolkata
GitHub: [sev7en4444](https://github.com/sev7en4444)