# AI & ML Based Smart Irrigation System

## ACE – AI & ML Winter Series 2026

### 1. Project Overview
This project focuses on developing a Data-Driven Smart Irrigation System using Machine Learning classification techniques. The system predicts the DC water pump status (ON/OFF) based on soil moisture resistance, ambient temperature, atmospheric humidity and time-related features.

### 2. Dataset
- **Dataset:** Smart Irrigation Project Dataset
- **Source:** [Mendeley Data](https://data.mendeley.com/datasets/krsjvfvbsk/1)
- **Version:** 1
- **File:** Smart_irrigation_project_dataset.csv
- **License:** CC BY 4.0
- **Total records:** 5,857

### 3. Data Preprocessing
The following steps were performed:
- Dataset loading and inspection.
- Missing-value and duplicate checking.
- Unique-value analysis.
- Outlier detection using the IQR method.
- Date-time conversion and feature extraction.
- Separation of input features and target variable.
- Train-test splitting.
- Feature scaling using StandardScaler.

### 4. Exploratory Data Analysis
Exploratory analysis included:
- Histograms for numerical features.
- Pump status distribution.
- Feature comparison by pump status.
- Correlation heatmap.
- Outlier analysis.

### 5. Machine Learning Models
Three classification algorithms were implemented:
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### 6. Model Evaluation

The models were evaluated using Accuracy, Precision, Recall and F1 Score.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 96.52% | 99.88% | 94.12% | 96.91% |
| Decision Tree | 100% | 100% | 100% | 100% |
| Random Forest | 100% | 100% | 100% | 100% |

A chronological train-test evaluation was also performed for the Random Forest model.

### 7. Hyperparameter Tuning
GridSearchCV with 5-fold cross-validation was used to tune the Random Forest classifier.

Best parameters:
- n_estimators: 100
- max_depth: None
- min_samples_split: 2
- min_samples_leaf: 1

### 8. Feature Importance
Soil Moisture Resistance was the most influential feature in the Random Forest model, with an importance of approximately 87.08%.

### 9. Important Observation and Limitation
The dataset shows a clear relationship between soil moisture resistance and pump status. In the observed records, pump status is OFF for resistance values below 500 Ohms and ON for values from 500 Ohms onwards.

This explains the perfect classification results obtained by the tree-based models. However, these results do not establish that the system will achieve perfect performance in real-world irrigation environments. Independent sensor and pump validation would be required.

### 10. Project Files
- Jupyter Notebook containing the implementation.
- Results folder containing model comparison, confusion matrices, feature importance and evaluation results.
- Trained model and scaler files.

### 11. Conclusion
The project demonstrates the application of supervised Machine Learning classification techniques to predict water pump status using smart irrigation sensor data. The experiments highlight the importance of data understanding, preprocessing, model evaluation and interpreting model results responsibly.
