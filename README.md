# Active Wind Power Forecasting Through Machine Learning Approaches

A Django-based web application for exploring wind-power data, training and comparing regression models, and predicting active wind power from weather and turbine measurements.

## Project overview

The supplied dataset contains **50,000 rows** and **7 columns**. The `Timestamp` column is removed before model training. The remaining five input features are used to predict `Active_Wind_Power_kW`.

### Input features

- `Wind_Speed_mps` — wind speed in metres per second
- `Wind_Direction_deg` — wind direction in degrees
- `Temperature_C` — temperature in degrees Celsius
- `Rotor_Speed_rpm` — rotor speed in revolutions per minute
- `Pressure_hPa` — atmospheric pressure in hectopascals

### Target

- `Active_Wind_Power_kW` — active wind power in kilowatts

## Machine Learning workflow

1. Load the CSV dataset with pandas.
2. Drop `Timestamp` when it is present.
3. Separate the five input features and target column.
4. Split the data into training and testing sets using an 80:20 split (`test_size=0.2`, `random_state=42`).
5. Fit `StandardScaler` on the training features and transform both sets.
6. Train and compare the following regression algorithms:
   - K-Neighbors Regressor
   - Linear Regression
   - Decision Tree Regressor
   - Random Forest Regressor
   - Gradient Boosting Regressor
7. Evaluate predictions using MAE, MSE, RMSE, and R². The application selects the model with the highest R² in its training-comparison workflow and saves it with the scaler.

> Evaluation scores are calculated when the training workflow runs. No fixed accuracy or best-model score is claimed in this README.

## Repository structure

```text
active-wind-power-forecasting/
├── admins/                 # Django admin-related app
├── users/                  # User pages and ML workflow
├── wind_forecasting/       # Django project settings and URLs
├── templates/              # HTML templates
├── static/                 # Static images
├── media/                  # 50,000-row CSV dataset
├── models/                 # Saved model and scaler files
├── manage.py
├── requirements.txt
├── .env.example
└── README.md
```

## Run locally

These steps assume Python is installed. Run commands from the folder containing `manage.py`.

### 1. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Apply database migrations

```bash
python manage.py migrate
```

### 4. Start the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Security and data notes

- The local SQLite database is intentionally not included. Django creates a fresh database when migrations are run.
- The original embedded Django secret key has been removed from this GitHub-ready copy. Set a private `DJANGO_SECRET_KEY` environment variable before deployment.
- `DEBUG` is enabled by default for local development only. Turn it off for deployment and configure `DJANGO_ALLOWED_HOSTS`.
- Do not commit real user data, passwords, private credentials, or `.env` files.
- The included dataset and saved model/scaler files came from the supplied project archive.

## Project documentation

The original abstract, base paper, and supporting project documents are included in the `project_docs/` directory.

## Technologies

Python, Django, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, and SQLite.
