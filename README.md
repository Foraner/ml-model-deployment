# ML Model Deployment with Flask API

Demonstrates the full machine learning lifecycle, from training to saving the model to serving it through an API. The focus isn't on model accuracy but on operationalizing models so they can serve real-time predictions outside of a notebook.

## Tools
- Python (Pandas, NumPy, Scikit-learn)
- Flask (REST API)
- Pickle (model serialization)

## What's Inside

**Titanic Survival Prediction:** Trained a logistic regression model on passenger features (age, sex, class), saved it with pickle, and loaded it back to make predictions without retraining. Example: a 30-year-old first-class woman returned a 92.8% survival probability.

**Sentiment Analysis Pipeline:** Built a CountVectorizer + Logistic Regression pipeline for text sentiment classification. Serialized the full pipeline with pickle to demonstrate that preprocessing and prediction can be packaged together.

**Cafeteria Occupancy Prediction:** Trained a Random Forest Regressor to predict cafeteria occupancy one hour ahead using time-based and rolling average features. Used three rounds of GridSearchCV for hyperparameter tuning. Serialized and served via Flask.

## Why This Matters
In production, models don't live in notebooks. They need to be saved, loaded by separate applications, and accessed through APIs. This project demonstrates that pattern:

**Train → Save with pickle → Load in Flask → Serve predictions through an API (cafeteria random forest)**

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
**Patrick Foran** | [LinkedIn](https://www.linkedin.com/in/patrickmforan) · patrickmforan@gmail.com
