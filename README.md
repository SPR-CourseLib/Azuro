# Azuro

The repository contains a React frontend and a Django REST API.

## Frontend

```powershell
cd frontend
npm install
npm run dev
```

The Vite development server proxies requests under `/api/` to Django at
`http://127.0.0.1:8000`.

## Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The health endpoint is available at `http://127.0.0.1:8000/api/health/`.
