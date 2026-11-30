# Bus Booking and Fleet Management System

A full-stack web application designed to streamline online bus ticket booking for passengers and centralize fleet, route, schedule, pricing, and revenue management for bus owners and staff.

> **Project Status:** Initial Planning / Pre-Development — See [`requirements.md`](./docs/requirements.md) for full functional specifications, business rules, and client clarification items.

---

## Key Features (MVP Scope)

### Customer Portal
- **Bus Search & Discovery:** Search trips by origin, destination (including intermediate stops), and travel date.
- **Dynamic Fare Calculation:** Automatic pricing based on bus type and distance between selected boarding and dropping points.
- **Interactive Seat Selection:** Real-time seat layout view with temporary seat locking to prevent duplicate bookings across overlapping segments.
- **Online Booking & E-Tickets:** Passenger detail capture, Razorpay payment checkout, booking history, and ticket downloads.

### Staff / Operator Portal
- **Daily Operations:** View scheduled trips and real-time seat availability.
- **Counter & Assisted Bookings:** Create manual bookings, update passenger details, and assist with cancellations under admin-configured permissions.

### Administrator / Bus Owner Dashboard
- **Fleet & Bus Type Management:** Configure dynamic bus types (AC/Non-AC, Seater/Sleeper), individual buses, custom seating layouts, and maintenance status.
- **Route & Pricing Rules:** Define routes with intermediate stops, per-km rates, minimum fares, seasonal/weekend pricing, and historical price preservation.
- **Trip Scheduling:** Schedule bus trips with conflict validation to prevent overlapping assignments or scheduling vehicles under maintenance.
- **Bookings, Payments & Analytics:** Track bookings, payment statuses, refunds, audit logs, and revenue/occupancy reports.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Angular (Standalone Components), Angular Router, Reactive Forms, HttpClient, SCSS |
| **Backend** | Java, Spring Boot, Spring Web, Spring Security (JWT), Bean Validation |
| **Data & ORM** | PostgreSQL, Spring Data JPA, Hibernate |
| **API Docs** | Springdoc OpenAPI / Swagger |
| **Payments** | Razorpay |
| **Build Tool** | Maven |

---

## Architecture Overview

The system follows a separated **client-server architecture**:
- **Frontend (Angular):** Role-based single-page application serving separate views and route guards for Customers, Staff, and Administrators.
- **Backend (Spring Boot):** Stateless REST API handling authentication/RBAC, segment-based seat locking, distance-based pricing calculations, payment verification, notifications, and reporting.
- **Database (PostgreSQL):** Relational persistence separating core domain concepts (`Bus`, `Route`, `Trip`, and `Booking`) to support reusable vehicles across schedules and segment-level seat availability.

---

## Planned Repository Structure

> *Note: Update this section once the Angular workspace and Spring Boot project are initialized.*

```text
bus-booking-fleet-system/
├── docs/
│   └── requirements.md          # Full SRS, business rules, and roadmap
├── backend/                     # Spring Boot REST API (Maven)
│   ├── src/main/java/...
│   └── src/main/resources/
├── frontend/                    # Angular SPA (Standalone Components)
│   └── src/app/
└── README.md