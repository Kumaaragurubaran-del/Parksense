# ParkSense AI: Intelligent Traffic Violation Analytics & Hotspot Prediction System

ParkSense AI is an end-to-end Data Science and Machine Learning project designed to analyze urban parking and traffic violations, identify geographic risk hotspots, forecast daily violation trends, and recommend officer deployment schedules for the city of Bangalore, India. 

Developed with Python, Scikit-learn, Folium, Plotly, and Streamlit, the system processes over 248,000 active traffic violation records (from a raw 109MB dataset) to deliver an interactive, production-quality analytical platform.

---

## 🚀 Key Features

1. **Descriptive Analytics Dashboard**: Multi-dimensional filtering (date, police station jurisdiction, vehicle category, offence type) with interactive Plotly visualizers showing daily trends, hourly/weekly heatmaps, and categorical breakdowns.
2. **Geospatial Hotspot Explorer**: Interactive Folium map displaying violation density overlays (HeatMap) and micro-hotspot zones calculated using **DBSCAN** and **K-Means** spatial clustering.
3. **Machine Learning Risk Predictor**: A Random Forest model ($R^2 = 0.88$) predicting expected hourly violation rates based on jurisdiction, shift window, day of the week, and weekend indicators, accompanied by explainable AI feature importances.
4. **Violation Trend Forecaster**: A custom autoregressive time-series machine learning model forecasting daily city-wide violation loads 30 days into the future, complete with 95% confidence intervals.
5. **Dynamic Traffic Risk Score (0-100)**: A mathematically weighted index computed for each police station combining weighted violation severity (e.g. footpaths/one-way vs. defective number plates), cluster density, and temporal volatility.
6. **Patrol Deployment Planner**: A shift-based scheduling recommendation engine that allocates officers proportionally across local hotspots, outlines specific enforcement strategies based on violation types, and exports printable plain-text deployment sheets.

---

## 🛠️ Project Architecture & Modular Structure

The project has been architected with clean, modular, and testable code:

```text
parksense_ai/
│
├── data/                             # Processed datasets (highly compressed Parquet/Pickle)
│   ├── processed_violations.parquet  # Feature-engineered dataset
│   ├── hotspots_dbscan.pkl           # Pre-calculated DBSCAN cluster centers
│   ├── risk_scores.pkl               # Police station risk levels and scores
│   ├── aggregated_stats.pkl          # Cached aggregates for dashboard speed
│   └── coords_sample.pkl             # Coordinate sample for fast Folium rendering
│
├── models/                           # Serialized machine learning models
│   ├── risk_predictor.pkl            # Trained Random Forest risk simulator
│   └── trend_forecaster.pkl          # Trained lag-based time-series forecaster
│
├── src/                              # Source modules
│   ├── data_processor.py             # Data cleaning and feature engineering
│   ├── hotspot_detector.py           # DBSCAN/K-Means clustering and map generation
│   ├── risk_analyzer.py              # Custom Traffic Risk Score calculation
│   ├── ml_predictor.py               # ML training and autoregressive forecasting
│   ├── recommendation.py             # Shift-based patrol recommender
│   └── utils.py                      # Premium CSS injection & cached loaders
│
├── pages/                            # Multi-page Streamlit views
│   ├── 1_📊_Dashboard.py            # Descriptive statistics & Plotly trends
│   ├── 2_🗺️_Hotspots.py             # Folium maps, DBSCAN overlays & K-Means clusters
│   ├── 3_🔮_Risk_Predictions.py     # Hourly simulation & 30-day forecast chart
│   └── 4_🚨_Patrol_Planner.py       # Patrol schedule generator & report exporter
│
├── tests/                            # Automated test suite
│   └── test_pipeline.py              # Component-level unit assertions
│
├── app.py                            # Streamlit main landing portal
├── requirements.txt                  # Dependency list
├── README.md                         # Repository documentation
└── run.bat                           # Windows batch launcher script
```

---

## 📈 ML Modeling Performance Summary

- **Hotspot Risk Predictor**:
  - **Algorithm**: Random Forest Regressor
  - **Inputs**: Police Station, Hour of Day, Day of Week, Weekend, Shift Window
  - **Metrics**: Test MAE = **15.97** violations/hour | Test $R^2$ Score = **88.05%**
- **Violation Trend Forecaster**:
  - **Algorithm**: Lag-based Random Forest Time-Series Regressor
  - **Features**: 7-day lags, 7-day rolling mean, calendar features, day trend
  - **Metrics**: Validation MAE (last 14 days) = **282.97** violations/day

---

## 💻 Quick Start & Usage

### Prerequisites
Make sure Python 3.10+ is installed on your system.

### 1. Install Dependencies
Install all required libraries using `pip`:
```bash
pip install -r requirements.txt
```

### 2. Run Data Preprocessing
Clean raw CSV data and generate processed files:
```bash
python src/data_processor.py
```

### 3. Run Model Training
Train and serialize the machine learning models:
```bash
python src/ml_predictor.py
```

### 4. Run Verification Suite (Optional)
Run automated unit tests to verify pipeline integrity:
```bash
python tests/test_pipeline.py
```

### 5. Launch the Dashboard
Run the Streamlit application:
```bash
streamlit run app.py
```
*(On Windows, you can alternatively double-click the `run.bat` helper script)*

---

## 🎨 Technology Stack
- **Dashboard UI**: [Streamlit](https://streamlit.io/)
- **Geospatial Mapping**: [Folium](https://python-visualization.github.io/folium/) & [streamlit-folium](https://github.com/randyzwitch/streamlit-folium)
- **Machine Learning**: [Scikit-learn](https://scikit-learn.org/) & [XGBoost](https://xgboost.readthedocs.io/)
- **Visualizations**: [Plotly Express](https://plotly.com/python/)
- **Data Engineering**: [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), [PyArrow](https://arrow.apache.org/docs/python/)
