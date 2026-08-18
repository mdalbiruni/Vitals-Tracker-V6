# Vitals Tracker V6

Vitals Tracker V6 is a Streamlit-based health analytics dashboard that helps users record daily vital signs, monitor health trends, and receive machine-learning-assisted risk insights.

## Live Demo

[Open the Vitals Tracker Application](https://vitals-tracker-v6-5lppzxdwfnfcnvzofnhrpd.streamlit.app)

## Features

* Record and monitor daily vital signs
* View health trends through interactive charts
* Get heart disease risk insights
* Get diabetes risk insights
* Import existing health records from CSV or Excel files
* Generate a shareable PDF health summary
* User-friendly and responsive dashboard
* Privacy-focused session tracking

## Technologies Used

* Python
* Streamlit
* Pandas
* NumPy
* Scikit-learn
* Joblib
* Machine Learning

## Project Files

* `app.py` – Main Streamlit application
* `diabetes.csv` – Diabetes dataset
* `heart_disease.csv` – Heart disease dataset
* `diabetes_model.joblib` – Trained diabetes prediction model
* `diabetes_scaler.joblib` – Saved diabetes data scaler
* `heart_model.joblib` – Trained heart disease prediction model
* `requirements.txt` – Required Python packages

## Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/mdalbiruni/Vitals-Tracker-V6.git
```

### 2. Open the project folder

```bash
cd Vitals-Tracker-V6
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

On Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install the dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser if it does not open automatically.

## How to Use

1. Enter your name.
2. Select the number of days you want to track.
3. Click **Begin Setup**.
4. Enter your health and vital information.
5. Review the generated trends and risk insights.
6. Download your health summary when available.

## Disclaimer

This application was created for educational and demonstration purposes only. Its predictions are machine-learning-assisted estimates and should not be considered medical diagnoses. Always consult a qualified healthcare professional for medical advice.

## Author

**MD ALBIRUNI**

GitHub: [mdalbiruni](https://github.com/mdalbiruni)
