# Calories Burnt Prediction

A machine learning project that predicts the number of calories burned during exercise using regression models based on personal characteristics and exercise parameters.

## Overview

This project analyzes exercise and calorie data to build predictive models that can estimate calories burned during physical activities. The project compares two regression approaches: XGBoost Regressor and Linear Regression, using various personal and exercise-related features.

## Dataset

The project uses two CSV files that are merged based on User_ID:

- `exercise.csv`: Contains exercise and personal data
- `calories.csv`: Contains calorie burn information


### Dataset Statistics:

- **Total Records**: 15,000 users
- **Features**: 8 input features + 1 target variable


### Input Features:

- **User_ID**: Unique identifier for each user
- **Gender**: Gender (0 = male, 1 = female)
- **Age**: Age in years (20-79)
- **Height**: Height in cm (123-222)
- **Weight**: Weight in kg (36-132)
- **Duration**: Exercise duration in minutes (1-30)
- **Heart_Rate**: Heart rate during exercise (67-128 bpm)
- **Body_Temp**: Body temperature in °C (37.1-41.5)


### Target Variable:

- **Calories**: Calories burned (1-314 calories)


## Technology Stack

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **scikit-learn**: Machine learning library
    - `train_test_split`: Data splitting
    - `LinearRegression`: Linear regression model
    - `metrics`: Model evaluation
- **XGBoost**: Gradient boosting framework
    - `XGBRegressor`: XGBoost regression model


## Model Performance

The project implements and compares two regression models:

### XGBoost Regressor

- Advanced gradient boosting algorithm
- Handles non-linear relationships effectively


### Linear Regression

- Traditional linear regression approach
- Baseline model for comparison


## Project Structure

```
calories-burnt-prediction/
├── CaloriesBurnt-Prediction.ipynb # Main Jupyter notebook
├── exercise.csv                   # Exercise and personal data
├── calories.csv                   # Calorie burn data
└── README.md                      # Project documentation
```


## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```


### Running the Project

1. Clone this repository
2. Ensure `exercise.csv` and `calories.csv` are in the project directory
3. Open and run `CaloriesBurnt-Prediction.ipynb` in Jupyter Notebook

## Key Insights

- **Age Range**: 20-79 years (average: 42.8 years)
- **Height Range**: 123-222 cm (average: 174.5 cm)
- **Weight Range**: 36-132 kg (average: 75.0 kg)
- **Duration Range**: 1-30 minutes (average: 15.5 minutes)
- **Heart Rate Range**: 67-128 bpm (average: 95.5 bpm)
- **Calorie Range**: 1-314 calories burned (average: 89.5 calories)
- Gender encoding: Male = 0, Female = 1


## Methodology

1. **Data Loading**: Import and merge exercise and calorie datasets
2. **Data Exploration**: Statistical analysis and data distribution visualization
3. **Data Preprocessing**:
    - Gender encoding (male=0, female=1)
    - Data cleaning and preparation
4. **Feature Selection**: Use all relevant features except User_ID
5. **Train-Test Split**: Split data for model training and evaluation
6. **Model Training**: Train both XGBoost and Linear Regression models
7. **Model Comparison**: Evaluate and compare model performances

## Applications

This model can be used for:

- **Fitness Apps**: Estimate calories burned during workouts
- **Health Monitoring**: Track energy expenditure
- **Exercise Planning**: Plan workouts based on calorie goals
- **Wearable Devices**: Improve calorie estimation accuracy
- **Nutrition Planning**: Balance calorie intake with expenditure


## Future Improvements

- Feature engineering (BMI calculation, intensity zones)
- Hyperparameter tuning for XGBoost
- Cross-validation for robust evaluation
- Additional algorithms (Random Forest, Neural Networks)
- Feature importance analysis
- Model interpretability enhancements
- Integration with real-time data streams
- Exercise type classification integration


## Usage

The trained models can predict calories burned for new users by providing their personal characteristics and exercise parameters. This tool can assist fitness enthusiasts, trainers, and health applications in accurate calorie estimation.

## License

This project is for educational and research purposes.

*Note: This model provides estimates based on the training data and should be used as a general guide. Individual metabolic rates may vary, and for precise medical or fitness advice, consult healthcare professionals.*

<div style="text-align: center">⁂</div>

[^1]: CaloriesBurnt-Prediction.ipynb

