# Ágora — Academic AI Copilot

[Leer en Español](README.es.md)

**Ágora** is a web and mobile Progressive Web App (PWA) designed to organize university coursework from Google Classroom and provide guided, Socratic study assistance without giving away direct answers.

- **Live Demo:** [https://agora-app-leox.onrender.com](https://agora-app-leox.onrender.com)  
  *(Click **Modo de Prueba / Demo** on the welcome screen to explore a full sample engineering semester immediately without signing in with a Google account.)*

---

## Problem Statement

University students frequently manage coursework across multiple Google Classroom courses where assignment instructions, grading rubrics, and problem sets are buried inside separate PDF or Word attachments. At the same time, generic AI chat tools tend to output complete solutions that encourage copying rather than understanding.

Ágora addresses both problems in a single interface:
1. It centralizes assignments, deadlines, and course materials from Google Classroom and Google Drive, extracting actionable requirements directly from attached documents.
2. It pairs each assignment with **Ignis**, a Socratic AI tutor constrained by system prompts to break down problems, offer explained solution paths, and guide reasoning step by step instead of solving the assignment for the student.

---

## Verified Features

- **Google Classroom & Drive Synchronization:**
  - Imports active and provisioned courses, coursework deadlines, submission states (`PENDIENTE`, `ENTREGADA`, `DEVUELTA`, `CALIFICADA`), and teacher announcements via Google Classroom API v1, Google Drive API v3, and Gmail alerts.
  - Injects `?authuser={email}` deterministically into external Classroom, Drive, and Docs links to prevent multi-account permission mismatches in the browser.
- **Task Classification & Requirement Extraction:**
  - Organizes assignments into workload tiers (Main, Secondary, Daily, Special/Returned, Rescue/Overdue, and Open-ended) with accurate UTC-to-local deadline conversion.
  - Sanitizes text extracted from PDF, DOCX, and Google Docs attachments (fixing broken hyphenation and hard line wraps) and extracts concise action items using an LLM pipeline with a deterministic regular-expression heuristic fallback.
- **Guided AI Tutoring (*Ignis*) & Oral Exam Simulator (*Socrates*):**
  - Dual-pane workspace displaying the assignment document beside an SSE-streamed chat interface (`/api/copilot/ask`).
  - Pedagogical guardrails prohibit outputting final copy-paste solutions; instead, the tutor diagnoses the student's starting point, explains 2–3 methodological options, and proposes analogous practice problems.
  - Includes 24 discipline-specific mentoring profiles (mathematics, embedded hardware, algorithms, thermodynamics, writing, statistics, etc.) and an exam simulator (`/api/socrates/exam`) supporting theoretical, practical, and hybrid evaluation modes.
- **Study Material Generation & Note Deduplication:**
  - Generates structured thematic study summaries (`/api/notes/{course_name}/study-summary`) and three downloadable `.docx` study documents per course: teacher criteria/rubrics, a step-by-step procedural exam guide, and thematic lecture notes (`/api/notes/{course_name}/docx/{doc_type}`).
  - Uploads student notes to `Ágora - Apuntes / [Course]` in Google Drive with SHA-256 hash deduplication and granular single-file listing/deletion.
- **Multi-Provider LLM Integration:**
  - Backend integration via `AsyncOpenAI`-compatible endpoints supporting Google Gemini, Groq, OpenRouter, and OpenAI.
- **Desktop & Mobile PWA Experience:**
  - Responsive layout for desktop and mobile viewports with dark (*Selene*) and light (*Helios*) themes, academic streak tracking, and a daily workload planner (*Benjamin Franklin*).
  - Timestamp-based focus timer (Pomodoro 25/5, 52/17, Ultradian 90/20, 5-min start) backed by Service Worker notifications, Web Audio synthesis, and RFC 8291/8292 VAPID Web Push background reminders.
- **Credential-Free Demo Mode:**
  - `/auth/demo` initializes an isolated sample session with six engineering courses, assignments across multiple states, announcements, and `.docx` study guides so reviewers can inspect the application without OAuth credentials.

---

## Screenshots

| Mission Center & Coursework Timeline (Desktop) | Ignis Dual Workspace (Document + Guided Tutor) |
| :---: | :---: |
| ![Mission Center Desktop](docs/screenshots/01-mission-center-desktop.png) | ![Ignis Dual Workspace](docs/screenshots/02-ignis-dual-workspace.png) |

| Daily Workload Planner (Benjamin Franklin) | Exam Simulator & `.docx` Guide Export (Socrates) |
| :---: | :---: |
| ![Workload Planner](docs/screenshots/03-franklin-workload-planner.png) | ![Exam Simulator](docs/screenshots/04-socrates-exam-simulator.png) |

<p align="center">
  <img src="docs/screenshots/05-mobile-pwa-view.png" alt="Mobile PWA View" width="320" />
  <br />
  <em>Responsive Mobile PWA View (390x844) with bottom navigation and task cards</em>
</p>

---

## Tech Stack

- **Backend:** Python 3.10+, FastAPI, Uvicorn
- **APIs & AI Clients:** `openai` (`AsyncOpenAI` client for Gemini, Groq, OpenRouter, and OpenAI), `google-api-python-client`, `google-auth-oauthlib`
- **Document Processing:** `pypdf`, `python-docx`, `fonttools`
- **Persistence & Background Services:** SQLite (`sqlite3`), `pywebpush` / `py_vapid` (Web Push notifications), `asyncio` background tasks
- **Frontend:** HTML5 (Jinja2 template), Tailwind CSS, Vanilla JavaScript, Service Worker + Web App Manifest
- **Testing:** Python `unittest` + FastAPI `TestClient`

---

## Architecture Overview

```text
classroom-copilot/
├── main.py                      # FastAPI routes, OAuth2 callback, Demo session, SSE streaming & Push APIs
├── services/
│   ├── classroom_service.py     # Google Classroom/Drive/Gmail sync, PDF/DOCX text sanitization & consignas
│   ├── ai_service.py            # Multi-provider LLM client, anti-copy system prompts & 24 mentor profiles
│   ├── notes_service.py         # SHA-256 deduplication, thematic summaries & .docx study guide builders
│   ├── mock_data_service.py     # Multi-stage university dataset for credential-free Demo Mode
│   ├── push_service.py          # VAPID key management and RFC 8291 Web Push encryption/dispatch
│   └── background_sync.py       # Periodic Classroom watcher, 24h/2h deadline alerts & timer alarms
├── db/
│   └── database.py              # SQLite schema for task states, OAuth sessions, push endpoints & alarms
├── templates/
│   └── index.html               # Single-page responsive desktop & mobile UI
├── service-worker.js            # Offline shell caching and interactive push/alarm notifications
└── test_brother_classroom.py    # 21 automated unit and endpoint tests
```

---

## Installation & Local Execution

### 1. Clone the repository

```bash
git clone https://github.com/roymc2010-debug/classroom-copilot.git
cd classroom-copilot
```

### 2. Create a virtual environment and install dependencies

```powershell
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and fill in the keys you need. To explore the interface in **Demo Mode**, no Google OAuth credentials are required; you only need at least one LLM API key if you want live responses from Ignis or Socrates.

```env
# LLM Provider API Keys (configure at least one for live AI tutoring)
GEMINI_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here
OPENROUTER_API_KEY=your_openrouter_api_key_here
OPENAI_API_KEY=your_openai_api_key_here

# Google OAuth 2.0 (required only for live Google Classroom / Drive sync)
GOOGLE_CLIENT_ID=your_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/auth/callback
```

### 4. Start the server

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` in your browser and select **Modo de Prueba (Demo)** or sign in with a configured Google OAuth client.

---

## Running Automated Tests

The repository includes an offline-safe test suite of **21 unit and integration tests** in `test_brother_classroom.py` covering Classroom state filtering, API fallbacks, non-blocking attachment metadata loading, `?authuser` routing, requirement extraction, UTC deadline handling, SHA-256 deduplication, `.docx` generation, Socrates prompt injection, Demo Mode endpoints, and Web Push scheduling:

```bash
python -m unittest test_brother_classroom.py
```

All 21 tests run locally using mocks and synthetic in-memory documents without requiring personal Google credentials or paid API calls.

---

## Current Status & Known Limitations

This project is an **academic and portfolio prototype** developed iteratively with the assistance of AI coding tools. Reviewers should be aware of the following current limitations:

- **Google OAuth Scope & Testing Mode:** Live synchronization requests read permissions for Google Classroom/Gmail (`classroom.*.readonly`, `gmail.readonly`, `drive.readonly`) plus `drive.file` to manage the `Ágora - Apuntes` study folder. Unless deployed with a Google-verified production OAuth client, live Google sign-in is restricted to authorized test users; **Demo Mode** (`/auth/demo`) is provided so anyone can evaluate the platform safely without sharing personal credentials.
- **Demo Mode Boundaries:** In Demo Mode, courses, assignments, announcements, and generated `.docx` study guides work end to end, while external Google Drive file links are sample placeholders and live AI tutoring responses depend on server-configured LLM API quota (and may experience a ~30–50 second cold start on Render's free tier).
- **Server-Side API Keys:** Although the Settings modal includes input fields that store user API keys in `localStorage`, `/api/copilot/ask` currently reads provider API keys from server environment variables (`.env`) rather than client headers.
- **Session Storage:** Local OAuth sessions and task caches are stored in local JSON/SQLite files excluded via `.gitignore`; the prototype is not hardened as a multi-tenant production SaaS.

---

## License

No open-source license has been granted yet (all rights reserved by default unless explicitly authorized by the author). Source code is publicly visible for technical inspection and portfolio evaluation.
