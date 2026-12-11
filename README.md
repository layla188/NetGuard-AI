# NetGuard AI

**Intelligent Network Intrusion Detection and Explainable Threat Classification**

## Overview

NetGuard AI is a machine learning-based network intrusion detection system that analyzes network traffic and classifies it as benign or malicious.

The project uses the CIC-IDS2017 dataset to investigate network traffic patterns and develop intrusion detection models.

## Project Objectives

- Analyze network traffic data.
- Identify malicious network activities.
- Develop and compare machine learning and deep learning models.
- Evaluate model performance and computational complexity.
- Apply Explainable AI techniques to interpret predictions.
- Develop an interactive Streamlit dashboard.

## Dataset

**CIC-IDS2017 — Canadian Institute for Cybersecurity**

Official source: https://www.unb.ca/cic/datasets/ids-2017.html

The dataset is not included in this repository because of its size.

Download the MachineLearningCSV dataset and place its CSV files inside `data/raw/`.

## Repository Structure

```text
NetGuard-AI/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
├── models/
├── app/
├── reports/
│   ├── figures/
│   └── results/
├── requirements.txt
├── README.md
└── .gitignore
```

## Project Progress

- [x] Dataset understanding
- [x] Data cleaning
- [ ] Exploratory Data Analysis
- [ ] Feature engineering and selection
- [ ] Logistic Regression
- [ ] Random Forest
- [ ] XGBoost
- [ ] Multi-Layer Perceptron (MLP)
- [ ] Linear SVM
- [ ] Model comparison and evaluation
- [ ] Explainable AI (SHAP)
- [ ] Streamlit deployment

## Team

- Menna Maged Mahmoud — Data Engineering & EDA
- Layla Yasser Mostafa — ML Modeling & Optimization
- Farah Hany Mahmoud — Deep Learning & Explainable AI
- Sama El Moataz bellah Mohamed — Evaluation & App Deployment

## Technologies

Python, Pandas, NumPy, Scikit-learn, XGBoost, TensorFlow/Keras, SHAP, Matplotlib, Seaborn, Streamlit.

## Status

Academic Machine Learning Course Project — In Progress.