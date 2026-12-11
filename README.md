# Heart Disease Prediction REST API

An end-to-end machine learning project that trains a Random Forest classifier on clinical data, serves it through a Flask REST API, and deploys it to the cloud with Gunicorn and Render using GitHub-based continuous deployment.

**Live API:** https://mponline-assignment-10-zqlt.onrender.com

> **Note:** This is an educational project and is not a medical diagnostic tool.

## Overview

| Stage | Tools |
|---|---|
| Model training | scikit-learn (Random Forest), pandas, NumPy |
| Model serialization | joblib |
| API | Flask (REST, JSON) |
| Production server | Gunicorn |
| Deployment | GitHub, Render (continuous deployment) |

## Dataset

- **Source:** [Kaggle: Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Features:** 13 clinical parameters (`age`, `sex`, `cp`, `trestbps`, `chol`, `fbs`, `restecg`, `thalach`, `exang`, `oldpeak`, `slope`, `ca`, `thal`)
- **Target:** presence of heart disease (1) or absence (0)

## Repository Structure

```
Heart-Disease-Deployment/
├── heart.csv           # dataset
├── train_model.py      # training and model serialization
├── app.py              # Flask REST API
├── model.pkl           # trained model
├── requirements.txt    # pinned dependencies
├── .gitignore
└── README.md
```

## Methodology

1. **Data preparation:** loaded `heart.csv`, verified there were no missing values, and split the data 80% for training and 20% for testing.
2. **Model training:** trained a `RandomForestClassifier` on the clinical features, evaluated accuracy on the test set (`<your accuracy>`), and saved the model to `model.pkl` with `joblib`.
3. **API development:** built a Flask app with a health-check endpoint and a `POST /predict` endpoint that accepts patient parameters as JSON and returns a binary prediction.
4. **Deployment:** deployed to Render with Gunicorn as the WSGI server. Pushes to GitHub trigger automatic redeployment.

## API Reference

### `GET /`: Health check

```bash
curl https://mponline-assignment-10-zqlt.onrender.com/
```

```json
{
  "message": "Heart Disease Prediction REST API is running successfully.",
  "status": "API active"
}
```

### `POST /predict`: Predict heart disease risk

**Headers:** `Content-Type: application/json`

**Request body**

```json
{
  "age": 52,
  "sex": 1,
  "cp": 0,
  "trestbps": 125,
  "chol": 212,
  "fbs": 0,
  "restecg": 1,
  "thalach": 168,
  "exang": 0,
  "oldpeak": 1.0,
  "slope": 2,
  "ca": 2,
  "thal": 3
}
```

**Example request**

```bash
curl -X POST https://mponline-assignment-10-zqlt.onrender.com/predict \
  -H "Content-Type: application/json" \
  -d '{"age":52,"sex":1,"cp":0,"trestbps":125,"chol":212,"fbs":0,"restecg":1,"thalach":168,"exang":0,"oldpeak":1.0,"slope":2,"ca":2,"thal":3}'
```

**Response**

```json
{
  "prediction": "No Heart Disease Detected",
  "prediction_code": 0
}
```

## Deployment Notes

Two problems came up during development and were resolved:

- **Local port conflict:** on macOS, the AirPlay Receiver service occupies port 5000, which conflicts with Flask's default port. The fix was to run the app on a different port locally.
- **Python version mismatch on Render:** Render defaulted to a newer Python version than the one used locally (3.10), which caused build errors. The fix was to pin the Python version explicitly through an environment variable.

## Key Takeaways

- A trained model only becomes useful once it is wrapped in an interface others can call. Serializing the model and serving it behind a REST API separates training from inference.
- Pinned dependencies and an explicit runtime version keep local and production environments consistent.
- Connecting GitHub to Render gives automatic redeployment on every push.

## Limitations

- **Educational use only:** the model is trained on a small public dataset and is not clinically validated.
- **Cold starts:** if the service runs on a free hosting tier, the first request after a period of inactivity may be slow while the instance wakes up.

## Future Work

- Add input validation and clear error messages for missing or out-of-range fields.
- Return prediction probabilities in addition to the class label.
- Add automated tests and a GitHub Actions CI pipeline.
- Containerize the app with Docker.
- Add logging and basic monitoring.

## How to Run Locally

```bash
git clone <https://github.com/itishacodes/Heart-Disease-Prediction-REST-API-Cloud-Deployment>
cd Heart-Disease-Deployment
pip install -r requirements.txt
python train_model.py     # trains and saves model.pkl
python app.py             # starts the API locally
```

For a production-style run: `gunicorn app:app`
