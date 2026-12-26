# NovaFlix

Movie and anime recommendation platform built with a **React + Vite** frontend and a **FastAPI + Scikit-learn** backend.

- **Live App:** https://novaflix-team.vercel.app/
- **Backend API Docs:** https://novaflix-backend.onrender.com/api/docs

---

## Screenshots

| Discover | Movie Details |
| :---: | :---: |
| ![Discover Page](public/screenshots/discover_page.jpg) | ![Movie Details Page](public/screenshots/movie_details.png) |

| Smart Recommendations | Direct Messaging |
| :---: | :---: |
| ![Smart Recommendations](public/screenshots/smart_recommendations.png) | ![Messages Page](public/screenshots/messages_page.png) |

| User Profile | Anime Collection |
| :---: | :---: |
| ![User Profile](public/screenshots/user_profile.png) | ![Anime Collection](public/screenshots/anime_collection.png) |

---

## Features

- Content-based movie, series, and anime recommendations (cosine similarity with Scikit-learn)
- Mood-based curation and Movie DNA profiles
- Watchlist, watched history, and activity timeline
- Real-time direct messaging and notifications (Socket.IO + SQLite)
- Email/password authentication and OAuth (Google, Facebook) with JWT sessions
- Optional Spotify integration for movie soundtracks

---

## Tech Stack

- **Frontend:** React 19, Vite, React Router, Zustand, Axios, Socket.IO client, Glassmorphism CSS
- **Backend:** Python 3.12, FastAPI, Uvicorn, Scikit-learn, Pandas, NumPy, Pydantic Settings, SQLite
- **Deployment:** Vercel (frontend), Render / Docker (backend)

---

## Environment Variables

Copy `.env.example` to `.env` and fill in your values before running the backend (never commit `.env`):

```env
SECRET_KEY=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
EMAIL_SENDER=
EMAIL_PASSWORD=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
FRONTEND_ORIGIN=
GOOGLE_REDIRECT_URI=
FACEBOOK_REDIRECT_URI=
```

---

## Running Locally

### Frontend

```bash
npm install
npm run dev
```

### Backend

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

API docs will be available at `http://localhost:8000/api/docs`.

On first startup, the backend downloads required `.pkl` model files from GitHub Releases into `Files/` if they are not already present. Runtime files (`users.json`, `sessions.json`, `chats.db`, `activity.json`, `notifications.json`, and `uploads/`) are created automatically and ignored by Git.

### Docker

The repository includes a `Dockerfile` (multi-stage build for the React frontend + Python 3.12 FastAPI server) and `render.yaml` for Render deployment.
