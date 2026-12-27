# Airline Booking System — Microservices

A modular backend airline reservation platform built with **Node.js**, **Express 5**, **MySQL**, **Sequelize**, and **RabbitMQ**. Instead of a single monolith, the system is split into four independently deployable services—each focused on a single domain—connected through an API Gateway, internal HTTP calls, and an asynchronous message queue.

### What This Project Covers

- **API Gateway & Access Control:** Centralized entry point with IP rate limiting, JWT authentication, and role-based access control (`admin`, `customer`, `airplane_company`).

- **Flight Inventory & Search:** Full CRUD for airplanes, cities, airports, and flights, filtered/sorted search, seat maps, and row-locked seat inventory updates.

- **Concurrent Booking & Expiry:** `SERIALIZABLE` transactions and composite unique seat locks prevent double-booking, idempotency keys guard payment calls, and scheduled `node-cron` sweeps release abandoned reservations.

- **Async Notifications:** Payment confirmations publish durable events to RabbitMQ (`notificationQueue`), allowing email rendering and Gmail SMTP delivery to run independently of the booking path.

---

## Architecture

![System Architecture](./docs/system-architecture.svg)

![Booking Lifecycle](./docs/booking-lifecycle.svg)

---

## Services

### 1. Auth Service & API Gateway
Repository: [`AIRLINE-AUTH-SERVICE`](https://github.com/Kanishkverma777/AIRLINE-AUTH-SERVICE)

![Auth Service Internal Architecture](./docs/auth-service.svg)

- **Role:** Central entry point handling user authentication, role-based access control (RBAC), rate limiting, and reverse proxying to downstream services.

- **Database Tables:** `Users`, `Roles`, `User_Roles` (MySQL).

- **Main Tech:** Express 5, `jsonwebtoken`, `bcrypt`, `http-proxy-middleware`, `express-rate-limit`, Sequelize.

- **Key Routes:**

  - `POST /api/v1/users/signup` — register user (default role: `customer`)

  - `POST /api/v1/users/signin` — authenticate and issue JWT

  - `POST /api/v1/users/roles` — assign role (requires `admin` JWT)

  - `/AirlineServices/*` — reverse proxy to Search Service

  - `/BookingServices/*` — JWT-verified reverse proxy to Booking Service

- **Problems Solved:** Centralizes authentication and rate limiting (`20 req / 2 min` per IP), hides internal service ports behind clean prefixes, and enforces admin-only role management.

---

### 2. Search Service
Repository: [`AIRLINE-BOOKING`](https://github.com/Kanishkverma777/AIRLINE-BOOKING)

![Search Service Internal Architecture](./docs/search-service.svg)

- **Role:** Manages flight inventory and exposes filtered flight search, seat maps, and locked seat-count updates.

- **Database Tables:** `Airplanes`, `Cities`, `Airports`, `Flights`, `Seats` (MySQL).

- **Main Tech:** Express 5, Sequelize, `mysql2`.

- **Key Routes:**

  - CRUD on `/api/v1/airplanes`, `/api/v1/cities`, `/api/v1/airports`

  - `POST /api/v1/flights` — create flight

  - `GET /api/v1/flights` — search with `trips`, `price`, `travellers`, `tripDate`, `sort`

  - `GET /api/v1/flights/:id` — flight details

  - `GET /api/v1/flights/:id/seats` — physical seat layout for the flight's airplane

  - `PATCH /api/v1/flights/:id/seats` — increment/decrement remaining `totalSeats`

- **Problems Solved:** Prevents lost updates and overselling on concurrent seat count changes using parameterized `SELECT ... FOR UPDATE` row-level locks inside a database transaction.

---

### 3. Booking Service
Repository: [`AIRLINE-BOOKING-SERVICE`](https://github.com/Kanishkverma777/AIRLINE-BOOKING-SERVICE)

![Booking Service Internal Architecture](./docs/booking-service.svg)

- **Role:** Owns the reservation lifecycle—validating flights and seats, locking seats, confirming payments, expiring unpaid bookings, and publishing confirmation events.

- **Database Tables:** `Bookings`, `SeatBookings` (MySQL).

- **Main Tech:** Express 5, Sequelize, `axios`, `amqplib`, `node-cron`.

- **Key Routes:**

  - `POST /api/v1/booking` — validate flight/seats, lock seats, and create `initiated` booking

  - `POST /api/v1/booking/payment` — confirm payment (requires `x-idempotency-key` header) and publish `BOOKING_CONFIRMATION` to RabbitMQ

- **Connections:** Calls Search Service (`GET /flights/:id`, `GET /flights/:id/seats`, `PATCH /flights/:id/seats`) and publishes durable messages to RabbitMQ (`notificationQueue`).

- **Problems Solved:**

  - **Double-booking:** Uses `SERIALIZABLE` transactions plus a composite `UNIQUE (flightId, seatId)` index in `SeatBookings`, returning `409 Conflict` on duplicate selections or deadlocks.

  - **Abandoned seat holds:** A `node-cron` job (every 30 min) releases `SeatBookings`, restores `totalSeats` (`decrease: false`), and cancels bookings unpaid for over 10 min.

  - **Duplicate payments:** Guards payment calls with an `x-idempotency-key` header.

---

### 4. Notification Service
Repository: [`AIRLINE-REMINDER-SERVICE`](https://github.com/Kanishkverma777/AIRLINE-REMINDER-SERVICE)

![Notification Service Internal Architecture](./docs/notification-service.svg)

- **Role:** Handles asynchronous email delivery for booking confirmations and stores email tickets.

- **Database Table:** `Tickets` (`NOTIFICATIONS` MySQL DB).

- **Main Tech:** Express 5, `amqplib`, Nodemailer (Gmail SMTP), Sequelize.

- **Key Routes & Consumer:**

  - RabbitMQ consumer on `notificationQueue` — renders `BOOKING_CONFIRMATION` HTML template and sends email via Gmail SMTP

  - `POST /api/v1/tickets` — create ticket record

  - `GET /api/v1/info` — service info

- **Problems Solved:** Decouples slow SMTP delivery from payment confirmation APIs, keeping bookings responsive, and escapes all dynamic values to prevent HTML injection in emails.

---

## Core Tech Stack

- **Backend:** Node.js, Express 5 (CommonJS)

- **Database & ORM:** MySQL 8, Sequelize 6, `mysql2`, `sequelize-cli`

- **Auth & Gateway:** `jsonwebtoken`, `bcrypt`, `http-proxy-middleware`, `express-rate-limit`

- **Messaging & Scheduling:** RabbitMQ (`amqplib`), `node-cron`, `axios`

- **Email & Tooling:** Nodemailer (Gmail SMTP), `dotenv`, `http-status-codes`, Winston

---

## Prerequisites & Setup

Requires **Node.js 18+**, **MySQL 8+**, **RabbitMQ**, and a **Gmail App Password**.

Each service uses its own gitignored `.env` and `src/config/config.json` (**never commit real credentials**).

### Environment Variables

| Service | Required `.env` Keys |
| :--- | :--- |
| `AIRLINE AUTH SERVICE` | `PORT`, `SALT_ROUNDS`, `JWT_SECRET`, `EXPIRES_IN`, `AIRLINE_SERVICE_URL`, `BOOKING_SERVICE_URL` |
| `AIRLINE SEARCH SERVICE` | `PORT` |
| `AIRLINE BOOKING SERVICE` | `PORT`, `FLIGHT_SEARCH_SERVICE`, `QUEUE_NAME`, `RABBITMQ_URL` |
| `AIRLINE NOTIFICATION SERVICE` | `PORT`, `GMAIL`, `GMAIL_PASSWORD`, `RABBITMQ_URL`, `QUEUE_NAME` |

### Run Locally

Inside each service folder:

```bash
npm install
# Create .env and src/config/config.json with your local MySQL credentials
cd src && npx sequelize-cli db:migrate
```

**Seed data:**

- **Auth Service:** `cd src && npx sequelize-cli db:seed:all`

- **Search Service** (run in dependency order):
  ```bash
  cd src
  npx sequelize-cli db:seed --seed 20261116100911-add.airplane.js
  npx sequelize-cli db:seed --seed 20261129153209-add.city.js
  npx sequelize-cli db:seed --seed 20261129153147-add.airport.js
  npx sequelize-cli db:seed --seed 20261129153135-add.flight.js
  npx sequelize-cli db:seed --seed 20261201190633-add.seat.js
  ```

Start all four services (Search & Notification first, then Booking & Auth):

```bash
npm run dev
```

> Pass JWTs in the `x-access-token` header. Health endpoint on each service: `GET /api/v1/info` (Auth requires JWT on `/api/v1/info`).

---

## Folder Structure (per Service)

```text
src/
├── config/         # Environment, Sequelize, RabbitMQ, Mailer, Logger
├── routes/         # Express route definitions (v1, v2)
├── middleware/     # Validation, JWT & RBAC guards
├── controllers/    # Request/response handlers
├── services/       # Business logic & inter-service calls
├── repositories/   # Database access & row-locking queries
├── models/         # Sequelize models & associations
├── migrations/     # Schema migrations
├── seeders/        # Seed data (Auth & Search)
├── templates/      # HTML email templates (Notification)
└── utils/          # AppError, enums, cron jobs, helpers
```

---

## Known Limitations / Roadmap

- Auth, Search, and Booking share the `FLIGHTS` MySQL DB in dev; split into per-service databases for production.

- Forward verified user identity from the Gateway to Booking and protect Search write routes and `POST /api/v1/tickets`.

- Replace in-memory payment idempotency with Redis/DB storage and add RabbitMQ DLQ/retries plus a transactional outbox.

- Add automated tests, `.env.example` templates, and a root `docker-compose.yml`.

---

## Author & License

**Kanishk Verma** · **ISC** License.
