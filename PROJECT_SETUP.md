# Medical Records Management System

A full-stack medical records management application with Next.js frontend and FastAPI backend.

## Architecture

- **Frontend**: Next.js 16 with React 19, TypeScript, TailwindCSS
- **Backend**: FastAPI (Python) with SQLite database
- **API Communication**: RESTful API with CORS enabled

## Project Structure

```
pr/
├── app/                    # Next.js app directory
│   ├── page.tsx           # Main dashboard with API integration
│   └── layout.tsx         # Root layout
├── components/            # React components
│   └── tabs/             # Tab components with API integration
│       ├── my-records-tab.tsx      # Records CRUD
│       ├── access-control-tab.tsx  # Access grants management
│       ├── upload-tab.tsx
│       └── settings-tab.tsx
├── backend/              # FastAPI backend
│   ├── main.py          # API routes and endpoints
│   ├── models.py        # SQLAlchemy database models
│   ├── schemas.py       # Pydantic validation schemas
│   ├── database.py      # Database connection
│   ├── requirements.txt # Python dependencies
│   ├── .venv/          # Virtual environment
│   └── medical_records.db  # SQLite database (auto-created)
└── package.json         # Node.js dependencies
```

## Setup Instructions

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create virtual environment with UV:
```bash
uv venv
```

3. Activate virtual environment:
```bash
source .venv/bin/activate
```

4. Install dependencies:
```bash
uv pip install -r requirements.txt
```

5. Start the FastAPI server:
```bash
uvicorn main:app --reload --port 8000
```

6. Seed initial data:
```bash
curl -X POST http://127.0.0.1:8000/api/seed-data
```

The backend will be running at `http://127.0.0.1:8000`
API documentation available at `http://127.0.0.1:8000/docs`

### Frontend Setup

1. Install dependencies:
```bash
npm install --legacy-peer-deps
```

2. Start the development server:
```bash
npm run dev
```

The frontend will be running at `http://localhost:3000`

## Features

### Dashboard
- Real-time statistics from API
  - Total medical records count
  - Active doctor access grants
  - Pending access requests
- Recent access requests display
- Recent medical records table

### My Records Tab
- View all medical records from database
- Search records by name or type
- Share records (updates status to "Shared")
- Delete records with confirmation
- Real-time updates after operations

### Access Control Tab
- View all active access grants
- See doctor details, specialty, hospital
- View record types accessible
- Revoke access with confirmation
- Real-time updates after operations

## API Endpoints

### Medical Records
- `GET /api/records` - List all records
- `GET /api/records/{id}` - Get single record
- `POST /api/records` - Create new record
- `PUT /api/records/{id}` - Update record
- `DELETE /api/records/{id}` - Delete record

### Access Grants
- `GET /api/access-grants` - List all grants
- `POST /api/access-grants` - Create new grant
- `DELETE /api/access-grants/{id}` - Revoke grant

### Access Requests
- `GET /api/access-requests` - List all requests
- `POST /api/access-requests` - Create new request
- `PUT /api/access-requests/{id}` - Update request status

### Statistics
- `GET /api/stats` - Get dashboard statistics

## Running Both Servers

You need to run both servers simultaneously:

**Terminal 1 - Backend:**
```bash
cd backend
source .venv/bin/activate
uvicorn main:app --reload --port 8000
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

## API Configuration

The frontend is configured to communicate with the backend at:
```
http://127.0.0.1:8000/api
```

This is defined in:
- `app/page.tsx` (Dashboard)
- `components/tabs/my-records-tab.tsx`
- `components/tabs/access-control-tab.tsx`

## Database

- SQLite database is automatically created on first run
- Database file: `backend/medical_records.db`
- Schema includes:
  - `medical_records` table
  - `access_grants` table
  - `access_requests` table

## Technologies Used

### Frontend
- Next.js 16 with Turbopack
- React 19
- TypeScript
- TailwindCSS 4
- Radix UI components
- Lucide React icons

### Backend
- FastAPI 0.115.5
- SQLAlchemy 2.0.36
- Pydantic 2.10.3
- Uvicorn 0.32.1
- SQLite

## Development Notes

- Frontend uses `useEffect` to fetch data on component mount
- All API calls include error handling
- CRUD operations trigger data refetch for UI consistency
- Confirmation dialogs for destructive actions (delete, revoke)
- Success messages with auto-dismiss after 3 seconds
