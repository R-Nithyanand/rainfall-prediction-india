# 🌧️ Predicting and Analyzing Rainfall Patterns in India

A machine learning project that analyzes Indian weather data across multiple states and weather stations to classify rainfall into three categories: **No Rain**, **Light Rain**, and **Heavy Rain**.

---

## 📌 Project Overview

India's rainfall is highly seasonal and geographically diverse, making accurate prediction critical for agriculture, water management, and disaster preparedness. This project builds a classification pipeline on over 600,000 weather records using feature engineering, dimensionality reduction (PCA + LDA), and supervised ML models.

**Final model accuracy: 73.6%**

---

## 📁 Repository Structure

```
rainfall-prediction-india/
├── README.md
├── rainfall_prediction_india.ipynb   # Main notebook
├── data/
│   └── india_weather_rainfall_data.csv
├── presentation/
│   └── rainfall_prediction_presentation.pdf
├── .gitignore
└── requirements.txt
```

---

## 📊 Dataset

- **Source:** Indian Weather & Rainfall Data
- **Records:** 605,645 entries across multiple states and weather stations
- **Features:** Date, temperature (avg/min/max), wind speed, air pressure, elevation, latitude, longitude, rainfall (mm)
- **Target:** Rainfall category — `NoRain` (0mm), `Light` (0–20mm), `Heavy` (>20mm)

**Class distribution:**
| Class | Proportion |
|-------|------------|
| NoRain | 55.3% |
| Light | 39.4% |
| Heavy | 5.3% |

---

## 🔄 Pipeline

```
Data Cleaning → EDA → Feature Engineering → Dimensionality Reduction → Classification
```

### Data Preparation
- Removed duplicate records
- Imputed missing values
- Fixed temperature logic inconsistencies
- IQR-based outlier removal

### Key EDA Insights
- Rainfall is highly skewed — majority of days are no-rain
- Peak rainfall season: Monsoon | Driest: Winter
- Top predictors: previous day rainfall, air pressure change, temperature variables, wind speed

### Feature Engineering (24 features total)
- **Temporal:** year, month, day
- **Lag features:** previous day weather conditions
- **Interaction features:** temperature range, pressure/temperature change
- **Geographical:** elevation categories
- **Transformation:** log-transformed rainfall

### Dimensionality Reduction
- PCA + LDA used to reduce features to 2D for visualization and efficiency

### Classification
- 80/20 train-test split
- Evaluated on accuracy, precision, recall, and F1-score

---

## 📈 Model Results

| Metric | Score |
|--------|-------|
| Accuracy | 73.6% |
| Precision | 76.1% |
| Recall | 73.6% |
| F1-Score | 74.5% |

---

## 🌍 Real-World Applications

- Agricultural planning and crop scheduling
- Water resource management
- Flood early warning systems
- Infrastructure and logistics scheduling

---

## 🔮 Future Work

- Implement deep learning models (LSTM for time-series forecasting)
- Build a real-time prediction system
- Develop region-specific models for more granular accuracy

---

## 🛠️ Setup & Usage

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the Notebook
```bash
jupyter notebook rainfall_prediction_india.ipynb
```

> **Note:** Place the dataset at `data/india_weather_rainfall_data.csv` before running.

---

## 📦 Requirements

Key libraries used:
- `pandas`, `numpy` — data manipulation
- `scikit-learn` — ML models, PCA, LDA, metrics
- `matplotlib`, `seaborn` — visualization
- `jupyter` — notebook environment

See `requirements.txt` for the full list.

---

## 📄 License

This project is for educational purposes as part of an IDSE course project.
