# Renewable Energy Production Prediction Using Machine Learning

## Project Overview

This project focuses on forecasting solar energy production using supervised machine learning regression techniques. The objective is to predict renewable energy generation based on weather-related parameters and identify the most effective regression model for accurate energy forecasting.

## Dataset

The dataset contains weather and environmental factors influencing solar power generation.

Files included:

* `Renewable.csv` – Dataset used for model training and evaluation
* `Renewable_energy.ipynb` – Complete project implementation and analysis

## Workflow

The complete implementation is documented in `Renewable_energy.ipynb`, including:

* Data Understanding
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Feature Selection
* Model Training
* Model Evaluation
* Model Comparison

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Jupyter Notebook

## Model Performance

The following regression models were evaluated:

| Model                        | R² Score  |
| ---------------------------- | --------- |
| Linear Regression (Baseline) | 0.839     |
| Multiple Linear Regression   | 0.847     |
| Decision Tree Regressor      | 0.867     |
| Random Forest Regressor      | **0.896** |

### Best Model: Random Forest Regressor

* **R² Score:** 0.8958
* **MAE:** 155.46 Wh
* **RMSE:** 338.82 Wh

The Random Forest model achieved the best predictive performance and was selected as the final model.

## Key Insights

* Global Horizontal Irradiance (GHI) was one of the strongest predictors of solar energy generation.
* Ensemble methods significantly outperformed traditional linear models.
* Feature engineering and data preprocessing improved prediction accuracy.

## How to Run

1. Clone the repository

```bash
git clone https://github.com/ishikaa7/renewable-energy-prediction---regression.git
```

2. Install required libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. Launch Jupyter Notebook

```bash
jupyter notebook
```

4. Open and run

```text
Renewable_energy.ipynb
```

## Author

**Ishika Bhute**

B.Tech Computer Engineering Student | Machine Learning Enthusiast
