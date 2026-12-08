<div align="center">

# 🤝 CoopSkill Connect
### *AI & LMS-Enabled Cooperative Capacity Building, ERP & Employment Ecosystem (NCCT)*

<p>
  <a href="https://frontend-mu-blond-bfrcoync7b.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_FRONTEND-Vercel-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/FastAPI_0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</p>

**Full-stack monorepo supporting cooperative training, skill assessments, attendance, verified certification, employment matching, and offline-resilient synchronization across four role-based portals.**

</div>

---

## 🏗️ Monorepo Architecture

```mermaid
flowchart TD
    FE[Next.js 16 Frontend · /admin /employer /trainer /trainee] -->|Axios + JWT| API[FastAPI Backend · SQLAlchemy 2.0]
    FE -->|i18n| I18N[frontend/src/lib/i18n.ts]
    API --> DB[(PostgreSQL · Alembic Migrations)]
    API --> AI[/api/ai · Google Gemini Advisor/]
    API --> OFF[/api/offline · Offline Sync Router/]
    API --> LIM[SlowAPI Rate Limiting & JWT Auth]
```

---

## ✨ Key Modules & Portals

| Role / Module | Capabilities |
| :--- | :--- |
| **Trainee Portal** (`/trainee/*`) | AI career/skill advisor (`ai-advisor`), skill `assessment`, `attendance`, digital `certificates`, and `employment` placement flows |
| **Trainer, Employer & Admin** | Dedicated role workspaces (`/trainer`, `/employer`, `/admin`) with Recharts analytics and program management |
| **Gemini AI Advisor** (`/api/ai`) | Personalized learning and cooperative skill guidance powered by `google-generativeai` |
| **Offline Synchronization** (`/api/offline`) | Resilient sync endpoints designed for low-connectivity training centers |
| **Multilingual Support** | Built-in localization layer (`frontend/src/lib/i18n.ts`) |

---

## 🛠️ Tech Stack

- **Backend**: Python · FastAPI 0.115 · SQLAlchemy 2.0 · PostgreSQL (`psycopg2-binary`, `asyncpg`) · Alembic · `google-generativeai` · JWT (`python-jose`, `passlib`/`bcrypt`) · SlowAPI
- **Frontend**: Next.js 16.3.5 · React 19.2.8 · TypeScript · Tailwind CSS v4 · Axios · Recharts

---

## 🚀 Local Setup

```bash
git clone https://github.com/AdeepMohamed/coopskill-connect.git
cd coopskill-connect

# Backend
cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload

# Frontend (new terminal)
cd frontend && npm install && npm run dev
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/AdeepMohamed">Adeep Mohamed P</a> • <a href="https://frontend-mu-blond-bfrcoync7b.vercel.app">Live Frontend</a></sub>
</div>
