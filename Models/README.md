# Trained Models

This folder contains the trained Random Forest models and their corresponding StandardScaler files.


# Trained Machine Learning Models

This folder contains the trained models and their corresponding feature scaler files used in the Smart Irrigation project.

## Files

| File | Description |
|---|---|
| `random_forest_model.pkl` | Random Forest model trained using the random train-test split |
| `scaler.pkl` | StandardScaler corresponding to the random-split model |
| `final_chronological_model.pkl` | Random Forest model trained using chronological data splitting |
| `final_chronological_scaler.pkl` | StandardScaler corresponding to the chronological model |

## Usage

Load the appropriate model and its matching scaler together using Joblib.

The chronological model should be used with `final_chronological_scaler.pkl`.
