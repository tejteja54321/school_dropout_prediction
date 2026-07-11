# school_dropout_prediction

# 🎓 Intelligent Student Dropout Prediction using Explainable Hybrid Ensemble Machine Learning

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Flask](https://img.shields.io/badge/Flask-Web%20Application-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Ensemble-orange)
![XAI](https://img.shields.io/badge/Explainable-AI-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

---
<p align="center">
  <img src="screenshots/homepage.png" alt="AI Movie Recommendation System Home" width="100%">
</p>

<p align="center">
  <img src="screenshots/demo.gif" width="100%">
</p>
## 📖 Overview

Student dropout is one of the major challenges faced by educational institutions worldwide. Early identification of students at risk enables institutions to provide timely academic interventions, improve retention rates, and enhance overall educational outcomes.

This project proposes an **Explainable Hybrid Ensemble Machine Learning Framework** that combines advanced preprocessing, feature engineering, hyperparameter optimization, ensemble learning, and Explainable Artificial Intelligence (XAI) to accurately predict student dropout risk.

Unlike traditional machine learning models, the proposed system integrates multiple powerful algorithms into a stacking ensemble while providing transparent explanations using SHAP.

---

# 🚀 Key Features

- Advanced Feature Engineering
- Data Preprocessing Pipeline
- SMOTE for Class Imbalance Handling
- Optuna Hyperparameter Optimization
- Stacking Ensemble Learning
- Explainable AI using SHAP
- Interactive 3D Visual Analytics
- Flask Web Application
- Real-Time Student Risk Prediction
- Interactive Architecture Visualization
- Professional Dashboard
- Research-Oriented Implementation

---

# 🏗 Proposed Architecture

The proposed framework consists of the following stages:

```
Student Dataset
       │
       ▼
Data Cleaning
       │
       ▼
Feature Engineering
       │
       ▼
Preprocessing
(Standardization + One Hot Encoding)
       │
       ▼
SMOTE Oversampling
       │
       ▼
Optuna Hyperparameter Optimization
       │
       ▼
Stacking Ensemble
│
├── XGBoost
├── Random Forest
├── CatBoost
└── LightGBM
       │
       ▼
Logistic Regression Meta Learner
       │
       ▼
Prediction
       │
       ▼
SHAP Explainability
       │
       ▼
Risk Analysis
       │
       ▼
Interactive Visualizations
```

---

# 🤖 Machine Learning Models

### Base Learners

- XGBoost
- Random Forest
- CatBoost
- LightGBM

### Meta Learner

- Logistic Regression

### Explainability

- SHAP (SHapley Additive Explanations)

### Optimization

- Optuna

### Data Balancing

- SMOTE

---

# 📊 Performance

| Metric | Score |
|---------|--------|
| Accuracy | **98.07%** |
| F1 Score | **99.06%** |
| ROC-AUC | **97.13%** |

---

# 📈 Visual Analytics

The project includes more than **40 advanced visualizations**, including:

- Correlation Analysis
- Interactive 3D Scatter Plots
- Parallel Coordinates
- Violin Plots
- Radar Charts
- Polar Charts
- Density Analysis
- PCA Visualization
- Feature Relationships
- Student Risk Distribution
- SHAP Summary Plot
- SHAP Feature Importance
- ROC Curve
- Precision-Recall Curve
- Confusion Matrix
- Feature Importance
- Interactive Architecture Diagram

---

# 🧠 Explainable AI

Model interpretability is achieved using **SHAP**, allowing users to understand:

- Feature importance
- Individual prediction explanations
- Positive and negative feature contributions
- Global model behavior

This improves transparency and trust in AI-assisted educational decision making.

---

# 🌐 Web Application

The project includes a Flask-based web application with:

### Home Page

- Project Overview
- Research Abstract
- Navigation Dashboard

### User Authentication

- Registration
- Login

### Prediction Module

Users can enter student academic and behavioral information to receive:

- Dropout Prediction
- Probability Score
- Risk Level
- Student Condition

### Analytics

- Interactive Charts
- Model Performance
- Architecture Visualization

---

# 📂 Project Structure

```
Student-Dropout-Prediction/
│
├── app.py
├── Dropout.csv
├── advanced_dropout_model2.pkl
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── predict.html
│   ├── result.html
│   ├── charts.html
│   ├── architecture.html
│   └── performance.html
│
├── static/
│   ├── css/
│   ├── js/
│   ├── img/
│   └── plots/
│
├── notebooks/
│
└── README.md
```

---

# 🛠 Technologies Used

## Programming

- Python
- HTML5
- CSS3
- JavaScript

## Machine Learning

- Scikit-Learn
- XGBoost
- CatBoost
- LightGBM
- Optuna
- SHAP
- Imbalanced-Learn

## Visualization

- Plotly
- Matplotlib
- Seaborn

## Backend

- Flask

## Database

- MySQL

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/student-dropout-prediction.git
```

Move into the project directory

```bash
cd student-dropout-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Open your browser

```
http://127.0.0.1:5000
```

---

# 🎯 Prediction Workflow

```
User Input
      │
      ▼
Feature Engineering
      │
      ▼
Preprocessing
      │
      ▼
SMOTE
      │
      ▼
Stacking Ensemble
      │
      ▼
Prediction Probability
      │
      ▼
Risk Classification
      │
      ▼
SHAP Explanation
      │
      ▼
Visualization Dashboard
```

---

# 📸 Screenshots

Add screenshots here after uploading them.

Example:

```
Home Page

Prediction Dashboard

Result Page

Charts

Architecture

Performance
```

---

# 📚 Research Contributions

✔ Hybrid Stacking Ensemble Learning

✔ Explainable Artificial Intelligence

✔ Hyperparameter Optimization using Optuna

✔ Class Imbalance Handling with SMOTE

✔ Advanced Feature Engineering

✔ Interactive 3D Data Visualization

✔ Research-Oriented Web Dashboard

✔ Real-Time Student Dropout Prediction

---

# 📌 Future Improvements

- Deep Learning Models
- Graph Neural Networks
- Transformer-based Prediction
- Federated Learning
- Cloud Deployment
- REST API
- Mobile Application
- Real-Time Institutional Dashboard

---

# 👨‍💻 Author

**Teja**

AI & Machine Learning Developer

Python | Machine Learning | Deep Learning | Explainable AI | NLP | LLM | RAG

---

# ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates future development.

---

# 📄 License

This project is released under the MIT License.
