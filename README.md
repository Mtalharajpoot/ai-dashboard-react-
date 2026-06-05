# 🧠 AI Dashboard — React + FastAPI

A full-stack AI dashboard with a **React frontend** and **Python FastAPI backend** running a real ML model. Users can input data and get live predictions with charts.

![React](https://img.shields.io/badge/React-18-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-green.svg)
![Python](https://img.shields.io/badge/Python-3.8+-yellow.svg)

---

## 🚀 Features

- React dashboard with real-time prediction UI
- FastAPI backend serving a trained ML model
- Interactive charts with Recharts
- REST API with automatic Swagger docs
- CORS-enabled for local dev

---

## 📁 Project Structure

```
ai-dashboard-react/
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # Main app
│   │   ├── components/
│   │   │   ├── PredictionForm.jsx
│   │   │   ├── ResultCard.jsx
│   │   │   └── StatsChart.jsx
│   │   └── api.js               # API calls to FastAPI
│   ├── package.json
│   └── index.html
├── backend/
│   ├── main.py                  # FastAPI app
│   ├── model.py                 # ML model loader & predictor
│   ├── train_model.py           # Train and save the model
│   ├── schemas.py               # Pydantic request/response schemas
│   └── requirements.txt
└── README.md
```

---

## ⚙️ Setup

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python train_model.py        # train & save model
uvicorn main:app --reload    # start API at http://localhost:8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev                  # start UI at http://localhost:5173
```

**API Docs:** http://localhost:8000/docs

---

## 🧰 Backend Requirements

```
fastapi>=0.104.0
uvicorn>=0.24.0
scikit-learn>=1.3.0
pandas>=2.0.0
numpy>=1.24.0
joblib>=1.3.0
pydantic>=2.0.0
```

---

## 👤 Author

**Muhammad Talha Farooq**  
Full Stack AI Developer | Python + React  
[LinkedIn](https://www.linkedin.com/in/muhammadtalha-farooq-73ab5b335)
