# Next.js + Express.js To-Do (Animated)

Submission-ready demo that uses **Next.js** (frontend) and **Express.js** (backend).

## Run locally

### 1) Backend (Express)
```
cd backend
npm install
npm run dev      # or: npm start
# API at http://localhost:5000
```
Test:
```
curl http://localhost:5000/api/health
curl http://localhost:5000/api/tasks
```

### 2) Frontend (Next.js)
```
cd ../frontend
npm install
npm run dev
# App at http://localhost:3000
```
If your backend runs on a different URL/port, set it in `frontend/.env.local`:
```
NEXT_PUBLIC_API_BASE=http://localhost:5000
```

## Endpoints
- `GET  /api/tasks` → list tasks
- `POST /api/tasks` → add task (body: { text, dueDate, dueTime })
- `DELETE /api/tasks/:id` → delete task

## Notes
- Tasks are stored **in-memory** for simplicity (no DB).
- UI is animated and responsive.
- Created on 2025-08-16.
- Tested on laptop but mobile responsiveness minor issue pending.

