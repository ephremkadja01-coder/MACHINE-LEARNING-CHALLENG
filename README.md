This repository contains my work for a Machine Learning competition focused on network intrusion detection using the UNSW-NB15 dataset. The objective is to build a robust classification model capable of distinguishing normal network traffic from malicious activities while maximizing the Macro F1-Score.

The UNSW-NB15 dataset was developed by the Australian Centre for Cyber Security (ACCS) and contains modern network traffic with both legitimate activities and nine categories of cyberattacks. It includes 49 network flow features extracted from over 2.5 million records, making it a challenging benchmark for intrusion detection systems.

🎯 Project Goals

Perform in-depth exploratory data analysis (EDA)
Handle class imbalance and overlapping attack classes
Engineer meaningful features from network traffic
Train and optimize machine learning models
Evaluate performance using Macro F1-Score
Develop a competitive intrusion detection system (IDS)

📊 Dataset

Dataset: UNSW-NB15
Task: Multi-class Classification
Features: 49 network traffic features
Attack Categories:
Fuzzers
Analysis
Backdoors
DoS
Exploits
Generic
Reconnaissance
Shellcode
Worms
Normal Traffic

🔬 Workflow

Data Cleaning & Preprocessing
Exploratory Data Analysis
Feature Engineering
Feature Selection
Model Training
Hyperparameter Optimization
Error Analysis
Ensemble Learning

🛠️ Models Explored

CatBoost
XGBoost
LightGBM
Random Forest
Ensemble Methods
📈 Evaluation Metric

The competition is evaluated using Macro F1-Score, which provides equal importance to all classes and is particularly suitable for imbalanced cybersecurity datasets.

🚀 Objective

Achieve a high-performing and generalizable intrusion detection model capable of accurately identifying multiple attack categories in realistic network environments.
