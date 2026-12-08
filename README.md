# Titanic Survival Prediction Application

A machine learning application that predicts whether a Titanic passenger would have survived, based on details like class, sex, age, family size, fare and port of embarkation.

## Live links
- **Frontend (Streamlit):** https://titanic-prediction-application-o8xyw5s9rc2kfukuqjgh8l.streamlit.app/
- **API (FastAPI / Swagger UI):** https://titanic-prediction-application.onrender.com/docs

Note: the API runs on Render's free tier, so the first request after a period of inactivity may take about a minute.

## How it works
- `backend/` contains a FastAPI app that loads a trained scikit-learn pipeline (`models/titanic_pipeline.pkl`) and exposes a `POST /predict` endpoint.
- `frontend/` contains a Streamlit app with a form that sends passenger data to the deployed API and shows the prediction.

## Run locally
**Backend**
    cd backend
    pip install -r requirements.txt
    uvicorn main:app --reload

**Frontend** (set `API_URL` in a `.env` file, e.g. `API_URL=http://127.0.0.1:8000`)
    cd frontend
    pip install -r requirements.txt
    streamlit run app.py

## Tech stack
Python, scikit-learn, FastAPI, Streamlit, Render, Streamlit Community Cloud
