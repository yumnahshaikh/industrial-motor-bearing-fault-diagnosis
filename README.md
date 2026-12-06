# Industrial Motor Bearing Fault Diagnosis

Machine Learning project for Industrial Induction Motor Bearing Fault Diagnosis using Logistic Regression, Decision Tree and Random Forest.

## 1. Project Overview

This project focuses on detecting bearing faults in industrial induction motors using Machine Learning classification algorithms.

The system analyzes five sensor readings to classify motor bearing conditions as either Healthy or Faulty. The objective is to support condition monitoring and help identify potential bearing failures.

## 2. Project Objective

The goal is to build a Machine Learning classification system that automatically detects bearing faults based on motor sensor data.

**Target Variable:**
- `0` – Healthy / Normal
- `1` – Bearing Wear / Faulty

## 3. Dataset Information

- **Dataset File:** `motor_bearing_fault_dataset.csv`
- **Total Records:** 45,000
- **Input Features:** 5
- **Target Column:** 1
- **Missing Values:** None
- **Duplicate Records:** None

### Input Features

| Feature | Description |
|---|---|
| `motor_temp_C` | Motor temperature in Celsius |
| `vibration_x_axis` | Motor vibration along X-axis |
| `vibration_y_axis` | Motor vibration along Y-axis |
| `current_draw_A` | Electrical current consumed by the motor |
| `acoustic_noise_dB` | Motor acoustic noise in decibels |

### Target Feature

`bearing_status`

- `0` = Healthy
- `1` = Faulty

### Class Distribution

- Healthy records: 29,277 (65.06%)
- Faulty records: 15,723 (34.94%)

## 4. Data Preprocessing

The following checks and preparation steps were performed:

- Dataset loading and inspection
- Missing value analysis
- Duplicate record checking
- Statistical analysis of sensor readings
- Feature and target selection
- Train-test splitting (80% training and 20% testing)
- Feature scaling using StandardScaler for Logistic Regression

The same train-test split and random state (42) were used across all three models for a fair comparison.

## 5. Machine Learning Models

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

All models were trained using the same training dataset and evaluated on the same unseen test dataset.

## 6. Model Performance

The models were evaluated using Accuracy, Precision, Recall, F1-Score and total prediction mistakes.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 97.58% | 98.41% | 94.59% | 0.9647 |
| Random Forest | 97.39% | 98.27% | 94.18% | 0.9618 |
| Decision Tree | 95.60% | 93.73% | 93.67% | 0.9370 |

### Best Performing Model

**Logistic Regression** achieved the best overall performance:

- Accuracy: 97.58%
- Precision: 98.41%
- Recall: 94.59%
- F1-Score: 0.9647
- Total Mistakes: 218 out of 9,000 test records

Random Forest achieved a very close second position, while Decision Tree showed comparatively lower performance.

## 7. Key Findings

- Logistic Regression achieved the highest scores across all reported evaluation metrics.
- Random Forest performed very closely to Logistic Regression.
- Decision Tree showed signs of overfitting.
- Vibration readings were among the strongest indicators of bearing faults.
- Acoustic noise was also strongly associated with faulty bearing conditions.
- Current draw was the weakest signal among the five input features.

## 8. Prediction System

Each model notebook includes a prediction tool.

Users can enter five sensor readings:
- Motor temperature
- X-axis vibration
- Y-axis vibration
- Current draw
- Acoustic noise

The model predicts whether the motor bearing is Healthy or Faulty.

## 9. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## 10. Project Structure

```text
industrial-motor-bearing-fault-diagnosis/
│
├── data/
│   └── motor_bearing_fault_dataset.csv
│
├── notebooks/
│   ├── logistic_regression.ipynb
│   ├── decision_tree.ipynb
│   └── random_forest.ipynb
│
├── reports/
│   └── Motor_Bearing_Fault_Detection_Report.pdf
│
└── README.md
```

## 11. Limitations

- The models were evaluated using a single train-test split in the notebooks.
- Decision Tree showed overfitting.
- Default model settings were used without extensive hyperparameter tuning.
- The dataset source is not described in the report.
- Real-world validation on new industrial motor data is still required.
- The models do not currently perform future failure forecasting.

## 12. Future Improvements

- Apply hyperparameter tuning.
- Add cross-validation to the notebooks.
- Improve Decision Tree generalization.
- Add visualizations such as confusion matrices and ROC curves.
- Save trained models for reuse.
- Test the models on real-world industrial sensor data.
- Explore time-based monitoring for early fault detection.

## 13. Conclusion

This project demonstrates that Machine Learning algorithms can effectively identify industrial motor bearing faults using five sensor measurements.

Logistic Regression achieved the best overall performance with 97.58% accuracy and an F1-score of 0.9647. Random Forest also delivered strong results, while Decision Tree performed comparatively lower due to overfitting.

Vibration and acoustic noise were identified as important indicators of bearing faults.

The project provides a foundation for developing Machine Learning-based industrial condition monitoring and predictive maintenance systems.

---

**Project:** Industrial Motor Bearing Fault Diagnosis  
**Report Date:** 15 October 2026
