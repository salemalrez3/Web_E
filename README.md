# Event Booking Web System (webE)

This project implements a university-grade event booking system with:

- Fastify + TypeScript backend
- PostgreSQL + Prisma persistence
- Seat-level booking with transaction-safe concurrency control
- JWT authentication and role-based authorization
- Admin event management + booking monitoring
- Virtual payment simulation flow
- Structured logging and request tracing

## Repository Structure

- `backend/`: API, business logic, data layer, and DB schema
- `frontend/`: React app (to be implemented incrementally)
- `docs/`: diagrams, report artifacts, and API notes

## Current Status

Initial implementation completed:

- Backend API (Fastify + Prisma + PostgreSQL)
- Concurrency-safe seat booking transaction
- JWT auth + role checks
- Admin and user flows
- React frontend MVP

## Quick Start

### 0) Prerequisites

- Install Node.js 20+.
- Install Docker Desktop and make sure it is running.
- Use PowerShell in `d:\ninput\webE`.

### 1) Start PostgreSQL

Open PowerShell in the project root and run:

```bash
docker compose up -d
```

This starts the PostgreSQL container on port `5432` with:

- database: `webe`
- user: `postgres`
- password: `postgres`

If `docker` is not recognized on your machine, use one of these options before starting the backend:

1. Install Docker Desktop, then re-run `docker compose up -d`.
2. Or install PostgreSQL locally and create the same database/user manually:

```powershell
createdb -U postgres webe
```

If your local PostgreSQL uses a different password, update `backend/.env` so `DATABASE_URL` matches your machine.

### 2) Configure and run the backend

Open a second PowerShell window:

```bash
cd backend
Copy-Item .env.example .env
npm install
npm run prisma:generate
npm run prisma:migrate -- --name init
npm run seed
npm run dev
```

After copying `.env.example` to `.env`, open `backend\.env` and confirm `DATABASE_URL` points to a running PostgreSQL instance and `JWT_SECRET` has a long random value.

What each command does:

- `Copy-Item .env.example .env` creates the backend environment file.
- `npm install` installs Fastify, Prisma, and all backend dependencies.
- `npm run prisma:generate` generates the Prisma client.
- `npm run prisma:migrate -- --name init` creates the first database schema migration.
- `npm run seed` inserts the admin/user accounts and a demo event.
- `npm run dev` starts the API on `http://localhost:4000`.

### 3) Configure and run the frontend

Open a third PowerShell window:

```bash
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

What each command does:

- `Copy-Item .env.example .env` creates the frontend environment file.
- `npm install` installs React and Vite.
- `npm run dev` starts the UI on `http://localhost:5173`.

### 4) Open the app

- Frontend: `http://localhost:5173`
- Backend health check: `http://localhost:4000/health`

## Seeded Accounts

- Admin: `admin@webe.local` / `Password123!`
- User: `user@webe.local` / `Password123!`

## Recommended Demo Flow

1. Log in as the user account.
2. Open the events page.
3. Book a seat.
4. Simulate payment success or failure.
5. Log in as the admin account.
6. Create or review events and bookings.

## Useful Commands

From `backend`:

```bash
npm run build
npm run prisma:generate
npm run test:concurrency
```

From `frontend`:

```bash
npm run build
npm run dev
```

## Concurrency Test

From `backend`:

```bash
npm run test:concurrency
```

Expected: only 10 successful bookings when 50 concurrent attempts target 10 seats.

## Implemented Endpoints

- `GET /api/get/events`
- `POST /api/post/bookings`
- `POST /api/post/payments/simulate`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/admin/events`
- `PATCH /api/admin/events/:id`
- `DELETE /api/admin/events/:id`
- `GET /api/admin/bookings`
