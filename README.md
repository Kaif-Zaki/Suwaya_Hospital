# Suwaya Hospital Management System

A full-stack hospital website and management system built with React, Vite, Express, and SQLite.
It provides a modern public-facing healthcare experience plus an admin dashboard for operational tasks such as doctor management, appointment monitoring, and settings updates.

## Live Product Feel

![Suwaya Hospital Home UI](./src/assets/Screenshot%202026-04-28%20at%2001.16.13.png)

## Project Overview

Suwaya Hospital is designed as a single platform for:

- Public users browsing services, doctors, and care information.
- Patients creating appointments online.
- Admins managing doctors, appointments, and e-channeling settings.

## Key Features

- Responsive multi-page frontend (home, doctors, details, booking, appointment, e-channeling).
- Admin dashboard with tabs for dashboard insights, doctor CRUD, appointments, and settings.
- REST API with Express.
- SQLite persistence via `better-sqlite3`.
- Seeded starter data for doctors, services, testimonials, appointments, and admin.
- Environment-based frontend API configuration (`VITE_API_URL`).

## Visual Architecture

```mermaid
flowchart LR
    A[React + Vite Frontend] -->|HTTP /api| B[Express API Server]
    B --> C[(SQLite Database)]
    C --> B
    B --> A
```

## Request Flow (Appointment)

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant API as Express API
    participant DB as SQLite

    U->>F: Submit appointment form
    F->>API: POST /api/appointments
    API->>DB: INSERT appointment
    DB-->>API: Insert result
    API-->>F: 201 + appointment ID
    F-->>U: Confirmation message
```

## Feature Distribution (Visual)

```mermaid
pie showData
    title System Capability Split
    "Public Website" : 40
    "Admin Dashboard" : 35
    "API + Data Layer" : 25
```

## Tech Stack

### Frontend

- React 19
- React Router DOM 7
- Vite 8
- Tailwind CSS 4
- Lucide React icons

### Backend

- Node.js + Express 5
- better-sqlite3
- CORS
- dotenv

## Project Structure

```text
Hospital-System-main/
|-- src/
|   |-- components/
|   |-- pages/
|   |-- services/api.js
|   |-- data/siteContent.js
|   |-- assets/
|-- server/
|   |-- index.js
|   |-- db.js
|   |-- hospital.db
|-- .env.development
|-- .env.production
|-- README.md
```

## API Endpoints

### Doctors

- `GET /api/doctors` - Get all doctors
- `GET /api/doctors/:id` - Get doctor by ID
- `POST /api/doctors` - Create doctor
- `PUT /api/doctors/:id` - Update doctor
- `DELETE /api/doctors/:id` - Delete doctor

### Services and Testimonials

- `GET /api/services` - Get all services
- `GET /api/testimonials` - Get all testimonials

### Appointments

- `GET /api/appointments` - Get all appointments
- `POST /api/appointments` - Create appointment
- `PATCH /api/appointments/:id/status` - Update appointment status (`Pending`, `Confirmed`, `Cancelled`)
- `DELETE /api/appointments/:id` - Delete appointment

### Settings

- `GET /api/settings` - Get e-channeling link setting
- `POST /api/settings` - Upsert e-channeling link setting

### Auth

- `POST /api/login` - Admin login endpoint

## Database Schema

```mermaid
erDiagram
    doctors {
        INTEGER id PK
        TEXT name
        TEXT specialization
        TEXT experience
        TEXT availability
        TEXT place
        TEXT qualifications
        TEXT image
        TEXT bio
        TEXT phone
        TEXT email
        TEXT eChannelLink
    }

    services {
        INTEGER id PK
        TEXT title
        TEXT description
        TEXT icon
    }

    testimonials {
        INTEGER id PK
        TEXT name
        TEXT text
        INTEGER rating
        TEXT role
    }

    appointments {
        INTEGER id PK
        TEXT patient
        TEXT doctor
        TEXT date
        TEXT time
        TEXT status
    }

    settings {
        TEXT key PK
        TEXT value
    }

    admins {
        INTEGER id PK
        TEXT email
        TEXT password
        TEXT name
    }
```

## Local Setup

### 1) Clone and Install

```bash
# Frontend
npm install

# Backend
cd server
npm install
```

### 2) Environment Variables

Frontend uses:

```env
VITE_API_URL=http://localhost:5000/api
```

Already available in `.env.development` and `.env.local`.

### 3) Run the Backend

```bash
cd server
npm start
```

Backend default URL: `http://localhost:5000`

### 4) Run the Frontend

```bash
npm run dev
```

Frontend default URL: `http://localhost:5173`

## Build for Production

```bash
npm run build
npm run preview
```

## Seeded Data Notes

When the backend starts first time, `server/db.js` seeds:

- Doctors
- Services
- Testimonials
- Appointments
- Admin user
- Settings (`echanneling_link`)

Default seeded admin credentials in DB:

- Email: `admin@suwayahospital.lk`
- Password: `admin123`

## Important Implementation Notes

- `src/pages/Login.jsx` currently allows any non-empty email/password for demo navigation.
- Admin page actions currently call backend via hardcoded `http://localhost:5000` in several places.
- API utility file (`src/services/api.js`) uses `VITE_API_URL` and is environment-friendly.

## Deployment Notes

- `.env.production` already points to:
  - `https://suwaya.oncodetechsolution.com/api`
- CORS in backend currently allows:
  - `http://localhost:3000`
  - `http://localhost:5173`
  - `https://suwaya.oncodetechsolution.com`
  - `www.suwaya.oncodetechsolution.com`

## Author Details

- Name: Kaif-Zakey
- Email: kaifzakey22@gmail.com
- Project: Suwaya Hospital Management System
- Domain Context: Digital healthcare platform for Chilaw, Sri Lanka

## Future Improvements

- Replace demo login with secure backend auth + hashed passwords.
- Move all direct fetch calls in admin page to shared API service.
- Add input validation and centralized error handling.
- Add test coverage (frontend and backend).
- Add role-based admin permissions and audit logging.

## License

This project is currently private and maintained by the author.
