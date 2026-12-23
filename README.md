# Smart Agriculture MLOps Project

A FastAPI backend and React frontend that use machine learning models for farming decisions.

## Features
- Crop recommendation: `POST /api/crop/recommend`
- Fertilizer recommendation: `POST /api/fertilizer/predict`
- Irrigation need prediction: `POST /api/irrigation/predict`
- Crop price prediction: `POST /api/price/predict`
- Crop yield prediction: `POST /api/yield/predict`
- Weather information: `/api/weather` (OpenWeather API)

## Tech Stack
Python, FastAPI, scikit-learn, pandas, NumPy, joblib, Uvicorn, React, Vite

## Project Structure
- `backend/app/api/routes/` : API endpoints
- `backend/app/models/` : trained models
- `frontend/` : React app
- `data/` : datasets

## Run the Backend
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload
```
For weather, copy `backend/.env.example` to `backend/.env` and add your `OPENWEATHER_API_KEY`.

API docs: http://127.0.0.1:8000/docs

## Run the Frontend
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173 (keep the backend running).