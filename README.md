# Kelowna Daily Temperature Prediction Using Multiple Linear Regression

**ENGR 418 — Self-Defined Machine Learning Project**

## 1. Project Overview

This project develops a machine learning approach to predict the daily mean temperature in Kelowna, British Columbia, Canada, using historical weather data.

Temperature prediction is important for agriculture, transportation, and daily planning. However, temperature is influenced by seasonal changes, humidity, wind speed, and extreme weather events.

The main objective of this project is to investigate whether adding seasonal features improves the accuracy of multiple linear regression.

Two models were developed:

- **Model A:** Multiple linear regression using four historical weather features.
- **Model B:** Multiple linear regression using the same four features plus two seasonal features generated using sine and cosine functions.

Both models were trained and evaluated using the same datasets to provide a fair comparison.

## 2. Dataset

Historical weather data were collected from the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api).

| Property | Description |
|---|---|
| Location | Kelowna, British Columbia, Canada |
| Date range | January 1, 2010 – November 17, 2026 |
| Total records | 6,165 |
| Prediction target | Daily mean temperature (°C) |
| Additional variables | Relative humidity and maximum wind speed |
| Data frequency | Daily |

The data were processed using Python and Pandas.

## 3. Methodology

The project follows four main steps.

### Step 1: Data Preprocessing

The dataset was sorted chronologically and divided into training and testing sets using an 80/20 split.

The Interquartile Range (IQR) method was applied separately to each month of the training dataset to identify extreme temperature values.

The IQR boundaries were calculated as:


$$
IQR = Q_3 - Q_1
$$

$$
Lower = Q_1 - 1.5 \times IQR
$$

$$
Upper = Q_3 + 1.5 \times IQR
$$


A total of 110 outliers were removed from the training data.

After preprocessing:

- Training samples: 4,529
- Testing samples: 1,160

The testing dataset was kept unchanged.

This approach was intended to reduce the influence of unusual temperature observations during model training. However, the IQR method does not identify the specific causes of extreme temperatures.

### Step 2: Feature Engineering

Feature engineering was used to create meaningful input variables from historical weather data.

**Model A — Four Features**

| Feature | Description |
|---|---|
| X1 | Historical average temperature for the same calendar day |
| X2 | Historical average relative humidity for the same calendar day |
| X3 | Historical average daily maximum wind speed for the same calendar day |
| X4 | Historical average temperature for the corresponding month |

These features were calculated using historical observations.

**Model B — Six Features**

Model B includes all four features from Model A and two additional seasonal features.

$$
X_5 = \sin\left(\frac{2\pi d}{365.25}\right)
$$

$$
X_6 = \cos\left(\frac{2\pi d}{365.25}\right)
$$

where \(d\) represents the day of the year.

These features represent the annual seasonal cycle and help the model understand the relationship between different times of the year.

### Step 3: Model Training

Both models were developed using the `LinearRegression` function from Scikit-learn.

Model A:


$$
\hat{Y} = b_0 + b_1X_1 + b_2X_2 + b_3X_3 + b_4X_4
$$


Model B:

$$
\hat{Y} = b_0 + \sum_{i=1}^{6} b_i X_i
$$

Here, \(\hat{Y}\) represents the predicted daily mean temperature, \(b_0\) is the intercept, and \(b_i\) represents the regression coefficients learned during training.

Both models used the same training and testing datasets.

### Step 4: Model Evaluation

Four evaluation metrics were used:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

RMSE was used as the primary metric for selecting the final model. A lower RMSE indicates better prediction accuracy.

## 4. Experimental Results

The following table summarizes the performance of both models on the testing dataset.

| Metric | Model A | Model B |
|---|---:|---:|
| MAE (°C) | 2.6381 | 2.5374 |
| MSE (°C²) | 11.0353 | 10.4492 |
| RMSE (°C) | 3.3219 | 3.2325 |
| R² | 0.8613 | 0.8687 |

### Key Findings

**1. Model B achieved better prediction accuracy.**

