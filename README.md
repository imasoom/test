# Medical Records API - FastAPI Backend

A RESTful API backend for managing medical records, access grants, and access requests using FastAPI and SQLite.

## Features

- **Medical Records CRUD**: Create, Read, Update, Delete medical records
- **Access Grants Management**: Manage doctor access to medical records
- **Access Requests**: Handle pending access requests from doctors
- **Statistics**: Get dashboard statistics (total records, active access, pending requests)
- **Auto-generated API Docs**: Swagger UI available at `/docs`

## Tech Stack

- **FastAPI**: Modern Python web framework
- **SQLAlchemy**: ORM for database operations
- **SQLite**: Lightweight database
- **Pydantic**: Data validation
- **Uvicorn**: ASGI server

## Setup

### 1. Create Virtual Environment

```bash
cd backend
uv venv
source .venv/bin/activate
```

### 2. Install Dependencies

```bash
uv pip install -r requirements.txt
```

### 3. Run the Server

```bash
uvicorn main:app --reload --port 8000
```

The API will be available at `http://127.0.0.1:8000`

### 4. Seed Initial Data

```bash
curl -X POST http://127.0.0.1:8000/api/seed-data
```

## API Endpoints

### Medical Records

- `GET /api/records` - Get all medical records
- `GET /api/records/{record_id}` - Get a specific record
- `POST /api/records` - Create a new record
- `PUT /api/records/{record_id}` - Update a record
- `DELETE /api/records/{record_id}` - Delete a record

### Access Grants

- `GET /api/access-grants` - Get all access grants
- `POST /api/access-grants` - Create a new access grant
- `DELETE /api/access-grants/{grant_id}` - Revoke an access grant

### Access Requests

- `GET /api/access-requests` - Get all access requests (filter by status)
- `POST /api/access-requests` - Create a new access request
- `PUT /api/access-requests/{request_id}` - Update request status

### Statistics

- `GET /api/stats` - Get dashboard statistics

## API Documentation

Visit `http://127.0.0.1:8000/docs` for interactive Swagger UI documentation.

## Database

The SQLite database `medical_records.db` is created automatically in the backend directory when you first run the server.

## CORS

CORS is configured to allow requests from:
- `http://localhost:3000`
- `http://127.0.0.1:3000`

## Sample Data

The seed data endpoint creates:
- 4 medical records
- 3 access grants
- 1 pending access request
