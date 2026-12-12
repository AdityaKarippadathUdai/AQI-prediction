

<div align="center">

# 🌫️ AQI Prediction

### Machine-learning forecasting of the Air Quality Index from pollutant and time-series data

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&lines=Predict+air+quality+before+you+step+outside;Clean+data+%E2%86%92+Features+%E2%86%92+Model+%E2%86%92+Forecast;Built+with+Python+and+Machine+Learning" alt="Typing SVG" />

<br/>

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numeric-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557C?style=for-the-badge)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/AdityaKarippadathUdai/AQI-prediction?style=flat-square)](https://github.com/AdityaKarippadathUdai/AQI-prediction/commits)
[![Stars](https://img.shields.io/github/stars/AdityaKarippadathUdai/AQI-prediction?style=flat-square)](https://github.com/AdityaKarippadathUdai/AQI-prediction/stargazers)
[![Forks](https://img.shields.io/github/forks/AdityaKarippadathUdai/AQI-prediction?style=flat-square)](https://github.com/AdityaKarippadathUdai/AQI-prediction/network/members)
[![Issues](https://img.shields.io/github/issues/AdityaKarippadathUdai/AQI-prediction?style=flat-square)](https://github.com/AdityaKarippadathUdai/AQI-prediction/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](#-contributing)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Methodology](#-methodology)
- [Results](#-results)
- [AQI Categories](#-aqi-categories)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 🔎 Overview

Air pollution is one of the most significant environmental health risks worldwide. The **Air Quality Index (AQI)** condenses concentrations of several pollutants into a single number that tells people how clean or polluted the air is.

This project builds a machine-learning pipeline that **predicts AQI** from pollutant measurements and temporal patterns. It covers the full workflow: data cleaning, exploratory analysis, feature engineering, model training, evaluation and prediction.

> **TODO:** Add 1–2 sentences on the specific city/region, time span and prediction target (e.g. next-day AQI, AQI category) used in this repo.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🧹 | **Data cleaning** | Handles missing values, duplicates and outliers in pollutant readings |
| 📊 | **EDA** | Distribution, correlation and seasonal trend visualisations |
| 🛠️ | **Feature engineering** | Time features, lagged values and scaling |
| 🤖 | **Model training** | Trains and compares ML regressors/classifiers (**TODO:** list your models) |
| 📏 | **Evaluation** | RMSE, MAE and R² on a held-out test set |
| 🔮 | **Prediction** | Outputs an AQI value and its health category |

---

## 🏗️ Architecture

<div align="center">

<img src="docs/architecture.svg" alt="Animated system architecture of the AQI prediction pipeline" width="100%"/>

</div>

### Pipeline stages

| # | Stage | What happens |
|---|-------|--------------|
| 1 | **Data Sources** | Raw pollutant readings (PM2.5, PM10, NO₂, SO₂, CO, O₃ …) loaded from CSV or an API |
| 2 | **Cleaning** | Remove duplicates, impute or drop nulls, clip outliers, fix datatypes |
| 3 | **Features** | Parse timestamps, create month/day/hour features, lag features, scale inputs |
| 4 | **Model** | Train/validation split, fit candidate models, tune hyperparameters |
| 5 | **Evaluation** | Score on unseen data with RMSE, MAE and R²; compare against a baseline |
| 6 | **Prediction** | Load the saved model and return AQI plus category for new inputs |

> **TODO:** Adjust the stage names and the SVG at `docs/architecture.svg` if your pipeline differs (for example, a Flask/Streamlit front end or a time-series model such as Prophet/SARIMAX/LSTM).

---

## 🧰 Tech Stack

| Layer | Tools |
|-------|-------|
| Language | Python 3.9+ |
| Data | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine learning | scikit-learn (**TODO:** add XGBoost / TensorFlow / Prophet if used) |
| Environment | Jupyter Notebook |

---

## 📦 Dataset

- **Source:** TODO (e.g. CPCB, OpenAQ, Kaggle)
- **Coverage:** TODO (cities, date range)
- **Target variable:** `AQI` (TODO: confirm column name)
- **Input features:** PM2.5, PM10, NO, NO₂, NOₓ, NH₃, CO, SO₂, O₃, Benzene, Toluene, Xylene (TODO: trim to your columns)

---

## 📁 Project Structure

```text
AQI-prediction/
├── data/                  # raw and processed datasets      (TODO)
├── notebooks/             # EDA and modelling notebooks      (TODO)
├── models/                # saved trained models             (TODO)
├── docs/
│   └── architecture.svg   # animated architecture diagram
├── requirements.txt
├── LICENSE
└── README.md
```

> **TODO:** Replace with your real folder tree.

---

## 🚀 Getting Started

### Prerequisites

- Python **3.9+**
- `pip` (or `conda`)
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/AdityaKarippadathUdai/AQI-prediction.git
cd AQI-prediction

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

---

## ▶️ Usage

```bash
# Launch Jupyter and open the main notebook
jupyter notebook
```

**TODO:** Replace with the exact notebook or script name, for example:

```bash
python train.py
python predict.py --pm25 85 --pm10 140 --no2 40 --so2 12 --co 1.1 --o3 35
```

Example output:

```text
Predicted AQI : 172
Category      : Poor
```

---

## 🧪 Methodology

1. **Preprocessing**: parse dates, handle missing values, remove duplicates.
2. **Exploratory analysis**: correlation heatmap, pollutant distributions, monthly and seasonal trends.
3. **Feature engineering**: calendar features, lag features, normalisation.
4. **Modelling**: train several algorithms and compare with cross-validation.
5. **Evaluation**: RMSE, MAE and R² on the test set.
6. **Persistence**: serialise the best model with `joblib`/`pickle` for reuse.

---

## 📈 Results

| Model | RMSE ↓ | MAE ↓ | R² ↑ |
|-------|:------:|:-----:|:----:|
| TODO: Linear Regression | – | – | – |
| TODO: Random Forest | – | – | – |
| TODO: XGBoost | – | – | – |

> **TODO:** Fill in real metrics and add plots, e.g. `![Actual vs Predicted](docs/actual_vs_predicted.png)`.

---

## 🎨 AQI Categories

| AQI Range | Category | Health Impact |
|:---------:|----------|---------------|
| 0 – 50 | 🟢 Good | Minimal impact |
| 51 – 100 | 🟡 Satisfactory / Moderate | Minor breathing discomfort for sensitive people |
| 101 – 200 | 🟠 Moderate / Unhealthy for sensitive groups | Discomfort for people with lung or heart conditions |
| 201 – 300 | 🔴 Poor / Unhealthy | Breathing discomfort on prolonged exposure |
| 301 – 400 | 🟣 Very Poor | Respiratory illness on prolonged exposure |
| 401 – 500 | 🟤 Severe / Hazardous | Affects healthy people, serious for those with existing conditions |

> Category boundaries differ between the Indian (CPCB) and US (EPA) scales. **TODO:** keep only the scale your project uses.

---

## 🗺️ Roadmap

- [ ] Add hyperparameter tuning and cross-validation results
- [ ] Add time-series models (Prophet / SARIMAX / LSTM)
- [ ] Build a web interface (Streamlit / Flask)
- [ ] Integrate live data from an air-quality API
- [ ] Containerise with Docker
- [ ] Add unit tests and CI

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details. (**TODO:** confirm or change.)

---

## 👤 Author

**Aditya Karippadath Udai**

[![GitHub](https://img.shields.io/badge/GitHub-AdityaKarippadathUdai-181717?style=flat-square&logo=github)](https://github.com/AdityaKarippadathUdai)

<div align="center">

⭐ If you found this useful, consider starring the repo!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:38bdf8&height=100&section=footer" width="100%" alt=""/>

</div>
