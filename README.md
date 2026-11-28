# Medicure - Backend-Only SOA / Microservices Healthcare Platform

Medicure is an academic, production-ready Spring Boot microservices system designed for healthcare patient management, doctor scheduling, appointment booking, automated billing, and notification dispatching.

Built with **Java 17**, **Spring Boot 3.2.3**, **Spring Cloud 2023.0.0**, **Spring Data JPA/Hibernate**, **Spring Security + JWT**, **Netflix Eureka Service Discovery**, **Spring Cloud API Gateway**, **PostgreSQL**, **pgAdmin 4**, and **OpenAPI / Swagger UI**.

---

## 🏗️ Architecture Overview

```text
Postman / Swagger UI / External Client
               │
               ▼ (Port 8080)
   ┌──────────────────────┐
   │ medicure-api-gateway │
   └───────────┬──────────┘
               │
               ▼
 ┌──────────────────────────┐
 │ medicure-eureka-server   │ (Port 8761 Service Discovery)
 └─────────────┬────────────┘
               │
 ┌─────────────┴─────────────────────────────────────────────────────────────────────────┐
 │                                                                                       │
 ▼ (8081)                 ▼ (8082)               ▼ (8083)               ▼ (8084)          │
┌──────────────┐       ┌────────────────┐     ┌───────────────┐     ┌─────────────────────┐│
│ medicure-    │       │ medicure-      │     │ medicure-     │     │ medicure-           ││
│ auth-service │       │ patient-service│     │ doctor-service│     │ appointment-service ││
└──────┬───────┘       └───────┬────────┘     └───────┬───────┘     └──────────┬──────────┘│
       │                       │                      │                        │           │
       ▼                       ▼                      ▼                        ▼           │
 ┌───────────┐           ┌───────────┐          ┌───────────┐            ┌───────────┐     │
 │ DB: auth  │           │DB: patient│          │ DB: doctor│            │DB: appt   │     │
 └───────────┘           └───────────┘          └───────────┘            └───────────┘     │
                                                                               │           │
                                                       Inter-Service REST ────┼───────────┤
                                                       Communication           │           │
                                                                               ▼           │
                                                                      ┌─────────────────┐  │
                                                                      │ medicure-       │◄─┘ (8085)
                                                                      │ billing-service │
                                                                      └────────┬────────┘
                                                                               │
                                                                               ▼
                                                                      ┌─────────────────┐
                                                                      │ medicure-       │ (8086)
                                                                      │ notification    │
                                                                      └─────────────────┘
```

---

## 📱 Microservices Breakdown & Ports

| Service Name | Port | Database Schema | Primary Responsibilities |
| :--- | :--- | :--- | :--- |
| **`medicure-eureka-server`** | `8761` | None | Service Registry and Discovery Server |
| **`medicure-api-gateway`** | `8080` | None | Centralized API Gateway, route forwarding (`lb://`), global CORS |
| **`medicure-auth-service`** | `8081` | `medicure_auth` | User registration, login, BCrypt password hashing, JWT issue & validation |
| **`medicure-patient-service`** | `8082` | `medicure_patient` | Patient profile management, search, and CRUD operations |
| **`medicure-doctor-service`** | `8083` | `medicure_doctor` | Doctor profiles, consultation fees, and doctor schedule/availability |
| **`medicure-appointment-service`** | `8084` | `medicure_appointment` | Appointment booking, double-booking prevention logic, status updates |
| **`medicure-billing-service`** | `8085` | `medicure_billing` | Consultation fees, invoices, billing generation & payment tracking |
| **`medicure-notification-service`** | `8086` | `medicure_notification` | Automated email/SMS notification logging for bookings and payments |

---

## 🔒 Security & Authentication Flow

1. **User Roles**: `ADMIN`, `DOCTOR`, `PATIENT`.
2. **Registration**: `POST /api/auth/register` (Passwords are encrypted using BCrypt).
3. **Login**: `POST /api/auth/login` returns a signed JWT Bearer Token.
4. **Header Format**: Add `Authorization: Bearer <your_jwt_token>` for secured API requests.
5. **Validation**: API Gateway / Inter-Service client can hit `GET /api/auth/validate` to verify token authenticity.

---

## 🔄 Inter-Service Communication Flow

When an appointment is booked (`POST /api/appointments/book`):

```text
Appointment Service
       ├──> 1. RestTemplate -> Patient Service (Validates Patient existence)
       ├──> 2. RestTemplate -> Doctor Service (Validates Doctor & checks double booking)
       ├──> 3. RestTemplate -> Doctor Service (Reserves/locks time slot)
       ├──> 4. RestTemplate -> Billing Service (Generates PENDING invoice)
       └──> 5. RestTemplate -> Notification Service (Sends confirmation email)
```

---

## 🗄️ Database & pgAdmin Configuration

Medicure uses PostgreSQL for all domain services on `localhost:5432`:

- `medicure_auth`
- `medicure_doctor`
- `medicure_appointment`
- `medicure_billing`

### Quickstart with Docker Compose (PostgreSQL + pgAdmin 4)

Run the included `docker-compose.yml` to spin up both PostgreSQL and the pgAdmin 4 web dashboard:

```bash
docker-compose up -d
```

#### Credentials & Access Details:

