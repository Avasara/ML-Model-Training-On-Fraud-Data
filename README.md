# Ensemble Fraud Detection System

A machine learning project that combines multiple specialist models to detect credit card fraud with high accuracy and low false positives.

## Project Overview

Built an ensemble of 3 specialist fraud detection models that focus on different fraud patterns:
- **Time Specialist**: Detects temporal fraud patterns (when fraud occurs)
- **Amount Specialist**: Detects transaction amount patterns 
- **General Specialist**: Uses all features for overall pattern recognition

## Key Results

- **78% precision, 81% recall** on fraud detection
- **15 percentage point improvement** in precision through optimization
- **Detected 79 out of 98 actual frauds** with only 22 false positives
- **Ensemble outperformed** all individual models

## Business Impact

Reducing false positives is critical in fraud detection. Every legitimate transaction blocked costs revenue and frustrates customers. This system achieves high fraud detection rates while minimizing false alarms.

## Dataset

- **Source**: Kaggle Credit Card Fraud Detection Dataset
- **Size**: 284,807 transactions with 492 fraudulent cases (0.17% fraud rate)
- **Features**: 30 anonymized features (V1-V28, Time, Amount, Class)

## Technical Approach

1. **Data Preprocessing**: Feature engineering and train/test split
2. **Specialist Models**: 
  - Random Forest for time and amount specialists
  - Logistic Regression for general specialist
3. **Ensemble Method**: Majority voting system
4. **Optimization**: Threshold tuning to reduce false positives

## Technologies Used

- Python, Pandas, Scikit-learn
- AWS Sagemaker
- Jupyter Notebook
- Matplotlib/Seaborn for visualization

## Key Insight

**Amount-based patterns were the strongest fraud indicators** - the Amount Specialist achieved the best individual performance (79% precision, 79% recall), showing that transaction amounts contain clear fraud signals.
