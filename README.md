# Task API

A simple in-memory CRUD API for managing a to-do list, built with Node.js and Express as part of the FlyRank Backend Internship (Week 2, Assignment A1).

## Features
- Full CRUD on tasks (Create, Read, Update, Delete)
- In-memory storage (no database — data resets on server restart)
- Input validation with proper HTTP status codes
- Interactive API docs via Swagger UI

## Install & Run

```bash
npm install
node index.js
```

The server starts on `http://localhost:3000`.

## Endpoints

| Method | Path        | Description         |
|--------|-------------|----------------------|
| GET    | /           | API info             |
| GET    | /health     | Health check         |
| GET    | /tasks      | List all tasks       |
| GET    | /tasks/:id  | Get a single task    |
| POST   | /tasks      | Create a new task    |
| PUT    | /tasks/:id  | Update a task        |
| DELETE | /tasks/:id  | Delete a task        |

## Interactive Docs (Swagger UI)

Once the server is running, visit:http://localhost:3000/docs
## Notes

Data is stored in memory only — restarting the server resets tasks back to the 3 seed examples. This is intentional for this stage of the assignment; persistence with a real database comes in a later week.