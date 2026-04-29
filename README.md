# TaskFlow — Mini SaaS Task Management System (PostgreSQL Edition)

A production-ready full-stack task management app with JWT authentication, multi-user support, and **PostgreSQL** as the database.

## Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Frontend   | React 18, Vite, Tailwind CSS, React Router v6   |
| Backend    | Node.js, Express.js                             |
| Database   | **PostgreSQL + Sequelize ORM**                  |
| Auth       | JWT (jsonwebtoken) + bcryptjs                   |
| Validation | express-validator                               |
| HTTP Client| Axios                                           |

---

## Prerequisites

- Node.js v18+
- **PostgreSQL 14+** installed and running locally

---

## Local Setup

### 1. Create the PostgreSQL database

```bash
# Open psql (or use pgAdmin / DBeaver)
psql -U postgres

# Inside psql:
CREATE DATABASE taskflow;
\q
```

### 2. Configure environment variables

```bash
cd backend
cp .env.example .env
```

Open `backend/.env` and fill in your values:

```env
PORT=5000
NODE_ENV=development

JWT_SECRET=any_long_random_string_here
JWT_EXPIRES_IN=7d

DB_HOST=localhost
DB_PORT=5432
DB_NAME=taskflow
DB_USER=postgres
DB_PASSWORD=YOUR_POSTGRES_PASSWORD

CLIENT_URL=http://localhost:5173
```

### 3. Install & run the backend

```bash
cd backend
npm install
npm run dev
```

Expected output:
```
✅ PostgreSQL database connected.
✅ Database synced.
🚀 Server running on port 5000
```

Sequelize will **auto-create** the `users` and `tasks` tables on first run — no SQL migrations needed.

### 4. Install & run the frontend (new terminal)

```bash
cd frontend
npm install
npm run dev
```

Open → http://localhost:5173 ✅

---

## API Endpoints

### Auth
| Method | Endpoint              | Description              |
|--------|-----------------------|--------------------------|
| POST   | `/api/auth/register`  | Register new user        |
| POST   | `/api/auth/login`     | Login, returns JWT       |
| GET    | `/api/auth/me`        | Get current user         |

### Tasks (all require `Authorization: Bearer <token>`)
| Method | Endpoint             | Description                                        |
|--------|----------------------|----------------------------------------------------|
| GET    | `/api/tasks`         | Get all tasks (`?status=`, `?priority=`, `?search=`) |
| POST   | `/api/tasks`         | Create a task                                      |
| GET    | `/api/tasks/stats`   | Get task counts                                    |
| GET    | `/api/tasks/:id`     | Get single task                                    |
| PUT    | `/api/tasks/:id`     | Update task                                        |
| DELETE | `/api/tasks/:id`     | Delete task                                        |

---

## Deployment

### Backend → Render.com (free tier)

1. Push your project to GitHub.
2. Go to [render.com](https://render.com) → **New Web Service**.
3. Connect your GitHub repo.
4. Settings:
   - **Root Directory:** `backend`
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
5. Add a **PostgreSQL** database on Render:
   - Dashboard → **New PostgreSQL** → copy the **Internal Database URL**
6. In your Web Service → **Environment** tab, add:
   ```
   NODE_ENV=production
   DATABASE_URL=<paste Internal Database URL from step 5>
   JWT_SECRET=<your strong secret>
   JWT_EXPIRES_IN=7d
   CLIENT_URL=https://your-vercel-app.vercel.app
   ```
7. Deploy. Render will auto-create tables on startup.

### Frontend → Vercel (free tier)

1. Go to [vercel.com](https://vercel.com) → **New Project**.
2. Import your GitHub repo.
3. Settings:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Vite
4. Add environment variable:
   ```
   VITE_API_URL=https://your-render-service.onrender.com
   ```
5. Deploy ✅

### Alternative DB providers (free tiers available)

| Provider    | How to use                                                    |
|-------------|---------------------------------------------------------------|
| **Neon**    | neon.tech → get `DATABASE_URL` → paste in Render env vars    |
| **Supabase**| supabase.com → Settings → Database → Connection string (URI) |
| **Railway** | railway.app → add PostgreSQL plugin → copy `DATABASE_URL`    |
| **Aiven**   | aiven.io → free PostgreSQL → copy Service URI                 |

All of the above provide a `DATABASE_URL` — just paste it into your backend env vars and it works.

---

## Environment Variable Reference

| Variable        | Required | Description                                   |
|-----------------|----------|-----------------------------------------------|
| `PORT`          | No       | HTTP port (default: 5000)                     |
| `NODE_ENV`      | Yes      | `development` or `production`                 |
| `JWT_SECRET`    | Yes      | Random string for signing JWTs                |
| `JWT_EXPIRES_IN`| No       | Token lifetime (default: `7d`)                |
| `DATABASE_URL`  | Either   | Full Postgres URL (preferred for cloud)       |
| `DB_HOST`       | Either   | Postgres host (local dev fallback)            |
| `DB_PORT`       | Either   | Postgres port (default: 5432)                 |
| `DB_NAME`       | Either   | Database name                                 |
| `DB_USER`       | Either   | Database user                                 |
| `DB_PASSWORD`   | Either   | Database password                             |
| `CLIENT_URL`    | Yes      | Frontend origin for CORS                      |
