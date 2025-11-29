# Wind Turbine SCADA Performance Analysis Using Machine Learning

This repository contains the complete workflow for analyzing Wind
Turbine SCADA data using **Exploratory Data Analysis (EDA)**,
**Supervised Learning**, **Unsupervised Learning**, **Performance
Scoring**, and **CNN-based Image Classification**.

The notebook automates insights, forecasting, anomaly detection, and
performance evaluation for a real-world SCADA dataset.

------------------------------------------------------------------------

## 🚀 Project Workflow Overview

The workflow is divided into **five major tasks**, each solving a key
problem in turbine performance monitoring.

------------------------------------------------------------------------

# 🧩 1. Exploratory Data Analysis (EDA)

### 🔹 1.1 Time-Series Trends

-   Converted `Date/Time` column to proper timestamp format.
-   Sorted data chronologically.
-   Generated line plots for parameters like wind speed, power, rpm,
    temperature, etc.
-   Identified missing values, outliers, and potential sensor failures.

### 🔹 1.2 Scatter Plot -- Wind Speed vs LV ActivePower

-   Plotted the turbine power curve.
-   Detected abnormal points such as zero power at high wind speeds,
    unexpected spikes, and sensor noise.

------------------------------------------------------------------------

# 📈 2. Supervised Learning -- Time-Series Forecasting

### 🔹 2.1 Data Preparation

-   Created a univariate time series using LV ActivePower.
-   Normalized the series.

### 🔹 2.2 Windowed Dataset Function

-   Sliding-window technique to build supervised learning samples.
-   Input: previous 24 timesteps.
-   Output: next timestep prediction.

### 🔹 2.3 LSTM Model Training

-   Trained an LSTM model for predicting future turbine power output.
-   Used MSE loss.

### 🔹 2.4 Prediction Visualization

-   Compared predicted vs actual values.

------------------------------------------------------------------------

# 🛰 3. Unsupervised Learning -- Anomaly Detection

### 🔹 Isolation Forest Model

Performed anomaly detection using multiple SCADA parameters: - Wind
Speed - Active Power - Rotor Speed - Gearbox Temperature - Ambient
Temperature

Outputs: - Anomaly score - Binary anomaly flag - Anomaly visualization
on the power curve

------------------------------------------------------------------------

# 🏆 4. Turbine Performance Score Generator

### 🔹 4.1 & 4.2 Performance Score Calculation

Generated a performance score using: - Power efficiency - Deviation from
expected power curve - Operational stability - Anomaly severity

Ranges: - **Healthy** (≥ 80) - **Warning** (50--79) - **Critical** (\<
50)

### 🔹 4.3 & 4.4 Automated Recommendations

Automated turbine recommendations involving: - Blade angle inspection -
Gearbox maintenance - Sensor recalibration - Derating analysis

------------------------------------------------------------------------

# 🖼 5. CNN for Image Classification

### 🔹 Model Details

-   Custom CNN model with convolution, pooling, and fully connected
    layers.
-   Trained on a multi-image dataset.
-   Produced accuracy metrics, confusion matrix, and predictions.

------------------------------------------------------------------------

# 📊 Results Summary

  -----------------------------------------------------------------------
  Task                         Results
  ---------------------------- ------------------------------------------
  EDA                          Identified missing values, abnormal
                               readings, time trends

  Forecasting                  LSTM model generated accurate predictions

  Anomaly Detection            Isolation Forest flagged critical
                               operational anomalies

  Performance Score            Rated turbine as Healthy / Warning /
                               Critical

  CNN Classification           Successfully classified turbine images
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 📂 Repository Structure

    📁 wind-turbine-analysis
    │
    ├── 📘 Novintix Task(new).ipynb     
    ├── 📄 README.md                    
    └── 📁 images/                      

------------------------------------------------------------------------

# 🛠 Technologies Used

-   Python (Pandas, NumPy)
-   Matplotlib & Seaborn
-   Scikit-learn
-   TensorFlow / Keras
-   Isolation Forest
-   Time-series forecasting tools

------------------------------------------------------------------------

# 💡 How to Run

1.  Install dependencies:

```{=html}
<!-- -->
```
    pip install numpy pandas matplotlib seaborn scikit-learn tensorflow datasets

2.  Place the SCADA `T1.csv` file in your working directory.

3.  Launch notebook:

```{=html}
<!-- -->
```
    jupyter notebook

4.  Run cells sequentially.

------------------------------------------------------------------------

# 📬 Contact

For clarification, raise an issue or contact the project owner.
