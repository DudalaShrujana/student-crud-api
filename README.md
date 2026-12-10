# Student CRUD API

A REST API for managing student records, built with FastAPI, Pydantic (`EmailStr`), and SQLite via Python's built-in `sqlite3` module.

## Project Structure

```text
student-crud-api/
├── main.py
├── requirements.txt
└── .gitignore
```

## Features

- Create, read, update (`PUT`), and delete student records
- Retrieve all students or a single student by ID (`student_id`)
- Input validation for `name`, `email` (`EmailStr`), and `course`
- Duplicate email protection (`409 Conflict` via `sqlite3.IntegrityError`)
- Clear error responses (`404 Not Found` for missing records, `422` for validation errors)
- Health and database table check endpoints (`/` and `/db-check`)
- Persistent storage in SQLite (`students.db`) with automatic table creation on startup
- Interactive API documentation at `/docs`

## Endpoints

| Method | Path | Purpose | Status |
|---|---|---|---|
| `GET` | `/` | API health check | `200` |
| `GET` | `/db-check` | Verify SQLite connection and `students` table | `200` |
| `POST` | `/students` | Create a new student | `201` |
| `GET` | `/students` | List all students ordered by `id` | `200` |
| `GET` | `/students/{student_id}` | Get a single student by ID | `200` / `404` |
| `PUT` | `/students/{student_id}` | Replace a student's details by ID | `200` / `404` / `409` |
| `DELETE` | `/students/{student_id}` | Delete a student by ID | `200` / `404` |

### Example Request & Response

Request:

```bash
curl -X POST [http://127.0.0.1:8000/students](http://127.0.0.1:8000/students) \
  -H "Content-Type: application/json" \
  -d '{"name": "Asha Rao", "email": "asha@example.com", "course": "CSE"}'
```

Response (`201 Created`):

```json
{
  "id": 1,
  "name": "Asha Rao",
  "email": "asha@example.com",
  "course": "CSE"
}
```

Delete response (`200 OK`):

```json
{
  "message": "Student deleted successfully",
  "student_id": 1
}
```

Error status codes:
- `404 Not Found` — `{"detail": "Student not found"}` when a `student_id` does not exist on `GET`, `PUT`, or `DELETE`.
- `409 Conflict` — `{"detail": "A student with this email already exists."}` when `email` duplicates an existing record on `POST` or `PUT`.
- `422 Unprocessable Entity` — returned automatically by FastAPI/Pydantic when fields fail validation (e.g., invalid email format or short `name`/`course`).

## Tech Stack

- Python (`sqlite3` standard library)
- FastAPI
- Pydantic (`EmailStr`, `Field`)
- `email-validator`
- SQLite
- Uvicorn

## Run Locally

Requirements: Python 3.10+.

```bash
git clone [https://github.com/DudalaShrujana/student-crud-api.git](https://github.com/DudalaShrujana/student-crud-api.git)
cd student-crud-api
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000/docs` to test the endpoints interactively.

## Limitations

- No authentication or authorization.
- The `GET /students` endpoint returns all rows without pagination or filtering.
- Uses `PUT` full replacement (`StudentCreate`) rather than `PATCH` partial updates.
- Uses `@app.on_event("startup")` and raw `sqlite3` SQL queries rather than an ORM or lifespan context manager.
- SQLite suits local development and light workloads rather than high-concurrency production traffic.
- No automated `pytest` suite or CI workflow yet.

## Planned Improvements

- Automated tests with `pytest` and a GitHub Actions CI workflow
- Pagination, filtering, and `PATCH` support
- Authentication and FastAPI `lifespan` migration
