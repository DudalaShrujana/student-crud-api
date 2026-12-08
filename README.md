# Student CRUD API

A REST API for managing student records using FastAPI and SQLite.

## Features
- Create student records
- Retrieve all students or one student by ID
- Update student records
- Delete student records
- Validate names, courses, and email addresses
- Prevent duplicate email addresses
- Handle missing records with appropriate errors
- Store records persistently using SQLite

## Technologies
- Python
- FastAPI
- SQLite
- Pydantic
- Uvicorn

## Prerequisites
- Python 3.10 or later
- pip

## Installation

Clone the repository and start the server:

```bash
git clone [https://github.com/DudalaShrujana/student-crud-api.git](https://github.com/DudalaShrujana/student-crud-api.git)
cd student-crud-api
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
