# ❤️ Cardiovascular Risk Prediction using Multi-Modality Data

A machine learning project that predicts heart disease risk by combining
**clinical data** (age, blood pressure, cholesterol, etc.) with
**ECG / exercise-test data** (maximum heart rate, ST depression, etc.).

The idea is simple: a heart patient has different types of data.
Using only one type gives a limited picture — combining both gives
a better prediction. This project proves it with experiments.

![App Screenshot](screenshot.png)

## ✨ Features

- 🩺 **Clinical + ECG inputs** — enter patient values in a clean web UI
- 🤖 **Random Forest model** trained on combined multi-modality data
- 📊 **Risk prediction with probability** — HIGH / LOW with percentage
- 📈 **Model comparison charts** — clinical only vs ECG only vs combined
- 🔍 **Feature importance chart** — see which values matter most

## 📂 Dataset

**Cleveland Heart Disease dataset** from the UCI Machine Learning Repository.

- 303 patients in total
- 297 rows used after removing missing values
- 137 patients with heart disease, 160 without
- The dataset file is already included in the `data/` folder — no download needed

## 🏆 Results

| Experiment | Logistic Regression | Random Forest |
|---|---|---|
| Clinical only | 81.7% | 86.7% |
| ECG only | 83.3% | 71.7% |
| **Both combined** | 86.7% | **88.3%** ✅ |

**Best result: 88.3% accuracy** using clinical + ECG data together
with a Random Forest classifier — better than either data type alone.

![Accuracy Comparison](plots/accuracy_compare.png)

![Feature Importance](plots/feature_importance.png)

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/amir6862/cardiovascular-risk-prediction.git
cd cardiovascular-risk-prediction
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

> **Windows PowerShell error?** If activation is blocked, run this first:
> `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

### 3. Install requirements

```bash
pip install -r requirements.txt
```

### 4. Train the model (optional)

```bash
python train.py
```

This trains the models, prints the results, and saves the charts in `plots/`.

### 5. Run the web UI

```bash
streamlit run app.py
```

Then open **http://localhost:8501** in your browser, enter the patient
values, and click **Predict**.

## 🗂️ Project Structure

```
cardiovascular_project/
├── app.py                  # Streamlit web UI (enter values, predict risk)
├── train.py                # Trains models and creates charts
├── data_prep.py            # Loads and cleans the dataset
├── requirements.txt        # Python packages needed
├── results.txt             # Output of the last training run
├── project_notes.md        # Short notes explaining the project
├── screenshot.png          # UI preview
├── data/
│   └── heart_cleveland.csv # Cleveland Heart Disease dataset
└── plots/
    ├── accuracy_compare.png
    └── feature_importance.png
```

## 🛠️ Tech Stack

- **Python**
- **scikit-learn** — Random Forest & Logistic Regression
- **pandas** — data handling
- **matplotlib** — charts
- **Streamlit** — web UI

## 👨‍💻 Author

**Amir Abbas** — AI/ML Engineer & Instructor

- GitHub: [@amir6862](https://github.com/amir6862)
- LinkedIn: [Muhammad Amir](https://www.linkedin.com/in/muhammad-amir-data-scientist-2b9bb8377)

---

⭐ If you found this project useful, please give it a star!
