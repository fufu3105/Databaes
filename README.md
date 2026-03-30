# TicketBox Event System

This is a full-stack event ticketing and management system built with:

- `frontend`: React + Vite
- `backend`: Express.js + MySQL
- `db`: schema, stored procedures, functions, and sample data

The project is designed to simulate a complete event workflow, including event creation, ticket booking, payment, and reporting in a single system.

## Main Features

- Browse the event list and view event details
- User login
- Ticket booking and order creation
- QR code payment flow
- View purchased tickets
- Update account information
- Organizers can create, update, and delete events
- Organizers can manage event sessions
- Revenue statistics and reporting using MySQL stored procedures and functions

## Tech Stack

- Frontend: React 19, React Router, Axios, Vite
- Backend: Node.js, Express 5, MySQL2, Dotenv, CORS
- Database: MySQL

## Project Structure

```text
Databaes-main/
|-- backend/
|   |-- controllers/
|   |-- routes/
|   |-- utils/
|   |-- db.js
|   |-- server.js
|   `-- package.json
|-- db/
|   |-- 1.schema.sql
|   |-- 1.1_sample_data.sql
|   `-- 2.procedure.sql
|-- frontend/
|   |-- public/
|   |-- src/
|   |-- package.json
|   `-- vite.config.js
|-- .env
`-- README.md
```

## Requirements

- Node.js 18 or later
- npm
- MySQL 8 or later

## Database Setup

1. Create a MySQL database, for example:

```sql
CREATE DATABASE ticketboxdb;
```

2. Run the SQL scripts inside the [`db`](./db) folder in this order:

- `db/1.schema.sql`
- `db/1.1_sample_data.sql`
- `db/2.procedure.sql`

## Environment Configuration

The backend reads the `.env` file from the project root. Example:

```env
PORT=5000

DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_NAME=
```

Update `DB_USER`, `DB_PASSWORD`, and `DB_NAME` to match your local environment before starting the backend.

## Install Dependencies

### Backend

```bash
cd backend
npm install
```

### Frontend

```bash
cd frontend
npm install
```

## Run the Project

Open two separate terminals:

### Start the backend

```bash
cd backend
npm run dev:server
```

The backend runs by default at `http://localhost:5000`.

### Start the frontend

```bash
cd frontend
npm run dev
```

The frontend runs by default at `http://localhost:5173`.

`Vite` is configured to proxy `/api` requests to `http://localhost:5000`, so the frontend can call the backend API directly using the `/api` prefix.

## Main API Groups

- Public events: `/api/events`, `/api/events/:id`
- Login: `/api/auth/login`
- Orders: `/api/orders`
- Payment: `/api/payment/qr/:orderId`, `/api/payment/confirm/:orderId`
- My tickets: `/api/my/tickets`
- Organizer events: `/api/my/events`
- Event administration: `/api/admin/events`
- Session management: `/api/admin/sessions`
- Reports: `/api/admin/reports/*`, `/api/admin/functions/*`, `/api/admin/stats/revenue`

## Notes

- The frontend uses React Router to separate public pages, user account pages, and organizer/admin areas.
- The backend is organized with `routes` and `controllers`, making it easier to maintain and extend.
- The reporting features rely on MySQL stored procedures and functions instead of handling all reporting logic at the application layer.
