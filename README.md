# ML Model Deployment with Flask API

Demonstrates the full machine learning lifecycle — from training to serialization to API deployment. The focus isn't on model accuracy but on operationalizing models so they can serve real-time predictions outside of a notebook.

## Tools
- Python (Pandas, NumPy, Scikit-learn)
- Flask (REST API)
- Pickle (model serialization)

## What's Inside

**Titanic Survival Prediction** — Trained a Logistic Regression model on passenger features (age, sex, class), serialized it with pickle, and deployed it as a Flask REST API that accepts JSON input and returns survival probabilities. A 30-year-old first-class female returned a 92.8% survival probability.

**Sentiment Analysis Pipeline** — Built a CountVectorizer + Logistic Regression pipeline for text sentiment classification. Serialized the full pipeline with pickle to demonstrate that preprocessing and prediction can be packaged together.

**Cafeteria Occupancy Prediction** — Trained a Random Forest Regressor to predict cafeteria occupancy one hour ahead using time-based and rolling average features. Used three rounds of GridSearchCV for hyperparameter tuning. Serialized and served via Flask.

## Why This Matters
In production, models don't live in notebooks. They need to be saved, loaded by separate applications, and accessed through APIs. This project demonstrates that pattern:

**Train → Serialize with Pickle → Load in Flask → Serve predictions via API**

This is a small-scale version of the same deployment pattern used with Docker, Kubernetes, and cloud services in production environments.

## How to Run
1. Clone this repo
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Flask app:
   ```bash
   python app.py
   ```
4. Send a request to the API endpoint to get predictions

---
**Patrick Foran** — [LinkedIn](https://www.linkedin.com/in/patrickmforan) · patrickmforan@gmail.com