| Service | Host / URL | User / Email | Password |
| :--- | :--- | :--- | :--- |
| **pgAdmin 4 Web UI** | [http://localhost:5050](http://localhost:5050) | `admin@medicure.com` | `Manikanta@24` |
| **PostgreSQL Database** | `localhost:5432` | `postgres` | `Manikanta@24` |

*(Credentials can be customized anytime in the [`.env`](file:///c:/Users/manik/Downloads/CureSync/medicure/.env) file).*

Spring Boot JPA will automatically validate/update tables upon application launch (`ddl-auto=update`).

Environment Variables (Optional Overrides):
- `POSTGRES_USER` (Default: `postgres`)
- `POSTGRES_PASSWORD` (Default: `Manikanta@24`)
- `SPRING_DATASOURCE_URL` (Default: `jdbc:postgresql://localhost:5432/<service_db>`)
- `JWT_SECRET` (Default: `MedicureSecretKeyForJwtSigningMustBeAtLeast32BytesLongForHS256Algorithm`)
- `EUREKA_SERVER_URL` (Default: `http://localhost:8761/eureka/`)

---

## 🚀 How to Run All Services Locally

### Step 1: Start PostgreSQL and pgAdmin
Start PostgreSQL and pgAdmin with `docker-compose up -d` or ensure your local PostgreSQL service is running on `localhost:5432` with username `postgres` and password `Manikanta@24`.

### Step 2: Import into Spring Tool Suite (STS) / Eclipse / IntelliJ
1. Open Spring Tool Suite (STS).
2. Select **File -> Import -> Existing Maven Projects**.
3. Browse to the project root directory `Medicure`.
4. Import all 8 sub-projects (`medicure-eureka-server`, `medicure-api-gateway`, etc.).

### Step 3: Launch Microservices in Order
Run each application as a Java Application (`Right Click -> Run As -> Spring Boot App`):

1. `medicure-eureka-server` (wait until Eureka dashboard loads at [http://localhost:8761](http://localhost:8761))
2. `medicure-api-gateway` (Port 8080)
3. `medicure-auth-service` (Port 8081)
4. `medicure-patient-service` (Port 8082)
5. `medicure-doctor-service` (Port 8083)
6. `medicure-appointment-service` (Port 8084)
7. `medicure-billing-service` (Port 8085)
8. `medicure-notification-service` (Port 8086)

---

## 📑 API Endpoints Summary (via API Gateway Port 8080)

### Auth Service (`/api/auth`)
- `POST /api/auth/register` - Register a new user (`ADMIN`, `DOCTOR`, `PATIENT`)
- `POST /api/auth/login` - Login to receive JWT Token
- `GET /api/auth/validate` - Validate JWT header token
- `GET /api/auth/users/{email}` - Get user profile info by email

### Patient Service (`/api/patients`)
- `POST /api/patients` - Create patient profile
- `GET /api/patients` - List all patients
- `GET /api/patients/{id}` - Get patient by ID
- `GET /api/patients/email/{email}` - Get patient by email
- `PUT /api/patients/{id}` - Update patient profile
- `DELETE /api/patients/{id}` - Delete patient profile

### Doctor Service (`/api/doctors` & `/api/schedules`)
- `POST /api/doctors` - Create doctor profile
- `GET /api/doctors` - List all doctors
- `GET /api/doctors/{id}` - Get doctor by ID
- `GET /api/doctors/search?specialization=Cardiology` - Search doctors by specialization
- `POST /api/schedules` - Create doctor schedule/availability time slot
- `GET /api/schedules/doctor/{doctorId}` - Get all schedule slots for doctor
- `GET /api/schedules/doctor/{doctorId}/available?date=2026-10-01` - Get available slots for date

### Appointment Service (`/api/appointments`)
- `POST /api/appointments/book` - Book appointment (includes double-booking check & automated billing/notifications)
- `GET /api/appointments` - List all appointments
- `GET /api/appointments/{id}` - Get appointment details by ID
- `GET /api/appointments/patient/{patientId}` - Get patient's appointments
- `GET /api/appointments/doctor/{doctorId}` - Get doctor's appointments
- `PUT /api/appointments/{id}/status?status=COMPLETED` - Update appointment status
- `DELETE /api/appointments/{id}/cancel` - Cancel appointment and release schedule slot

### Billing Service (`/api/billings`)
- `POST /api/billings` - Create invoice
- `GET /api/billings` - List all billing invoices
- `GET /api/billings/{id}` - Get invoice by ID
- `GET /api/billings/appointment/{appointmentId}` - Get invoice for appointment
- `PUT /api/billings/{id}/status?status=PAID` - Update payment status (`PENDING`, `PAID`, `FAILED`)

### Notification Service (`/api/notifications`)
- `POST /api/notifications/send` - Send notification log
- `GET /api/notifications` - List all notifications
- `GET /api/notifications/recipient/{email}` - Get notifications sent to recipient

---

## 🌐 OpenAPI / Swagger UI Links

Each service includes built-in OpenAPI Swagger UI documentation:

- Auth Service: [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)
- Patient Service: [http://localhost:8082/swagger-ui.html](http://localhost:8082/swagger-ui.html)
- Doctor Service: [http://localhost:8083/swagger-ui.html](http://localhost:8083/swagger-ui.html)
- Appointment Service: [http://localhost:8084/swagger-ui.html](http://localhost:8084/swagger-ui.html)
- Billing Service: [http://localhost:8085/swagger-ui.html](http://localhost:8085/swagger-ui.html)
- Notification Service: [http://localhost:8086/swagger-ui.html](http://localhost:8086/swagger-ui.html)

---

## 🧪 Testing Instructions

Run unit and integration tests across all microservices using Maven from terminal:

```bash
mvn clean test
```
