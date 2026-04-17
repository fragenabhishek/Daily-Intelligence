# AEDI — AI-Enhanced Daily Intelligence

> *Your world, filtered through intelligence.*

AEDI is a personal news advisor powered by two specialised AI agents that collaborate every day to deliver a briefing tailored to your life.

**Agent 1 — News Curator** scans 24+ RSS feeds, deduplicates, and ranks the day's most significant stories.

**Agent 2 — Personal Advisor** takes those stories, understands your background context, and explains what the news actually means — what to do about it now and where things are heading long-term.

Built entirely on **free-tier services**. Runs on your laptop or a $4/month VPS.

---

## Quick Start

### 1. Get a free Gemini API key

Visit [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) → **Create API key**

Free tier includes **20 requests/day** for Gemini 2.5 Flash. AEDI uses exactly **2 per briefing**.

### 2. Configure

```bash
cp .env.example .env
# Edit .env — set GEMINI_API_KEY=your_key_here
```

### 3. Start

**Windows:**
```powershell
.\start.ps1
```

**macOS / Linux:**
```bash
chmod +x start.sh && ./start.sh
```

**Manual:**
```bash
cd backend
python -m venv ../venv
../venv/Scripts/activate    # Windows
# source ../venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
uvicorn main:app --reload
```

Open **http://localhost:8000**

---

## First-time setup

1. Go to **Settings** (`/settings`)
2. Fill in your profile — career field, financial situation, topics of interest, location
3. Click **Save Profile**
4. Return to the **Dashboard** and click **Run Now**

Both agents will work for ~30–60 seconds and your first briefing will appear.

---

## Documentation

| Document | Description |
|----------|-------------|
| [System Design](docs/SYSTEM_DESIGN.md) | Full architecture, component design, data flows, tech decisions |
| [Deployment Guide](docs/DEPLOYMENT.md) | Local, Docker, VPS, Railway/Render deployment options |

---

## Project Structure

```
Beta/
├── backend/
│   ├── main.py                  # FastAPI app + all API routes
│   ├── agents/
│   │   ├── news_curator.py      # Agent 1 — News Curator
│   │   └── advisor.py           # Agent 2 — Personal Advisor
│   ├── services/
│   │   ├── news_fetcher.py      # RSS + NewsAPI fetcher
│   │   └── scheduler.py         # APScheduler daily pipeline
│   ├── models/
│   │   ├── database.py          # SQLAlchemy models
│   │   └── schemas.py           # Pydantic schemas
│   ├── config.py
│   └── requirements.txt
├── frontend/
│   ├── index.html               # Dashboard
│   ├── history.html             # Past briefings
│   ├── settings.html            # Profile + RSS feeds
│   └── static/
│       ├── css/style.css
│       └── js/app.js
├── docs/
│   ├── SYSTEM_DESIGN.md
│   └── DEPLOYMENT.md
├── .env.example
├── start.ps1                    # Windows launcher
└── start.sh                     # macOS/Linux launcher
```

---

## API Reference

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/briefing` | Latest completed briefing |
| GET | `/api/briefings` | Briefing history |
| GET | `/api/profile` | User profile |
| POST | `/api/profile` | Update user profile |
| POST | `/api/run-now` | Trigger briefing immediately |
| GET | `/api/status` | Health + run status |
| GET | `/api/feeds` | List RSS feeds |
| POST | `/api/feeds` | Add custom RSS feed |
| DELETE | `/api/feeds/{id}` | Remove a feed |
| POST | `/api/feeds/{id}/toggle` | Enable/disable a feed |

---

## Free Tier Resource Usage

| Service | Daily Usage | Free Limit |
|---------|-------------|-----------|
| Gemini 2.5 Flash | 2 calls | 20/day |
| RSS Feeds | 24 requests | Unlimited |
| NewsAPI (optional) | 1 request | 100/day |
| SQLite | ~8 KB | No limit |
