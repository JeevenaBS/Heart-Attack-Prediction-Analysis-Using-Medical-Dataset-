**Heart Attack Prediction using Machine Learning**
**Overview**
This project predicts the risk of heart attack using Machine Learning algorithms based on patient medical data. The best-performing model is deployed using Flask and Docker.
**Technologies Used**
Python
Pandas, NumPy
Scikit-learn
Flask
Docker
**Files**
app.py - Flask application
heart_attack_model.pkl - Trained ML model
Medicaldataset.csv - Dataset
Dockerfile - Docker configuration
requirements.txt - Project dependencies
HeartAttackPrediction.ipynb - Model development notebook
**Run with Docker**
docker build -t heartattack-project .
docker run -p 8000:8000 heartattack-project
