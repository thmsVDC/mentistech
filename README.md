# MentisTech

A web platform for monitoring emotional well-being in individuals and teams through monthly check-ins, machine learning, and analytics dashboards.

## Overview

MentisTech turns self-reported check-in responses into indicators of mood, stress, and emotional trends over time. Employees can track their own well-being, while psychologists can access team-level and company-wide dashboards to support conversations about care and prevention.

This project is an academic prototype, not a clinical diagnostic tool.

## Features

- Account registration and login with corporate email, JWT authentication, and bcrypt password hashing.
- Monthly check-ins with ten questions covering workload, support, personal life, inclusion, leadership, teamwork, performance, recognition, growth, and overall satisfaction.
- A well-being score (0–100), mood indicator, and generated insights for each submitted check-in.
- Trend classification (improving, stable, or worsening) based on responses and individual history.
- Personal dashboard with check-in history, current score, trend, and next available check-in.
- Team and company analytics restricted to users with the psychologist role, as described in the original documentation.
- Email contact with specialists.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Database | SQLite, SQLAlchemy 2 |
| Migrations | Alembic |
| Authentication | python-jose (JWT), passlib, bcrypt |
| Machine learning | scikit-learn (Random Forest), NumPy, SciPy, joblib |
| Email | SMTP, Jinja2 |
| Testing | pytest, Playwright |

## Architecture

The FastAPI application serves both the API and the frontend. The application separates routes, business logic, data access, and machine learning components.

```mermaid
flowchart TD
    A[Web interface] --> B[FastAPI routes]
    B --> C[Application services]
    C --> D[Repositories]
    D --> E[(SQLite)]
    C --> F[Trend AI service]
    F --> G[Random Forest model]
    C --> H[Email service]
```

### Check-in workflow

1. A user registers with their name, corporate email, role, team, and password. The MVP assigns users to a default company and creates the team if needed.
2. After login, the frontend uses a JWT for API requests.
3. The user completes ten questions loaded from `app/db/questions.json`. A new check-in becomes available after 30 days.
4. `TrendAIService` calculates the well-being score using responses and personal history and classifies the trend using a Random Forest model.
5. The application stores the check-in, mood, score, and insights in the database.
6. Analytics endpoints provide individual history and, for authorized psychologist users, team and company views.

The trained model is stored in `app/ml/trend_model.joblib` and is trained automatically when needed, according to the original documentation.

## Getting Started

### Prerequisites

- Python 3.11 or later (recommended)
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/mentistech.git
cd mentistech
python -m venv venv
```

Activate the virtual environment on Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
```

Use a unique secret and never commit the `.env` file.

Apply database migrations:

```bash
alembic upgrade head
```

Optionally, populate the database with demonstration data:

```bash
python scripts/seed_trend_data.py
```

The seed script creates demonstration accounts, teams, and check-ins. These accounts are intended for local development only. Do not expose a seeded instance publicly.

### Running the application

```bash
python main.py
```

Alternatively:

```bash
uvicorn main:app --reload
```

- Web application: <http://127.0.0.1:8000>
- Interactive API documentation: <http://127.0.0.1:8000/docs>

Run the commands from the repository root because the application uses relative paths for frontend and backend resources.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | Required | JWT signing secret |
| `ALGORITHM` | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Token lifetime |
| `DATABASE_URL` | `sqlite:///./app.db` | Database connection URL |
| `SMTP_SERVER` | Not set | SMTP host |
| `SMTP_PORT` | Not set | SMTP port |
| `EMAIL_PASSWORD` | Not set | Sender email password or app password |

SMTP settings are only required for the specialist contact feature (`POST /email/send`). Keep credentials outside source control.

## Project Structure

```text
mentistech/
├── app/
│   ├── api/            # API and page routes
│   ├── core/           # Configuration, database, security and dependencies
│   ├── db/             # SQLAlchemy models and check-in questions
│   ├── ml/             # Trained trend model
│   ├── repositories/   # Data access
│   ├── schemas/        # Pydantic schemas
│   ├── services/       # Business logic, trend analysis and email
│   └── templates/      # Email template
├── frontend/
│   ├── static/         # CSS, JavaScript and images
│   └── templates/      # Web pages
├── migrations/         # Alembic migrations
├── scripts/            # Data seeding, backfill and model training
├── tests/              # End-to-end tests
├── main.py             # Application entry point
├── alembic.ini
├── requirements.txt
└── requirements-test.txt
```

## API Reference

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Obtain a JWT |
| GET | `/usuarios/me` | Retrieve the authenticated user |

### Check-ins and analytics

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/forms/questions` | Retrieve check-in questions |
| POST | `/forms/submit` | Submit a check-in and generate insights |
| GET | `/forms/history/{user_id}` | Retrieve check-in history |
| GET | `/forms/next-checkin/{user_id}` | Check the next available check-in date |
| GET | `/analytics/company-overview` | Company-wide analytics |
| GET | `/analytics/team-history/{team_id}` | Team-level history |
| POST | `/email/send` | Send a support email |

See `/docs` for the complete API reference.

### Web pages

| Path | Page |
| --- | --- |
| `/` | Home |
| `/autheticate` | Login and registration |
| `/initial` | User dashboard |
| `/questions` | Monthly check-in |
| `/dashboards` | Analytics dashboards |

The `/autheticate` spelling is retained from the original documentation to match the documented route.

## Utility Scripts

| Command | Purpose |
| --- | --- |
| `python scripts/seed_trend_data.py` | Populate demonstration data |
| `python scripts/train_trend_model.py` | Retrain and save the trend model |
| `python scripts/backfill_ai_insights.py` | Recalculate historical mood, scores, and insights |
| `python scripts/backfill_teams.py` | Assign users without a team to a default team |

## Testing

Install the test dependencies and Chromium:

```bash
pip install -r requirements-test.txt
python -m playwright install chromium
```

Run the end-to-end test suite:

```bash
pytest -q
```

Run an individual test flow:

```bash
pytest -q tests/e2e/test_questions.py
```

The test server starts on port `8765`. Some scenarios intercept API requests to avoid modifying the local database.

## Limitations and Privacy

- The MVP currently uses a default company rather than a fully documented multi-company deployment.
- Well-being scores and model-generated insights are not clinical assessments. The original documentation does not establish clinical validation or model performance metrics.
- Emotional well-being data is sensitive. Before any real-world deployment, review role assignment, endpoint authorization, data retention, consent, and access to individual and aggregated records.
- Keep demonstration accounts, secrets, and real user data out of public deployments and repositories.

## Project Origin

Academic project originally hosted in the [C317-MENTISTECH organization](https://github.com/C317-MENTISTECH/project).
