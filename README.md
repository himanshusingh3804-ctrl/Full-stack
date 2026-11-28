# TaskFlow — Full Stack Task Manager (MERN)

A role-based task management app. **Admins** create tasks, assign them to anyone, and manage the team. **Members** see their own tasks, update status, and create personal tasks.

**Live demo:** _add your Vercel/Netlify link_ · **API:** _add your Render link_

## Tech stack
| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, React Router, Axios |
| Backend | Node.js, Express |
| Database | MongoDB + Mongoose (Atlas) |
| Auth | JWT, bcrypt, role-based access control (RBAC) |
| Security | helmet, CORS, hashed passwords, server-side permission checks |
| Deploy | Render (API), Vercel/Netlify (client), MongoDB Atlas (DB) |

## Features
- Register / login with JWT, persistent session, protected routes
- Roles: `admin` and `member` (enforced on the server, not just the UI)
- Task CRUD with status, priority, due date, assignee
- Search and filter by status / priority, live stats
- Admin "Team" page: change roles, delete users
- Centralized error handling and consistent JSON errors

## Architecture
```
React (Vite)  ──HTTPS + Bearer JWT──▶  Express REST API  ──Mongoose──▶  MongoDB Atlas
 pages / context / services            routes → middleware → controllers      User, Task
```
Request flow: `route` → `protect` (verify JWT) → `authorize('admin')` (RBAC, where needed) → `controller` → `model`.

```
taskflow/
├── client/                 # React app
│   └── src/ components/ pages/ context/ services/
└── server/
    ├── config/db.js
    ├── models/             # User, Task
    ├── controllers/        # auth, user, task
    ├── routes/
    ├── middleware/         # auth (JWT + RBAC), error handler
    ├── seed.js             # demo data
    └── server.js
```

## Permissions
| Action | Admin | Member |
|---|---|---|
| View tasks | all | assigned to / created by them |
| Create task | for anyone | for themselves |
| Update status | any task | own tasks |
| Edit task details | any task | tasks they created |
| Delete task | any task | tasks they created |
| Manage users / roles | yes | no (403) |

## API reference
Base URL: `/api` — send `Authorization: Bearer <token>` on protected routes.

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/register` | public | Create member account |
| POST | `/auth/login` | public | Returns `{ token, user }` |
| GET | `/auth/me` | any user | Current user |
| GET | `/tasks` | any user | List (filters: `status`, `priority`, `search`) |
| GET | `/tasks/stats` | any user | Counts by status |
| POST | `/tasks` | any user | Create task |
| PUT | `/tasks/:id` | owner / admin | Update task |
| DELETE | `/tasks/:id` | creator / admin | Delete task |
| GET | `/users` | admin | List users |
| PATCH | `/users/:id/role` | admin | Set role |
| DELETE | `/users/:id` | admin | Delete user |

## Run locally
Requirements: Node 18+, a MongoDB Atlas (or local) connection string.

```bash
# 1. Server
cd server
cp .env.example .env        # fill in MONGO_URI and JWT_SECRET
npm install
npm run seed                # optional demo users + tasks
npm run dev                 # http://localhost:5000

# 2. Client (new terminal)
cd client
cp .env.example .env
npm install
npm run dev                 # http://localhost:5173
```
Demo logins after seeding: `admin@taskflow.com / admin123`, `member@taskflow.com / member123`.

To make someone an admin without the seed: register, then in Atlas set `role: "admin"` on that user.

## Deployment
**1. Database — MongoDB Atlas**: create a free cluster, add a database user, allow network access (`0.0.0.0/0` for class projects), copy the connection string.

**2. API — Render** (Web Service)
- Root directory `server`, build `npm install`, start `npm start`
- Env vars: `MONGO_URI`, `JWT_SECRET`, `CLIENT_URL` (your frontend URL), `NODE_ENV=production`

**3. Client — Vercel or Netlify**
- Root directory `client`, build `npm run build`, output `dist`
- Env var: `VITE_API_URL=https://<your-render-app>.onrender.com/api`
- Netlify: `public/_redirects` is included for React Router. Vercel: SPA fallback is automatic for Vite.

**AWS alternative**: API on EC2 (Node + PM2 + Nginx), client built and hosted on S3 (+ CloudFront), same Atlas database.

## Manual test checklist
- [ ] Register → logged in as member
- [ ] Member creates, edits, deletes own task; cannot open `/users`
- [ ] Admin assigns task to member; member sees it and updates status
- [ ] Member calling `GET /api/users` directly gets 403
- [ ] Wrong password → clear error; expired/invalid token → redirected to login

## Git workflow
Use feature branches (`feat/auth`, `feat/tasks`, `feat/deploy`) and small commits, e.g. `feat: add JWT auth middleware`. Never commit `.env`.

## Future improvements
Pagination, input validation with Joi/Zod, refresh tokens, comments on tasks, email notifications, unit/integration tests (Jest + Supertest).