Model B reduced RMSE from 3.3219°C to 3.2325°C, representing an improvement of approximately 2.69%.

**2. Seasonal features improved model performance.**

Adding sine and cosine features provided a small improvement across all four evaluation metrics.

**3. Both models captured seasonal temperature patterns.**

The predicted temperatures generally followed the annual temperature cycle, including warmer summers and colder winters.

**4. Extreme temperatures remained difficult to predict.**

Both models showed larger prediction errors during unusual temperature events. This indicates that historical seasonal patterns alone are insufficient to predict sudden temperature changes accurately.

## 5. Example Temperature Prediction

The models were used to estimate the daily mean temperature for July 8, 2027.

| Model | Predicted Temperature |
|---|---:|
| Model A | 24.01°C |
| Model B | 23.20°C |

**Selected prediction: 23.20°C (Model B)**

Model B was selected because it achieved a lower testing RMSE.

This result is an estimate based on historical weather patterns rather than a real-time weather forecast.

## 6. Technologies and Libraries

The project was developed in Python using the following tools:

| Tool | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab / Jupyter Notebook | Development and execution |
| Pandas | Data processing and feature engineering |
| NumPy | Numerical calculations |
| Scikit-learn | Regression modeling and evaluation |
| Matplotlib | Data visualization |
| Requests | Weather API data retrieval |
| Open-Meteo API | Historical weather data |

## 7. Installation and Usage

### Option A: Run Using Google Colab

Google Colab is the recommended environment for running this project.

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload the project's `.ipynb` file.
4. Connect to the Python runtime.
5. Run the notebook cells in order using **Runtime → Run all**.
6. Review the generated model performance metrics and visualizations.
7. Use the date prediction section to enter a target date and generate a temperature estimate.

An internet connection is required when downloading historical weather data from Open-Meteo.

### Option B: Run Locally

Install Python 3 and Jupyter Notebook.

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn requests notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project `.ipynb` file and run the cells sequentially.

### Expected Outputs

Running the notebook should generate:

- Processed historical weather features
- Trained Model A and Model B
- Model evaluation metrics
- Actual versus predicted temperature visualization
- Model performance comparison
- A predicted daily mean temperature for the selected date

## 8. Limitations

Although both models successfully captured general seasonal temperature patterns, several limitations remain.

First, the models mainly rely on historical weather averages rather than real-time atmospheric conditions.

Second, sudden temperature changes and extreme weather events are difficult to predict using these features.

Third, the models were developed using weather data from Kelowna only. Their performance in other geographical locations has not been evaluated.

Finally, the improvement achieved by Model B was relatively small, suggesting that additional features or more advanced models may be necessary for further improvements.

## 9. Future Work

Future improvements could include:

- Adding atmospheric pressure, precipitation, and other weather variables.
- Comparing multiple linear regression with Random Forest and other machine learning algorithms.
- Investigating additional feature engineering techniques.
- Evaluating model performance across different seasons and extreme temperature events.
- Testing the approach using weather datasets from other Canadian cities.

## 10. Project Skills Demonstrated

This project demonstrates practical experience in:

- Collecting data from a public API
- Cleaning and preprocessing time-series data
- Detecting statistical outliers
- Engineering historical and cyclical features
- Training multiple linear regression models
- Evaluating models using quantitative performance metrics
- Visualizing and interpreting machine learning results
- Documenting a reproducible Python-based machine learning workflow

## 11. References

[1] M. Holmstrom, D. Liu, and C. Vo, “Machine Learning Applied to Weather Forecasting,” Stanford University, 2016.

[2] Open-Meteo, “Historical Weather API.”  
https://open-meteo.com/en/docs/historical-weather-api

[3] Scikit-learn Developers, “LinearRegression.”  
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html

[4] Scikit-learn Developers, “Mean Squared Error.”  
https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_squared_error.html

[5] Scikit-learn Developers, “Cyclical Feature Engineering.”  
https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html

---

**Course:** ENGR 418 — Self-Defined Machine Learning Project

**Project Type:** Temperature Prediction / Regression / Feature Engineering
