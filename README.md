# Outreach AI Agent

A robust, full-stack AI automated outreach platform designed for IT startups.

## Architecture

- **Frontend**: Next.js (App Router), TypeScript, Tailwind CSS
- **Backend**: Python 3.12+, FastAPI, Uvicorn, Motor (MongoDB Async)
- **Workers**: Celery, Redis
- **AI**: OpenAI `gpt-4o` integrations

## Local Setup

### 1. Prerequisites
- [uv](https://github.com/astral-sh/uv) (Python package manager)
- Node.js & npm (v20+)
- MongoDB (running locally on `mongodb://localhost:27017` or update `.env`)
- Redis (running locally on `redis://localhost:6379/0` or update `.env`)

### 2. Backend Setup
```bash
cd backend
# uv will automatically use the correct virtual environment
uv sync
```
*Note: Make sure to populate the `.env` file in the backend directory with your OpenAI API Key and SMTP credentials.*

**Run FastAPI Server:**
```bash
cd backend
uv run uvicorn app.main:app --reload --port 8000
```

**Run Celery Worker:**
```bash
cd backend
uv run celery -A app.workers.celery_app worker --loglevel=info
```

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at [http://localhost:3000](http://localhost:3000).

## Features
- **Dashboard**: High-level metrics for Total Leads, Emails Sent, Replies, and Conversion Rates.
- **Leads**: Manage your target audience.
- **Campaigns**: Start and Pause automated workflows.
- **AI Panel**: Configure standard prompts and messaging tone.
- **Settings**: Email provider integrations and follow-up intervals.
