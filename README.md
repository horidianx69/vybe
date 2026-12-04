# VYBE

A movie ticket booking app: users browse movies and book seats, theatre partners add theatres and shows, and admins approve them. Built with Node.js, Express, MongoDB and React.

## Features

- Sign up and log in with JWT, three roles: user, partner, admin
- Movies, theatres and shows, with admin approval for new shows
- Seat booking with live seat updates over Socket.IO
- Stripe payments and a confirmation email
- AI search: type "comedy after 6pm" and get matching shows (Groq)
- AI recommendations based on what you have booked before

## Tech stack

| Part | Tools |
|---|---|
| Backend | Node.js, Express, Mongoose, Socket.IO |
| Database and cache | MongoDB, Redis |
| Frontend | React, Vite, Tailwind CSS |
| Payments and email | Stripe, Nodemailer |
| AI | Groq (groq-sdk), Zod for checking the AI's replies |
| Testing | Jest, Supertest, mongodb-memory-server |
| Running it | Docker, Docker Compose |

## Project structure

```
backend/    Express API: routes, controllers, models, middleware, jobs, tests
frontend/   React app (Vite)
docker-compose.yml   API + MongoDB + Redis
```

## Running it

### 1. Backend settings

Create `backend/.env`:

```
PORT=3001
MONGO_URI=mongodb://localhost:27017/vybe
REDIS_URL=redis://localhost:6379
JWT_SECRET=any-long-random-string
JWT_EXPIRY=1d
CLIENT_URL=http://localhost:5173
STRIPE_SECRET_KEY=your-stripe-test-key
GROQ_API_KEY=your-groq-key
GROQ_MODEL=openai/gpt-oss-20b
EMAIL_USER=your-email
EMAIL_PASS=your-email-app-password
```

### 2a. With Docker (API, MongoDB and Redis together)

```bash
docker compose up --build
```

The API runs on http://localhost:3001. Docker Compose sets `MONGO_URI` and `REDIS_URL` for you.

### 2b. Without Docker

Start MongoDB and Redis on your machine, then:

```bash
cd backend
npm install
npm run dev
```

### 3. Frontend

Create `frontend/.env`:

```
VITE_API_URL=http://localhost:3001
VITE_STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key
```

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

### Sample data

`node seedData.js` (inside `backend/`) fills the database with sample movies, theatres and shows. It deletes the existing data first.

### Tests

```bash
cd backend
npm test
```

Tests use an in-memory MongoDB and a pretend Groq client, so they need no database or API keys.

## How the project grew

| Stage | What was added |
|---|---|
| Base app | Auth, movies, theatres, shows, booking, live seats, payments, email, AI search and recommendations |
| Testing and errors | Jest and Supertest tests, one error handler, async handler |
| Security | Rate limiting, Helmet, input checks, safer forgot-password, socket auth |
| Production readiness | Dockerfile, Docker Compose, request logs, `/health` with database status |
| Caching and background jobs | Redis cache for the movie list, a cron job that releases unpaid bookings |
| Reliable AI | JSON mode, Zod checks on the AI's reply, timeouts and retries, keyword search fallback, AI tests |
