# Budget Secure App (MVP)


⚠️ Status: Work in progress (MVP in progress)

## Current progress
- [x] Repo structure (frontend Expo + backend FastAPI)
- [x] API health endpoint (/health)
- [ ] Auth (JWT + password hashing)
- [ ] Transactions CRUD
- [ ] Forecast + alerts
- [ ] Deployment

## Structure
- `frontend/` Expo (React Native)
- `backend/` FastAPI

## Run

### Backend
```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npx expo start
```

## Healthcheck

* API: GET `/health` -> `{ "status": "ok" }`
