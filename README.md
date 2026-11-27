# MindCare AI: Mental Health Score Prediction System

> A student wellbeing dashboard that uses machine learning to estimate a wellbeing score (out of 10) from everyday habits such as sleep, stress, study time, and social media use.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![Deployed on Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?logo=render&logoColor=white)](https://mindcare-ai-dashboard.onrender.com/)

**Live demo:** https://mindcare-ai-dashboard.onrender.com/

> **Note:** The app runs on Render's free tier, so the first load after a period of inactivity can take 30 to 60 seconds while the server wakes up.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [How It Works](#how-it-works)
4. [Dataset](#dataset)
5. [Model Performance](#model-performance)
6. [Tech Stack](#tech-stack)
7. [Project Structure](#project-structure)
8. [Local Setup](#local-setup)
9. [API Reference](#api-reference)
10. [Deployment](#deployment)
11. [Disclaimer](#disclaimer)
12. [Future Improvements](#future-improvements)
13. [Author](#author)

---

## Overview

Students often juggle study pressure, poor sleep, and heavy screen time without noticing how these habits add up. **MindCare AI** takes a short check-in form and returns an instant, machine-learning-based wellbeing estimate, so students can reflect on their daily balance.

The project covers the full ML workflow: data cleaning, feature engineering, model training and comparison, serving the model through a REST API, and a web dashboard deployed to the cloud.

---

## Features

- **12-question check-in form** covering personal details, digital habits, and daily balance
- **Instant wellbeing score** out of 10, returned by a trained ML model
- **FastAPI REST API** with automatic request validation (Pydantic) and interactive Swagger docs
- **Clean, responsive dashboard** with light, friendly design
- **Privacy-minded**: inputs are used only to generate the estimate
- **Cloud deployed** on Render

---

## How It Works

```
User fills check-in form
        |
        v
Frontend sends JSON to FastAPI  -->  Pydantic validates the input
        |
        v
Preprocessing (encoding + scaling, same pipeline as training)
        |
        v
Trained ML model predicts wellbeing score
        |
        v
Score (0 to 10) returned and shown on the dashboard
```

### Input features

| Group | Inputs |
|---|---|
| About you | Age, Gender, Country, Academic level (High School / Undergraduate / Graduate) |
| Digital habits | Most used platform, Purpose of use, Daily social media use (hours), Daily phone unlocks |
| Daily balance | Study time (hours/day), Physical activity (hours/day), Sleep (hours/night), Stress level (Low / Medium / High / Very High) |

---

## Dataset

- **Size:** 5,000 records
- **Source:** [add dataset name and link, or state "synthetic" if generated]
- **Target:** wellbeing score (0 to 10)
- **Split:** 80% training (4,000) / 20% testing (1,000)

Preprocessing steps:
1. Removed duplicates and handled missing values
2. Encoded categorical features (gender, country, platform, purpose, academic level, stress level)
3. Scaled numerical features
4. Split into train and test sets

---

## Model Performance

Models trained and compared on the 1,000-record test set:

| Model | R² | MAE |
|---|---|---|
| Linear Regression | [fill in] | [fill in] |
| Random Forest | [fill in] | [fill in] |
| [Another model] | [fill in] | [fill in] |

**Selected model:** [model name], chosen for its best test-set performance. Metrics come from `sklearn.metrics` on the held-out test data.

> If your task is classification instead of regression, replace R² and MAE with Accuracy and F1-score.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.10+ |
| ML | scikit-learn, Pandas, NumPy, joblib |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render |

---

## Project Structure

> Adjust this to match your actual folders.

```
mindcare/
├── app/
│   ├── main.py            # FastAPI app and routes
│   ├── schemas.py         # Pydantic request/response models
│   └── model/
│       └── model.joblib   # Trained model + preprocessing
├── static/                # CSS, JS, assets
├── templates/             # HTML dashboard
├── notebooks/
│   └── training.ipynb     # EDA, preprocessing, model training
├── data/
│   └── dataset.csv
├── requirements.txt
└── README.md
```

---

## Local Setup

### Prerequisites
- Python 3.10 or higher
- Git

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Create and activate a virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
uvicorn app.main:app --reload
```

The app will be available at **http://127.0.0.1:8000**
Interactive API docs (Swagger UI): **http://127.0.0.1:8000/docs**

---

## API Reference

> Replace with your real routes. Open `/docs` on your deployed app to see the full list.

### `POST /predict`

Returns a wellbeing score for the submitted profile.

**Request body**

```json
{
  "age": 21,
  "gender": "Female",
  "country": "India",
  "academic_level": "Undergraduate",
  "platform": "Instagram",
  "purpose": "Entertainment",
  "social_media_hours": 4.5,
  "phone_unlocks": 80,
  "study_hours": 3,
  "physical_activity_hours": 1,
  "sleep_hours": 6.5,
  "stress_level": "Medium"
}
```

**Response**

```json
{
  "score": 6.8
}
```

*(Field names and response shape above are examples. Match them to your `schemas.py`.)*

---

## Deployment

The app is deployed as a web service on **Render**.

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

---

## Disclaimer

MindCare AI is a student project built for learning and reflection. The score is an **AI-generated estimate for informational purposes only** and is **not a clinical diagnosis**. It is not a substitute for professional mental health advice. If you are struggling, please reach out to a qualified professional or someone you trust.

---

## Future Improvements

- Add charts and score history to track wellbeing over time
- Personalized wellness tips based on the highest-impact habits
- Model explainability (feature importance or SHAP) to show what drives the score
- Authentication and saved check-ins
- Docker support and CI with automated tests

---

## Author

**Ritik Raj**

Built with care as a student wellbeing project.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
