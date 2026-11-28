# Telugu RL-Based Movie Recommendation System

A full-stack Telugu movie recommendation platform built using **React.js, Vite, FastAPI, Python, and SQLite**. The system provides personalized movie recommendations based on user mood, movie preferences, and natural-language sentences.

It uses two Reinforcement Learning algorithms — **Epsilon-Greedy and Thompson Sampling** — to learn from user feedback and improve recommendations over time.

## Live Demo

- **Frontend:** https://rl-based-movie-recommendation-syste.vercel.app
- **Backend API:** https://rl-based-movie-recommendation-system.onrender.com
- **API Documentation:** https://rl-based-movie-recommendation-system.onrender.com/docs

## Project Overview

The Telugu RL Movie Recommendation System combines traditional movie filtering with reinforcement learning to provide personalized recommendations.

Users can explore Telugu movies, select their mood, search using movie references, or describe what they want to watch in a sentence. The recommendation engine processes the input and suggests relevant movies.

The system also collects user feedback (Like, Dislike, and Ignore) and uses it to improve future recommendations.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, CSS |
| Backend | Python, FastAPI |
| Database | SQLite, SQLAlchemy |
| Machine Learning | Reinforcement Learning |
| RL Algorithms | Epsilon-Greedy, Thompson Sampling |
| API Communication | REST APIs, HTTP |
| Deployment | Vercel, Render |
| Testing | Pytest, HTTPX |

## Key Features

- **Mood-Based Recommendations:** Suggests Telugu movies based on the user's current mood.
- **Movie-Based Recommendations:** Recommends movies using a selected movie as a reference.
- **Sentence-Based Recommendations:** Accepts natural-language descriptions of movie preferences.
- **Reinforcement Learning:** Uses Epsilon-Greedy and Thompson Sampling to balance exploration and exploitation.
- **Feedback-Based Learning:** Learns from Like, Dislike, and Ignore interactions.
- **Movie Browsing:** Supports movie search, genre filters, and mood filters.
- **Analytics Dashboard:** Displays recommendation and learning statistics.
- **User Authentication:** Supports user login and password recovery through OTP.
- **Admin Dashboard:** Provides movie management and reinforcement learning data reset functionality.

## Reinforcement Learning Approach

The project implements two reinforcement learning algorithms:

### 1. Epsilon-Greedy

- Selects the best-performing recommendation most of the time.
- Occasionally explores other recommendations.
- Balances exploration and exploitation using an epsilon parameter.
- Updates recommendation performance based on user feedback.

### 2. Thompson Sampling

- Uses probability distributions to estimate the effectiveness of recommendations.
- Selects recommendations based on sampled values.
- Learns from positive and negative user interactions.
- Balances exploration and exploitation dynamically.

### Feedback Mechanism

| User Action | Reward |
|---|---:|
| Like | +1 |
| Dislike | -1 |
| Ignore | 0 |

User interactions help the recommendation engine learn preferences and improve subsequent recommendations.

## Project Structure

```text
RL-Based-Movie-recommendation-System/
│
├── backend/
│   ├── data/
│   │   ├── movies.json
│   │   └── seed_movies.py
│   │
│   ├── routers/
│   │   ├── auth.py
│   │   ├── feedback.py
│   │   ├── logs.py
│   │   ├── movies.py
│   │   └── recommend.py
│   │
│   ├── tests/
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   ├── rl_engine.py
│   ├── thompson_engine.py
│   ├── train.py
│   ├── requirements.txt
│   └── telugu_rl.db
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Chetana-Siva-Durga/RL-Based-Movie-recommendation-System.git

cd RL-Based-Movie-recommendation-System
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment (optional but recommended):

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend runs at:

http://127.0.0.1:8000

API documentation:

http://127.0.0.1:8000/docs

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Frontend runs at:

http://localhost:5173

## Environment Configuration

Create a `.env` file using the provided `.env.example` file, if available.

### Backend Environment Variables

| Variable | Description |
|---|---|
| `ADMIN_EMAIL` | Admin login email |
| `ADMIN_PASSWORD` | Admin login password |
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP server port |
| `SMTP_FROM_EMAIL` | Sender email address |
| `SMTP_APP_PASSWORD` | SMTP application password |
| `CORS_ORIGINS` | Comma-separated allowed frontend origins |
| `DATABASE_PATH` | SQLite database file location |

### Frontend Environment Variable

Configure the backend API URL in the frontend `.env` file:

```env
VITE_API_URL=http://localhost:8000/api
```

For production deployment, configure the following environment variable in Vercel:

```env
VITE_API_URL=https://rl-based-movie-recommendation-system.onrender.com/api
```

## Database

The application uses SQLite with SQLAlchemy for database operations.

- Database file: `telugu_rl.db`
- Database tables are created during application startup.
- Movie data is seeded automatically on the first start.

## Deployment

The application is deployed using two separate platforms:

**Frontend – Vercel**
- Hosts the React and Vite application.
- Connects to the FastAPI backend through the configured API URL.

**Backend – Render**
- Hosts the FastAPI application.
- Handles authentication, movie management, recommendations, feedback, and reinforcement learning operations.

The backend CORS configuration must allow the deployed Vercel frontend origin.

## Testing

### Backend

```bash
cd backend
pytest
```

### Frontend

```bash
cd frontend
npm test
```

Build the frontend for production:

```bash
npm run build
```

## Future Enhancements

- Improve recommendation personalization using additional user interaction data.
- Expand the Telugu movie dataset.
- Enhance recommendation performance through reinforcement learning experimentation.
- Introduce additional contextual recommendation strategies.
- Improve analytics and recommendation visualization.


*An intelligent movie recommendation platform that learns from user preferences using Reinforcement Learning.*
