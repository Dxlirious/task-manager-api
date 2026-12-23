# Task Manager REST API & SPA

A containerized full-stack task management application built with **Node.js (Express 5)**, **PostgreSQL 16**, and a static **SPA frontend** served via **Nginx**, complete with an automated **GitHub Actions CI** pipeline.

## Features

- **Authentication & Authorization:** Session/cookie-based authentication, `bcryptjs` password hashing, and role-based access control (`authRequired`, `requireRole`).
- **Task & User Management:** Modular Express routers (`routes/auth.js`, `routes/tasks.js`, `routes/users.js`) with input validation (`validation.js`) and centralized error handling (`errors.js`).
- **File Uploads & Notifications:** Attachment handling via `multer` with persistent Docker volume storage and SMTP email notifications via `nodemailer`.
- **Observability:** Structured HTTP request logging (`logger.js`) and `/api/health` healthcheck endpoint.
- **Automated CI Pipeline (`.github/workflows/ci.yml`):** Runs static syntax checks (`npm run lint`), ESLint 9, automated unit/API tests (`node --test`), and Docker image build verification on every push and pull request.

## Tech Stack

- **Backend:** Node.js 20, Express 5, `pg`, `bcryptjs`, `cookie-parser`, `multer`, `nodemailer`
- **Database:** PostgreSQL 16 (`postgres:16-alpine`)
- **Frontend:** Vanilla JS SPA, HTML5, CSS3, Nginx
- **DevOps & Quality:** Docker, Docker Compose, GitHub Actions, ESLint 9, `node --test`

## Project Structure

```text
.
├── .github/workflows/ci.yml  # CI: lint, ESLint, API tests, Docker build
├── docker-compose.yml        # PostgreSQL + Express API + Nginx client
├── server/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   │   ├── index.js          # App factory and middleware setup
│   │   ├── db.js             # PostgreSQL pool and schema init
│   │   ├── routes/           # auth.js, tasks.js, users.js
│   │   ├── tokens.js         # Roles and token helpers
│   │   ├── validation.js     # Payload and status validation
│   │   ├── mailer.js         # SMTP / dev mail transport
│   │   ├── logger.js         # Request logging middleware
│   │   └── errors.js         # Centralized HTTP error responses
│   ├── scripts/lint.js
│   └── tests/lab3.test.js
├── client/                   # SPA static client + Nginx container
└── task-manager/             # Initial EJS SSR prototype
```

## Quick Start

### Run with Docker Compose

```bash
docker compose up --build
```

- **Web App (SPA):** `http://localhost:8080`
- **REST API:** `http://localhost:3000` (Healthcheck: `http://localhost:3000/api/health`)

### Run Lint and Tests Locally

```bash
cd server
npm ci
npm run check
```
