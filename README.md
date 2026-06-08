# 🌱 AgriVerse X

> **From Soil to Sale — One Intelligent Farming Brain**

**Founder:** Himanshu Manoj Deore  
**Version:** 1.0.0

---

## Overview

AgriVerse X is a production-grade, AI-powered agritech platform built for India's 140 million farmers. It combines real-time data, Llama 3 AI intelligence, and a comprehensive marketplace to take farmers from soil analysis all the way to profitable sales.

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Next.js 15, TypeScript, Tailwind CSS, ShadCN UI, Framer Motion, Zustand, React Query, Recharts, MapLibre |
| **Backend** | FastAPI, PostgreSQL, Redis, SQLAlchemy (async), Alembic, Celery |
| **AI** | Ollama + Llama 3, Tesseract OCR |
| **DevOps** | Docker, Docker Compose, GitHub Actions |

---

## Features

| Module | Description |
|--------|-------------|
| 🧪 **Soil Assistant** | AI soil analysis — NPK, pH, recommendations |
| 🛰️ **Crop Twin** | Digital twin of your crop field |
| 🔬 **Crop Doctor** | Vision AI disease and pest diagnosis |
| 🌱 **Seed Scanner** | OCR-based seed packet verification |
| ⛅ **Weather Shield** | Hyperlocal forecasts + SMS alerts |
| 💧 **Smart Irrigation** | AI-computed water schedules |
| 📊 **Market Intelligence** | Live mandi prices + sell timing |
| 🛒 **Fertilizer Marketplace** | Direct from verified dealers |
| 🚜 **Equipment Marketplace** | Buy/sell farm machinery |
| 🔧 **Rental Hub** | Rent tractors and equipment |
| 📰 **Agri News** | Curated agricultural news |
| 🎓 **Video Learning** | Farming tutorial library |
| 🎙️ **Voice Assistant** | Multilingual AI voice Q&A |

---

## Quick Start

### Prerequisites
- Docker & Docker Compose
- 8GB RAM minimum (16GB recommended for Ollama)
- GPU optional but recommended for AI

### 1. Clone and configure
```bash
git clone https://github.com/himanshu-deore/agriverse-x.git
cd agriverse-x
cp .env.example .env
# Edit .env with your configuration
```

### 2. Start all services
```bash
docker compose up -d
```

### 3. Pull the AI model
```bash
docker compose exec ollama ollama pull llama3
```

### 4. Run database migrations
```bash
docker compose exec backend alembic upgrade head
```

### 5. Access the app
- **Frontend:** http://localhost:3000
- **API Docs:** http://localhost:8000/api/docs
- **API Health:** http://localhost:8000/health

---

## Development Setup (without Docker)

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

---

## Project Structure

```
agriverse-x/
├── frontend/                # Next.js 15 app
│   └── src/
│       ├── app/             # App router pages
│       ├── components/      # UI components
│       ├── store/           # Zustand state
│       ├── lib/             # API client, utilities
│       └── types/           # TypeScript types
├── backend/                 # FastAPI app
│   └── app/
│       ├── api/v1/          # REST endpoints
│       ├── api/websockets/  # Real-time WS
│       ├── models/          # SQLAlchemy models
│       ├── ai/              # Ollama client
│       ├── tasks/           # Celery tasks
│       └── core/            # Config, security
├── nginx/                   # Reverse proxy
├── docker-compose.yml       # Full stack orchestration
└── .github/workflows/       # CI/CD pipeline
```

---

## API Endpoints

### Authentication
- `POST /api/v1/auth/register` — Register new user
- `POST /api/v1/auth/login` — Login
- `POST /api/v1/auth/refresh` — Refresh token
- `GET  /api/v1/auth/me` — Current user profile

### Soil Assistant
- `POST /api/v1/soil/analyze` — AI soil analysis
- `GET  /api/v1/soil/reports` — All soil reports
- `GET  /api/v1/soil/reports/{id}` — Single report

### WebSocket
- `WS /ws/chat/{client_id}` — Real-time AI chat

---

## License

© 2024 AgriVerse X. Built by **Himanshu Manoj Deore**.  
All rights reserved.

---

*Made with 🌿 for India's farmers*
