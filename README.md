# DevTrack — Project & Task Management

DevTrack is a small MERN-stack workspace for organizing projects and tracking tasks. Create projects, assign tasks to them, set priority and due dates, update task status, and monitor completion from a dashboard.

## Features
- Project CRUD (create, list, delete; API also supports update and detail retrieval)
- Task CRUD (create, list, update status/details, delete)
- Dashboard counts and per-project completion progress
- Task search, project filter, status filter, priority labels and due dates
- Server-side validation, consistent JSON errors, request logging, Helmet security headers, CORS and API rate limiting
- Responsive React interface

## Technology
- MongoDB Atlas / MongoDB Community Server
- Express.js and Node.js (ES modules)
- React 18 and Vite
- Mongoose, Axios, Lucide React

## Architecture
```text
client/ (React + Vite)
  src/App.jsx                Dashboard and workflows
  src/components/            Task and project modals
  src/services/api.js        Axios API client
  src/styles.css             Responsive UI
       | HTTP / JSON
       v
server/ (Express + Node)
  src/server.js              Middleware and server startup
  src/routes/                Project and task REST endpoints
  src/models/                Mongoose schemas
  src/config/db.js            MongoDB connection
  src/middleware/errors.js    404 and error handling
       | Mongoose
       v
MongoDB (projects and tasks collections)
```

## Requirements
- Node.js 18.18+ (Node 20 LTS recommended)
- npm
- MongoDB Atlas account or local MongoDB instance

## Setup
1. Clone the repository and open its root folder.
2. Configure the backend:
   ```bash
   cd server
   npm install
   ```
   Copy `.env.example` to `.env` and set `MONGODB_URI` to your Atlas connection string or local MongoDB URI. Example local URI: `mongodb://127.0.0.1:27017/devtrack`.
3. Start the backend in the `server` folder:
   ```bash
   npm run dev
   ```
   API health check: `http://localhost:5000/api/health`.
4. In a second terminal, configure and start the frontend:
   ```bash
   cd client
   npm install
   ```
   Copy `.env.example` to `.env` (the default API URL is already `http://localhost:5000/api`), then run:
   ```bash
   npm run dev
   ```
5. Open `http://localhost:5173`.

## API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API health check |
| GET, POST | `/api/projects` | List/create projects |
| GET, PATCH, DELETE | `/api/projects/:id` | Read/update/delete a project |
| GET, POST | `/api/tasks` | List/create tasks; supports `project`, `status`, `priority`, `search` query filters |
| PATCH, DELETE | `/api/tasks/:id` | Update/delete a task |

All request and response bodies use JSON. Invalid IDs, missing projects, schema validation failures, unknown routes and server errors return JSON error messages.

## Testing checklist
After connecting MongoDB and starting both servers, verify:
1. `/api/health` returns `{ "status": "ok", "service": "DevTrack API" }`.
2. Create a project and confirm it appears after a page refresh.
3. Create tasks with different priorities, statuses and due dates.
4. Change a task status and verify dashboard counts and project progress update.
5. Search tasks and filter by status/project.
6. Delete a task; delete a project and confirm its tasks are also removed.
7. Submit an empty/one-character project or task name and confirm validation feedback.
8. Stop the backend and confirm the UI displays a connection error rather than crashing.

Automated unit/integration tests are not included in this starter delivery; the checklist above is the manual smoke-test plan. Add automated tests (for example Vitest/React Testing Library and Supertest) before production use.

## Code0 AI development experience
**Important: complete this section with your actual Code0 usage.** Do not claim the extension was used unless you performed and verified the activities. Suggested evidence-backed activity log:

| Activity | Prompt/task to perform in Code0 | What you must independently verify | Outcome to record |
|---|---|---|---|
| 1. Understand architecture | Ask Code0 to explain the React → Express → MongoDB request flow. | Trace one create-task request through `api.js`, route, model and database. | Record whether the explanation matched the implementation. |
| 2. API development | Ask Code0 to review/add validation for task creation and status updates. | Send valid and invalid requests; inspect HTTP codes and MongoDB documents. | Record verified validation behavior. |
| 3. UI development | Ask Code0 to review the task modal and dashboard state flow. | Create a task, refresh, change status and verify updated counts. | Record the working UI behavior and any fixes. |
| 4. Debugging/refactoring | Ask Code0 to inspect an error you actually encountered and suggest a fix. | Reproduce before/after and run the affected workflow. | Record the bug, accepted fix and regression result. |
| 5. Testing/documentation | Ask Code0 to propose edge cases and review setup instructions. | Run each test and correct any inaccurate documentation. | Record the cases passed/failed. |

Add screenshots of Code0 interactions and the running application to the repository before submission. Describe what Code0 suggested, what you changed, and what you personally verified.

## Known limitations
- No authentication or multi-user access control; this is a single-workspace demo.
- No task assignment, comments, file uploads, notifications or recurring tasks.
- Deleting a project deletes its tasks (intentional cascade behavior).
- Automated test suites and deployment configuration are not included.
- The app requires a reachable MongoDB instance; credentials must remain in the untracked `.env` file.

## Screenshots / demo
Add screenshots under `docs/screenshots/` and embed them here, for example:
```md
![DevTrack dashboard](docs/screenshots/dashboard.png)
```
Add your deployed demo URL here after deployment.

## License
MIT
