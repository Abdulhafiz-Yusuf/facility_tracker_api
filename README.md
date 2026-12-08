# Facility Tracker API

A Spring Boot REST API for managing **Islamic-finance facilities** end to end: customers, financing facilities (Murabaha, Ijarah, Mudarabah), repayments/payments, and role-based staff accounts.

The service handles the full facility lifecycle — from a pending application through approval, activation, and closure once the outstanding balance is repaid — with JWT authentication, Flyway-managed schema migrations, and PostgreSQL persistence.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Domain Model](#domain-model)
- [Business Rules](#business-rules)
- [Security Model](#security-model)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Configuration](#configuration)
  - [Database Setup](#database-setup)
  - [Run the Application](#run-the-application)
  - [Run with Docker](#run-with-docker)
- [API Reference](#api-reference)
  - [Authentication](#authentication)
  - [Staff Administration](#staff-administration)
  - [Customers](#customers)
  - [Facilities](#facilities)
  - [Payments](#payments)
- [End-to-End Example](#end-to-end-example)
- [Error Handling](#error-handling)
- [Database Migrations](#database-migrations)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Known Limitations / Roadmap](#known-limitations--roadmap)

---

## Overview

Facility Tracker models a small Islamic-finance back office:

- A **Customer** goes through KYC (`PENDING`, `VERIFIED`, `REJECTED`).
- A Customer can hold multiple **Facilities**, each with a type, principal, profit rate, and a status that follows a strict state machine.
- **Payments** are recorded against a facility. The API tracks the outstanding balance and automatically closes a facility when it is fully repaid.
- **Users** authenticate with email/password and receive a JWT. Roles are `MANAGER`, `STAFF`, and `CUSTOMER`. Managers can provision staff accounts with one-time temporary passwords.

The codebase is organized by feature (`auth`, `customer`, `facility`, `payment`, `staff`, `user`) with shared infrastructure in `config` and `common`.

---

## Tech Stack

| Area | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 (Web MVC, Data JPA, Security, Validation) |
| Database | PostgreSQL |
| Migrations | Flyway (`flyway-database-postgresql`) |
| Auth | JWT via `jjwt` 0.12.6, BCrypt password hashing |
| Persistence | Spring Data JPA / Hibernate |
| Boilerplate | Lombok |
| Build | Maven (Maven Wrapper included) |
| Container | Multi-stage `Dockerfile` (Temurin 21 JDK → JRE) |

---

## Domain Model

```text
app_user 1 ─── 0..1 customer ─── 1..* facility ─── 1..* payment
   1
   └────── 0..1 staff
```

| Entity | Table | Key fields |
| --- | --- | --- |
| `User` | `app_user` | `email` (login), `password_hash`, `role`, `must_change_password` |
| `Customer` | `customer` | `full_name`, `email`, `kyc_status`, `user_id` |
| `Staff` | `staff` | `full_name`, `email`, `user_id` |
| `Facility` | `facility` | `customer_id`, `facility_type`, `principal`, `profit_rate`, `status`, `start_date` |
| `Payment` | `payment` | `facility_id`, `amount_paid`, `payment_date` |

**Enumerations**

- `Role`: `MANAGER`, `STAFF`, `CUSTOMER`
- `KycStatus`: `PENDING`, `VERIFIED`, `REJECTED`
- `FacilityType`: `MURABAHA`, `IJARAH`, `MUDARABAH`
- `FacilityStatus`: `PENDING`, `APPROVED`, `ACTIVE`, `CLOSED`, `REJECTED`

Entities are kept intentionally flat: relationships are stored as foreign-key IDs rather than JPA associations, which keeps loading predictable and makes future service extraction easier.

---

## Business Rules

### Facility lifecycle

Status transitions are enforced in `Facility.transitionTo(...)`; any other transition returns **409 Conflict**.

```text
PENDING ──► APPROVED ──► ACTIVE ──► CLOSED
   │
   └──────► REJECTED

CLOSED and REJECTED are terminal.
```

- A new facility is always created as `PENDING`.
- `start_date` is set automatically when a facility becomes `ACTIVE`.
- A customer cannot have two `PENDING` facilities of the same type (409 Conflict).

### Payments

- Payments are only accepted for a facility whose status is `ACTIVE`.
- A payment may not exceed the current outstanding balance.
- Outstanding balance is currently calculated as `principal - SUM(amount_paid)`.
- When a payment reduces the outstanding balance to exactly zero, the facility is automatically transitioned to `CLOSED`.
- Payment responses include the outstanding balance **after that payment**, computed from payments up to and including that payment ID.

> Note: the profit rate is stored on the facility but is not yet included in the outstanding-balance calculation.

---

## Security Model

- **Stateless JWT authentication.** Clients send `Authorization: Bearer <token>`.
- Tokens are signed with HMAC-SHA using `JWT_SECRET` and expire after **24 hours** (`app.jwt.expiration-ms: 86400000`).
- Passwords are hashed with BCrypt; plaintext passwords are never stored.

### Roles and access

| Role | Capabilities |
| --- | --- |
| `CUSTOMER` | Self-registers via `/auth/register`; can access authenticated endpoints |
| `STAFF` | Created by a manager; accesses authenticated endpoints |
| `MANAGER` | Full access, including staff creation at `/admin/staff` |

**Public endpoints:** `POST /auth/register`, `POST /auth/login`, and the health paths `"/"`, `/api/health`, `/actuator/health`.
**Everything else requires authentication.**
`POST /admin/staff` requires `ROLE_MANAGER`.

### Forced password change

- The bootstrap manager is seeded with `must_change_password = true`.
- Newly created staff also start with `must_change_password = true` and receive a randomly generated temporary password **once** in the create-staff response.
- While `must_change_password` is true, every endpoint except `POST /auth/change-password` returns **403** with `"Password change required before accessing this resource"`.

### Bootstrap manager

On startup, `InitialManagerSeeder` creates the first manager account **only if no `MANAGER` user exists**, using:

- `BOOTSTRAP_MANAGER_EMAIL`
- `BOOTSTRAP_MANAGER_PASSWORD`

Log in with those credentials, then immediately call `/auth/change-password`.

> Resource-level authorization (e.g. a customer only seeing their own facilities) is not yet enforced. Any authenticated user can currently call the customer, facility, and payment endpoints.

---

## Getting Started

### Prerequisites

- **Java 21** (JDK)
- **PostgreSQL** (a running instance)
- No global Maven required — use the included `./mvnw`

### Configuration

Configuration lives in `src/main/resources/application.yaml` and is supplied through environment variables:

| Variable | Description |
| --- | --- |
| `SPRING_DATASOURCE_URL` | JDBC URL, e.g. `jdbc:postgresql://localhost:5432/facility_tracker` |
| `DB_USERNAME` | PostgreSQL username |
| `DB_PASSWORD` | PostgreSQL password |
| `JWT_SECRET` | HMAC signing secret; use at least 32 bytes |
| `BOOTSTRAP_MANAGER_EMAIL` | Email for the initial manager account |
| `BOOTSTRAP_MANAGER_PASSWORD` | Password for the initial manager account |

A template is provided at `.env.example`:

```bash
cp .env.example .env
# edit .env, then add the JWT and bootstrap values (they are not in the template)
```

Spring Boot does **not** load `.env` automatically. Export the values into your shell, or configure them in your IDE / process manager:

```bash
set -a
source .env
set +a
```

Example `.env`:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/facility_tracker
DB_USERNAME=facility_user
DB_PASSWORD=super_secret_password
JWT_SECRET=replace-with-a-long-random-secret-at-least-32-bytes
BOOTSTRAP_MANAGER_EMAIL=manager@example.com
BOOTSTRAP_MANAGER_PASSWORD=ChangeMe123!
```

### Database Setup

The schema is created and versioned by Flyway on application startup — do **not** create tables manually. You only need an empty database:

```bash
createdb facility_tracker
# or:
# psql -U postgres -c "CREATE DATABASE facility_tracker;"
```

### Run the Application

```bash
./mvnw spring-boot:run
```

Or build and run the jar:

```bash
./mvnw clean package
java -jar target/facility_tracker-api-0.0.1-SNAPSHOT.jar
```

The API listens on **`http://localhost:8080`**.

DevTools is on the classpath, so the app restarts automatically during development when classes change.

### Run with Docker

The multi-stage `Dockerfile` builds the jar and runs it on a slim JRE image:

```bash
docker build -t facility-tracker-api .
docker run --rm -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/facility_tracker \
  -e DB_USERNAME=facility_user \
  -e DB_PASSWORD=super_secret_password \
  -e JWT_SECRET=replace-with-a-long-random-secret-at-least-32-bytes \
  -e BOOTSTRAP_MANAGER_EMAIL=manager@example.com \
  -e BOOTSTRAP_MANAGER_PASSWORD=ChangeMe123! \
  facility-tracker-api
```

> `docker-compose.yml` exists but is currently empty; use the single-container command above or add a Compose service for the API and a PostgreSQL service.

---

## API Reference

Base URL: `http://localhost:8080`

Unless noted as **Public**, requests require the header:

```http
Authorization: Bearer <JWT>
```

### Authentication

#### `POST /auth/register` — Public

Creates a `CUSTOMER` user and a matching customer profile with KYC `PENDING`.

```json
{
  "email": "abdul@example.com",
  "password": "secret123",
  "fullName": "Ammar Abdulhafiz"
}
```

**201 Created**

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "role": "CUSTOMER",
  "mustChangePassword": false
}
```

The role is always `CUSTOMER`; callers cannot choose their own role.

#### `POST /auth/login` — Public

```json
{
  "email": "manager@example.com",
  "password": "ChangeMe123!"
}
```

**200 OK** — same response shape as register (including `mustChangePassword`).

#### `POST /auth/change-password` — Authenticated

```json
{
  "oldPassword": "ChangeMe123!",
  "newPassword": "MyNewStrongPassword"
}
```

`newPassword` must be at least 8 characters.

**200 OK**

```json
{
  "message": "Password changed successfully.",
  "mustChangePassword": false,
  "success": true
}
```

### Staff Administration

#### `POST /admin/staff` — `MANAGER` only

Creates a `User` with `must_change_password = true` plus a `Staff` profile, and returns a generated temporary password **once**.

```json
{
  "email": "staff@example.com",
  "fullName": "Sara Ahmed",
  "role": "STAFF"
}
```

**201 Created**

```json
{
  "staffId": 1,
  "email": "staff@example.com",
  "temporaryPassword": "k7@Qm2xR!p4Z"
}
```

### Customers

#### `POST /customers` — Authenticated

```json
{
  "fullName": "Ammar Abdulhafiz",
  "email": "abdul@example.com"
}
```

**201 Created**

```json
{
  "id": 1,
  "fullName": "Ammar Abdulhafiz",
  "email": "abdul@example.com",
  "kycStatus": "PENDING",
  "createdAt": "2026-12-08T10:15:30"
}
```

Returns **409** if the email already exists.

#### `GET /customers/{id}` — Authenticated

Returns one customer, or **404** if not found.

#### `GET /customers` — Authenticated

Returns an array of customers.

### Facilities

#### `POST /facilities` — Authenticated

```json
{
  "customerId": 1,
  "facilityType": "MURABAHA",
  "principal": 50000.00,
  "profitRate": 7.50
}
```

**201 Created**

```json
{
  "id": 1,
  "customerId": 1,
  "facilityType": "MURABAHA",
  "principal": 50000.00,
  "profitRate": 7.50,
  "status": "PENDING",
  "createdAt": "2026-12-08T10:20:00"
}
```

Validation: `principal` must be > 0, `profitRate` must be ≥ 0.
Returns **404** if the customer does not exist; **409** if the customer already has a `PENDING` facility of the same type.

#### `PATCH /facilities/{id}/status` — Authenticated

```json
{
  "status": "APPROVED"
}
```

Returns **200** with the updated facility, or **409** if the transition is not allowed.

Valid transitions: `PENDING → APPROVED | REJECTED`, `APPROVED → ACTIVE`, `ACTIVE → CLOSED`.

#### `GET /facilities/{id}` — Authenticated

Returns a single facility, or **404**.

#### `GET /facilities` — Authenticated

- No query params: all facilities.
- `?customerId={id}`: facilities for that customer.

### Payments

#### `POST /payments` — Authenticated

```json
{
  "facilityId": 1,
  "amountPaid": 10000.00
}
```

**201 Created**

```json
{
  "paymentId": 1,
  "facilityId": 1,
  "amountPaid": 10000.00,
  "outstandingBalance": 40000.00,
  "paymentDate": "2026-12-08",
  "facilityStatus": "ACTIVE"
}
```

Rules enforced with **409 Conflict**:

- Facility must be `ACTIVE`.
- Payment must not exceed the outstanding balance.
- A payment that zeroes the balance closes the facility automatically (`facilityStatus: "CLOSED"`).

#### `GET /payments/{id}` — Authenticated

Returns a payment with the outstanding balance as of that payment.

#### `GET /payments` — Authenticated

- No query params: all payments.
- `?facilityId={id}`: payments for that facility.

---

## End-to-End Example

```bash
BASE=http://localhost:8080

# 1. Log in as the seeded manager
TOKEN=$(curl -s -X POST "$BASE/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"manager@example.com","password":"ChangeMe123!"}' \
  | jq -r '.token')

# 2. Forced password change on first login (required before other calls)
curl -s -X POST "$BASE/auth/change-password" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"oldPassword":"ChangeMe123!","newPassword":"NewStrongPass123"}' | jq

# 3. Log in again to get a fresh token
TOKEN=$(curl -s -X POST "$BASE/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"manager@example.com","password":"NewStrongPass123"}' \
  | jq -r '.token')

# 4. Create a customer
CUSTOMER_ID=$(curl -s -X POST "$BASE/customers" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Ammar Abdulhafiz","email":"abdul@example.com"}' | jq -r '.id')

# 5. Create a facility
FACILITY_ID=$(curl -s -X POST "$BASE/facilities" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"customerId\":$CUSTOMER_ID,\"facilityType\":\"MURABAHA\",\"principal\":50000.00,\"profitRate\":7.50}" \
  | jq -r '.id')

# 6. Approve and activate it
curl -s -X PATCH "$BASE/facilities/$FACILITY_ID/status" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"APPROVED"}' > /dev/null

curl -s -X PATCH "$BASE/facilities/$FACILITY_ID/status" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"ACTIVE"}' > /dev/null

# 7. Record a repayment
curl -s -X POST "$BASE/payments" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"facilityId\":$FACILITY_ID,\"amountPaid\":10000.00}" | jq
```

Sample HTTP requests for the customer endpoints are also available in `api_requests/customers-requests.http` (JetBrains HTTP Client format).

---

## Error Handling

Errors are returned as JSON by `GlobalExceptionHandler`:

```json
{
  "timestamp": "2026-12-08T10:30:00",
  "message": "Facility not found with id 42"
}
```

Validation failures additionally include a field map:

```json
{
  "timestamp": "2026-12-08T10:30:00",
  "message": "Validation failed",
  "errors": {
    "principal": "Principal must be greater than zero"
  }
}
```

| Status | When |
| --- | --- |
| `400 Bad Request` | Bean validation failure on a request body |
| `401 Unauthorized` | Bad login credentials, missing/invalid/expired token |
| `403 Forbidden` | Wrong role, or password change required |
| `404 Not Found` | Referenced customer / facility / payment does not exist |
| `409 Conflict` | Duplicate email, illegal status transition, inactive facility, overpayment |
| `500 Internal Server Error` | Unhandled exception |

---

## Database Migrations

Flyway runs migrations from `src/main/resources/db/migration` at startup:

| Version | Migration |
| --- | --- |
| `V1` | Create `customer` table |
| `V2` | Create `facility` table |
| `V3` | Create `payment` table |
| `V4` | Create `app_user` table |
| `V5` | Create `staff` table |
| `V6` | Add `user_id` to `customer` with FK to `app_user` |

To change the schema, add a new `V{n}__description.sql` file — never edit an applied migration.

---

## Project Structure

```text
facility_tracker_api/
├── src/main/java/com/ay_smart_tech/facility_tracker_api/
│   ├── auth/               # Register/login/change-password + auth DTOs
│   ├── config/             # Security config, JWT filter/service, password filter, manager seeder
│   ├── customer/           # Customer entity, repository, service, controller, DTOs
│   ├── facility/           # Facility entity + status state machine, service, controller, DTOs
│   ├── payment/            # Payment entity, balance calculations, service, controller, DTOs
│   ├── staff/              # Staff provisioning (manager-only)
│   ├── user/               # User entity, Role, UserDetails integration
│   ├── common/exceptions/  # Domain exceptions + global handler
│   └── FacilityTrackerApiApplication.java
├── src/main/resources/
│   ├── application.yaml
│   └── db/migration/       # Flyway SQL migrations
├── src/test/               # Context-load test
├── api_requests/           # Sample .http requests
├── Dockerfile
├── docker-compose.yml      # Placeholder (currently empty)
├── .env.example
└── pom.xml
```

Layering convention: **Controller → Service → Repository**, with request/response DTOs at the boundary and domain logic (status transitions, balance checks) inside the entities/services.

---

## Testing

```bash
./mvnw test
```

The current test suite contains a single Spring context-load test. Because the application boots JPA and Flyway against a real PostgreSQL instance, the test requires the same datasource environment variables as the app (or a test profile / Testcontainers setup added to `src/test/resources`).

---

## Known Limitations / Roadmap

- No per-resource authorization: authenticated users are not scoped to their own customers/facilities/payments.
- `docker-compose.yml` is empty; only the API `Dockerfile` is provided.
- Outstanding balance uses principal only; profit/markup is stored but not applied.
- `customer.user_id` is not populated by `POST /customers` (registration does populate it).
- No pagination or filtering beyond `customerId` / `facilityId` query params.
- No refresh tokens; JWTs are valid for 24 hours.
- Health paths are permitted in security config, but no health endpoint/Actuator dependency is implemented yet.
