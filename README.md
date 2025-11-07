# Research-Paper-II
Deep learning-based framework for intelligent wind power forecasting and adaptive energy scheduling using LSTMs.

# Intelligent Wind Power Forecasting and Demand-Responsive Power Scheduling Using LSTMs

This repository contains research and implementation for a deep learning-based system designed to forecast wind power generation and optimize energy scheduling using LSTM networks.

## 📘 Abstract
Wind power forecasting is crucial for ensuring grid stability and sustainable energy distribution. This study proposes a Long Short-Term Memory (LSTM) model achieving **96.6% accuracy (MSE: 58037.35)**, outperforming Random Forest, SVR, and Linear Regression models. A dynamic scheduling algorithm is introduced to balance renewable energy utilization and minimize fossil fuel dependence.

## 🧠 Models Implemented
- Multiple Linear Regression  
- Support Vector Regression (SVR)  
- Random Forest Regressor  
- Long Short-Term Memory (LSTM)  

## ⚙️ Methodology
1. Data preprocessing from the SCADA wind turbine dataset.  
2. Feature correlation and visualization.  
3. Model training, evaluation, and error metric comparison.  
4. Adaptive power scheduling algorithm implementation.

## 📈 Results
| Model | MAE | MSE | R² |
|--------|-----|-----|----|
| Random Forest | 153.22 | 107244.63 | 0.930 |
| SVR | 132.15 | 78189.16 | 0.948 |
| Linear Regression | 335.76 | 218969.45 | 0.853 |
| LSTM | 136.58 | **58037.35** | **0.966** |

## 📊 Dataset
[Wind Turbine SCADA Dataset – Kaggle](https://www.kaggle.com/datasets/berkerisen/wind-turbine-scada-dataset)

## 📜 License
MIT License © Ritik Nehra, KR Pranav Raja, and Karthika S K

