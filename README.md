# Open Match 

Open Match is a web app that lets individuals/groups post and discover casual sports matches in real time.
Tech Stack: Next.js, FastAPI, PostgreSQL, Redis, WebSockets.

Map features by OpenStreetMap.

## Requirements
- OS: Windows 10+/macOS/Linux
- Docker Desktop
- Python 3.11+
- Node.js 20+

## Run Locally

### 1. Start Postgres + Redis
From the repo root:
```bash 
docker compose up -d
```

### 2. Run the backend
```bash
cd backend
python -m venv .venv
```

# Windows:
```bash
.venv\Scripts\activate
```
# macOS/Linux:
```bash
source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload --port 8000

cd frontend
npm install
npm run dev
```