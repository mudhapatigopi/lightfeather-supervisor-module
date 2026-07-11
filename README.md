# Supervisor Management Notification Module

A module for LightFeather's internal management system that lets any employee submit
their contact info to be notified of announcements from a specific supervisor.

- **Backend:** Java 17 / Spring Boot 3 REST microservice
- **Frontend:** Angular 17 SPA
- **Containerization:** Docker + Docker Compose

## Architecture

```
lightfeather-supervisor-module/
├── backend/     Spring Boot microservice (GET /api/supervisors, POST /api/submit)
├── frontend/    Angular UI (notification form)
└── docker-compose.yml
```

The backend loads the current supervisor list on demand from LightFeather's upstream
managers API, filters/sorts/formats it, and exposes it at `GET /api/supervisors`.
`POST /api/submit` validates and logs notification requests to the backend console
(per the challenge spec, no data is persisted or forwarded to another service).

The frontend is a single form (reactive forms) that populates the supervisor dropdown
from the backend and posts submissions to it, showing validation/server errors inline
and clearing the form on success.

## Prerequisites

- Docker and Docker Compose (this is the only requirement to run the module)

For local (non-Docker) development you'll additionally want:
- Java 17 and Maven 3.9+ for the backend
- Node.js 20+ and npm for the frontend

## Running with Docker (recommended)

From the repository root:

```bash
docker compose up --build
```

This builds and starts both containers:

- **Backend** → http://localhost:8080 (endpoints under `/api`)
- **Frontend** → http://localhost:4200

Open http://localhost:4200 in your browser to use the form. The frontend's nginx
container proxies `/api/*` requests to the backend container, so no additional
configuration is needed.

To stop:

```bash
docker compose down
```

## Running locally without Docker

### Backend

```bash
cd backend
mvn spring-boot:run
```

The service starts on http://localhost:8080.

### Frontend

```bash
cd frontend
npm install
npm start
```

The dev server starts on http://localhost:4200 and talks to the backend at
`http://localhost:8080/api` (see `src/environments/environment.ts`).

## API Reference

### `GET /api/supervisors`

Returns a JSON array of formatted supervisor strings, e.g.:

```json
["b - Cremin, Elijah", "b - Denesik, Kobe", "u - Olson, Karson"]
```

Supervisors with a purely numeric jurisdiction are filtered out. Results are sorted
by jurisdiction, then last name, then first name.

### `POST /api/submit`

Request body:

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "phoneNumber": "555-123-4567",
  "supervisor": "b - Cremin, Elijah"
}
```

- `firstName`, `lastName`, and `supervisor` are required. `firstName`/`lastName`
  must contain letters only.
- `email` and `phoneNumber` are optional but validated as email/phone formats when
  present.
- On success (`200`), the request is logged to the backend console and a success
  message is returned.
- On failure (`400`), a JSON error response is returned listing the validation
  problems.

## Testing

```bash
cd backend
mvn test
```

Covers the supervisor filtering/sorting/formatting logic in `SupervisorServiceTest`.

## Notes

- This assignment is fictitious; the code here is not part of any real LightFeather
  system.
