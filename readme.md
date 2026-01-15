# Customer Churn Prediction System

An end-to-end Machine Learning application that predicts whether a customer is likely to churn based on demographic, service, and billing information.  
The project covers the complete ML lifecycle — from data preprocessing and model training to deployment via REST API and Web Interface.

---

## Project Overview

Customer churn is a critical business problem in subscription-based industries.  
This project uses supervised machine learning techniques to predict customer churn and exposes the trained model through:

- A **FastAPI-based REST API** for programmatic access
- A **Flask-based Web UI** for user interaction

The system returns both:
- **Churn prediction (Yes / No)**
- **Probability score**, enabling data-driven business decisions

---

## Machine Learning Workflow

1. Data Collection & Exploration  
2. Data Cleaning and Feature Engineering  
3. Categorical Feature Encoding  
4. Numerical Feature Scaling  
5. Model Training and Hyperparameter Tuning  
6. Model Evaluation  
7. Model Serialization  
8. Backend Deployment (API + UI)

---

## Dataset

- **Dataset:** Telco Customer Churn Dataset  
- **Source:** Kaggle  
- **Target Variable:** `Churn`  
- **Feature Types:**
  - Demographic (gender, senior citizen, dependents)
  - Services (internet, phone, streaming, security)
  - Contract & Billing (contract type, payment method, charges)

---

## Tech Stack

### Programming & Libraries
- Python 3.11
- Pandas
- NumPy
- Scikit-learn
- Pickle

### Backend Frameworks
- FastAPI (REST API)
- Flask (Web Application)

### Frontend
- HTML
- Jinja2 Templates
