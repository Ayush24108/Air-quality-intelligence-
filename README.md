# Air Quality Index (AQI) Prediction Using Machine Learning

## Overview

This project predicts the Air Quality Index (AQI) using various air pollutant concentrations and machine learning algorithms. The objective is to develop a predictive model that can estimate AQI values accurately based on environmental pollution data.

The project involves data preprocessing, exploratory data analysis, feature selection, model training, evaluation, visualization, and model deployment preparation.

---

## Dataset

The dataset contains air quality measurements collected from multiple cities.

### Features Used

* PM2.5
* PM10
* NO
* NO2
* NOx
* CO
* O3

### Target Variable

* AQI (Air Quality Index)

### Removed Features

The following columns were removed due to excessive missing values:

* Xylene
* Toluene
* Benzene
* SO2
* NH3

---

## Data Preprocessing

### Steps Performed

1. Loaded dataset using Pandas.
2. Checked dataset structure and missing values.
3. Generated correlation heatmap for feature analysis.
4. Removed columns with a large number of missing values.
5. Dropped remaining rows containing null values.
6. Selected pollutant columns as input features.
7. Selected AQI as the target variable.
8. Split dataset into training and testing sets (80:20 ratio).

### Final Dataset

* Original Records: 36,107
* Final Records After Cleaning: 30,224

---

## Exploratory Data Analysis

A correlation heatmap was generated to understand relationships between pollutants and AQI.

Key observations:

* PM2.5 showed strong positive correlation with AQI.
* PM10 also exhibited significant influence on AQI.
* Gaseous pollutants such as NO2, NOx, and CO contributed to AQI prediction.
* Certain features had weaker correlations and higher missing values.

---

## Machine Learning Models

### 1. Linear Regression

Linear Regression was used as a baseline model.

#### Workflow

* Standardized features using StandardScaler.
* Trained Linear Regression model.
* Generated predictions on test data.

### 2. Random Forest Regressor

Random Forest was used to capture non-linear relationships between pollutants and AQI.

#### Hyperparameters

* n_estimators = 400
* max_depth = 20
* min_samples_split = 5
* random_state = 42

---

## Model Evaluation Metrics

The following metrics were used:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

### Results

| Model             | MAE   | RMSE  | R² Score |
| ----------------- | ----- | ----- | -------- |
| Linear Regression | 37.78 | 50.53 | 0.8486   |
| Random Forest     | 24.71 | 37.23 | 0.9178   |

---

## Result Analysis

### Linear Regression

Advantages:

* Simple and interpretable.
* Fast training and prediction.

Limitations:

* Assumes linear relationships.
* Lower prediction accuracy.

### Random Forest

Advantages:

* Captures complex patterns.
* Handles non-linear relationships effectively.
* Achieved highest prediction accuracy.

Limitations:

* Higher computational cost.
* Less interpretable compared to Linear Regression.

### Best Model

Random Forest Regressor achieved the best performance with:

* MAE = 24.71
* RMSE = 37.23
* R² = 0.9178

Therefore, Random Forest was selected as the final model.

---

## Visualizations

The project includes:

1. Correlation Heatmap
2. Actual vs Predicted AQI Scatter Plot
3. Linear Regression Prediction Plot
4. Random Forest Prediction Plot

These visualizations help evaluate model performance and feature relationships.

---

## Model Saving

The final Random Forest model was saved using Joblib.

```python
import joblib

joblib.dump(rf, "aqi_rf.pkl")
```

The saved model can be loaded later for deployment or real-time AQI prediction.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib

---

## Project Structure

```text
AQI-Prediction/
│
├── final_dataset.csv
├── AQI_Prediction.ipynb
├── aqi_rf.pkl
├── README.md
│
└── outputs/
    ├── heatmap.png
    ├── lr_prediction.png
    └── rf_prediction.png
```

---

## Future Improvements

* Implement XGBoost and Gradient Boosting models.
* Perform hyperparameter tuning using GridSearchCV.
* Deploy the model using Flask or Streamlit.
* Integrate real-time air quality APIs.
* Develop a web dashboard for AQI forecasting.

---

## Conclusion

This project successfully predicts Air Quality Index (AQI) using machine learning techniques. After comparing multiple models, Random Forest Regressor achieved the best performance with an R² score of 0.9178, demonstrating its effectiveness in modeling complex relationships between air pollutants and AQI levels.

The trained model can be further deployed for real-time environmental monitoring and air quality forecasting applications.
