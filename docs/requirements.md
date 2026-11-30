
# Bus Booking and Fleet Management System

## 1. Project Overview

The Bus Booking and Fleet Management System is a web application designed to simplify bus ticket booking and fleet management for bus owners.

The application allows customers to search for available buses, view ticket prices based on bus type and travel distance, select seats, and book tickets online.

It also provides an administrative dashboard through which the bus owner can manage buses, bus types, routes, pricing, schedules, bookings, customers, and payments.

The system aims to digitize the bus booking process and provide a centralized platform for managing multiple buses.

## 2. Project Objectives

- Provide an online platform for bus ticket booking.
- Allow customers to search for available buses.
- Support different bus types and seating capacities.
- Calculate ticket prices based on bus type and travel distance.
- Allow customers to select and book available seats.
- Provide centralized bus fleet management.
- Manage routes, schedules, and trip information.
- Manage customer bookings and payments.
- Generate booking and revenue reports.
- Prevent duplicate seat bookings.

## 3. User Roles

The application supports three primary user roles.

### 3.1 Administrator / Bus Owner

The administrator has complete control over the application.

Responsibilities:

- Manage buses.
- Manage bus types.
- Manage routes and stops.
- Configure ticket pricing.
- Manage trip schedules.
- Manage bookings.
- Manage customers and staff.
- Monitor payments and refunds.
- View reports and analytics.
- Manage application settings.

### 3.2 Staff / Operator

Staff members assist the bus owner with daily operations.

Responsibilities:

- View scheduled trips.
- Manage customer bookings.
- Create manual bookings.
- View seat availability.
- Update booking information.
- Manage passenger information.
- Assist customers with cancellations.

Staff permissions should be configurable by the administrator.

### 3.3 Customer

Customers use the application to search and book bus tickets.

Responsibilities:

- Register and log in.
- Search for available buses.
- View bus details.
- Compare ticket prices.
- Select available seats.
- Enter passenger information.
- Make online payments.
- View booking history.
- Download tickets.
- Cancel eligible bookings.

---

# 4. Functional Requirements

## Module 1: Authentication and User Management

### Customer Functionalities

- Customer registration.
- Customer login and logout.
- Password reset.
- View and update profile.
- View booking history.
- View upcoming trips.

### Administrator Functionalities

- Administrator login.
- Create and manage staff accounts.
- Assign roles and permissions.
- Activate or deactivate accounts.
- Manage customer accounts.

## Module 2: Bus Management

The administrator should be able to manage all buses owned by the business.

### Functional Requirements

- Add new buses.
- Update existing bus information.
- Delete or deactivate buses.
- View all registered buses.
- Change bus operational status.
- Assign buses to scheduled trips.
- View individual bus booking history.
- Configure seating layouts.

### Bus Information

| Field | Description |
|---|---|
| Bus ID | Unique bus identifier |
| Registration Number | Vehicle registration number |
| Bus Name | Display name of the bus |
| Bus Type | AC, Non-AC, Sleeper, Seater, etc. |
| Seating Capacity | Total number of seats |
| Amenities | Wi-Fi, AC, charging ports, etc. |
| Bus Status | Active, Maintenance, Inactive |
| Description | Additional bus information |

## Module 3: Bus Type Management

The administrator should be able to define different bus types.

Examples:

- AC Seater
- Non-AC Seater
- AC Sleeper
- Non-AC Sleeper
- Luxury Sleeper

### Functional Requirements

- Add new bus types.
- Update existing bus types.
- Activate or deactivate bus types.
- Configure default pricing rules.
- Configure seating categories and layouts.

Bus types should be dynamically managed rather than hardcoded.

Multiple buses should be allowed to belong to the same bus type.

## Module 4: Route Management

Route management is essential because ticket prices depend on travel distance.

### Functional Requirements

- Add new routes.
- Update existing routes.
- Delete or deactivate routes.
- Define starting locations.
- Define destination locations.
- Add intermediate stops.
- Configure distances between stops.
- Configure estimated travel duration.
- View available routes.

### Route Information

| Field | Example |
|---|---|
| Route ID | R001 |
| Starting Point | Trivandrum |
| Destination | Ernakulam |
| Intermediate Stops | Kollam, Alappuzha |
| Total Distance | 210 KM |
| Estimated Duration | 5 Hours |

### Intermediate Stop Booking

Customers should be able to book tickets between intermediate stops.

Example:

- Trivandrum → Kollam
- Trivandrum → Alappuzha
- Kollam → Ernakulam
- Alappuzha → Ernakulam

The system should calculate the distance and ticket price according to the selected boarding and dropping points.

## Module 5: Ticket Pricing Management

This is one of the core business modules.

The ticket price should depend on:

- Bus type.
- Travel distance.
- Configured pricing rules.

### Functional Requirements

- Configure prices for different bus types.
- Configure per-kilometre rates.
- Configure minimum ticket prices.
- Configure fixed pricing where required.
- Configure route-specific pricing.
- Update pricing rules.
- Maintain historical pricing information.
- Calculate ticket prices automatically.
- Display ticket prices before booking.

### Example Pricing Configuration

| Bus Type | Rate per KM |
|---|---:|
| Non-AC Seater | ₹1.50 |
| AC Seater | ₹2.00 |
| AC Sleeper | ₹3.00 |
| Luxury Sleeper | ₹4.00 |

### Ticket Price Calculation

Formula:

Ticket Price = Travel Distance × Rate per KM

Example: For a 100 KM journey:

| Bus Type | Calculation | Ticket Price |
|---|---|---:|
| Non-AC Seater | 100 × 1.50 | ₹150 |
| AC Seater | 100 × 2.00 | ₹200 |
| AC Sleeper | 100 × 3.00 | ₹300 |
| Luxury Sleeper | 100 × 4.00 | ₹400 |

The above rates are illustrative and should be configurable by the administrator.

### Additional Pricing Features

- Minimum fare.
- Convenience fee.
- Seasonal pricing.
- Discounts and coupons.
- Weekend and holiday pricing.
- Demand-based pricing (optional).

Previously confirmed bookings must retain their original ticket prices even when pricing rules are updated.

## Module 6: Trip and Schedule Management

A trip represents a particular journey performed by a bus on a specific date and time.

### Functional Requirements

- Create scheduled trips.
- Assign buses to trips.
- Assign routes to trips.
- Configure departure date and time.
- Configure arrival date and time.
- Configure boarding and dropping points.
- View scheduled trips.
- Update trip schedules.
- Cancel scheduled trips.
- Prevent overlapping schedules for the same bus.
- Prevent assigning buses under maintenance.

A bus can be assigned to multiple trips as long as the schedules do not overlap.

## Module 7: Bus Availability and Seat Management

Customers should be able to view the seating layout and select available seats.

### Functional Requirements

- Display bus seating layouts.
- Show available seats.
- Show booked seats.
- Show temporarily reserved seats.
- Allow customers to select seats.
- Prevent duplicate seat bookings.
- Release expired temporary reservations.
- Update seat availability after booking confirmation.

### Seat Status

- Available
- Temporarily Reserved
- Booked
- Blocked

Seat availability must be maintained at the trip level.

The same physical seat can be booked on different trips, but must not be booked twice for overlapping journey segments on the same trip.

## Module 8: Customer Bus Search and Booking

### Functional Requirements

Customers should be able to:

1. Select starting location.
2. Select destination.
3. Select travel date.
4. Search for available buses.
5. View available trips.
6. Compare bus types and ticket prices.
7. View departure and arrival times.
8. View available seats.
9. Select seats.
10. Enter passenger information.
11. Review booking details.
12. Proceed with payment.
13. Receive booking confirmation.

### Bus Search Results

The search results should display:

- Bus name.
- Bus registration or display identifier.
- Bus type.
- Departure time.
- Arrival time.
- Travel duration.
- Ticket price.
- Available seats.
- Bus amenities.

## Module 9: Booking Management

The administrator and authorized staff should be able to manage customer bookings.

### Functional Requirements

- View all bookings.
- Search bookings using booking ID.
- Search bookings using customer information.
- View booking details.
- Create manual bookings.
- Update eligible booking information.
- Cancel bookings.
- View passenger details.
- View booking payment status.
- Generate booking confirmation.
- Track refunds.

### Booking Status

- Pending
- Confirmed
- Cancelled
- Completed
- Failed

## Module 10: Payment Management

Customers should be able to pay for their tickets online.

### Functional Requirements

- Integrate an online payment gateway.
- Support UPI, debit cards, and credit cards.
- Create payment transactions.
- Track payment status.
- Generate payment receipts.
- Handle failed transactions.
- Prevent duplicate payment processing.
- Process eligible refunds.
- Support cash or manual payments if enabled.

A payment gateway such as Razorpay can be integrated.

### Payment Status

- Pending
- Paid
- Failed
- Refund Pending
- Refunded
- Partially Refunded

Booking status and payment status should be maintained separately.

## Module 11: Notifications

### Functional Requirements

The system should send notifications for:

- Successful booking.
- Successful payment.
- Booking cancellation.
- Trip schedule changes.
- Trip cancellation.
- Refund status updates.

Notification channels:

- Email.
- SMS.
- WhatsApp (optional).

## Module 12: Dashboard and Reports

The administrator should have a dashboard displaying important business information.

### Dashboard Information

- Total buses.
- Active buses.
- Buses under maintenance.
- Total scheduled trips.
- Today's bookings.
- Upcoming trips.
- Total customers.
- Total revenue.
- Pending payments.
- Cancelled bookings.

### Reports

- Daily booking report.
- Weekly booking report.
- Monthly booking report.
- Revenue report.
- Bus-wise revenue report.
- Route-wise revenue report.
- Bus occupancy report.
- Cancellation report.
- Payment report.

Reports should support filtering by date range, bus, route, and bus type.

---

# 5. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Security | Secure authentication and authorization |
| Performance | Fast search and booking operations |
| Reliability | Prevent duplicate bookings and inconsistent payments |
| Scalability | Support additional buses, routes, and customers |
| Availability | Application should remain accessible |
| Responsiveness | Support desktop, tablet, and mobile devices |
| Data Integrity | Maintain accurate booking and payment information |
| Maintainability | Use modular and maintainable code |
| Backup | Implement regular database backups |
| Audit Logging | Record important administrative operations |

---

# 6. Business Rules

The following rules must be enforced throughout the application.

1. A bus cannot be assigned to two overlapping trips.
2. A bus under maintenance cannot be assigned to a trip.
3. A customer cannot book an already-booked seat for the same journey segment.
4. Ticket prices must be calculated using the correct bus type and travel distance.
5. Confirmed bookings must retain their original ticket prices.
6. A booking should be confirmed only after successful payment unless manual or cash booking is enabled.
7. Expired temporary seat reservations should automatically release seats.
8. Customers can cancel bookings according to the configured cancellation policy.
9. Only authorized users can access administrative functionalities.
10. Cancelled trips should trigger appropriate notifications and refund handling.

---


# 7. Proposed Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular (Standalone Components) |
| Frontend Routing | Angular Router |
| Styling | CSS Modules / SCSS |
| Backend | Spring Boot |
| Backend Language | Java |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Authentication | Spring Security + JWT |
| API Communication | REST APIs |
| API Documentation | Springdoc OpenAPI / Swagger |
| Payment Gateway | Razorpay |
| Build Tool | Maven |
| Version Control | Git and GitHub |
| Deployment | VPS / Cloud Platform |

### Frontend

The frontend will be developed using Angular with Standalone Components.

Key technologies:
- Angular Standalone Components.
- Angular Router.
- Angular Services.
- Angular Reactive Forms.
- Angular HttpClient.
- Angular Route Guards.
- SCSS for styling.

### Backend

The backend will be developed using Spring Boot.

Key technologies:
- Spring Boot.
- Java.
- Spring Web.
- Spring Data JPA.
- Spring Security.
- JWT Authentication.
- Hibernate.
- Bean Validation.
- Springdoc OpenAPI.

### Database

PostgreSQL will be used as the primary relational database.

Spring Data JPA and Hibernate will handle database interactions.

### Payment Integration

Razorpay will be integrated to process online ticket payments.

### API Communication

The Angular frontend will communicate with the Spring Boot backend through RESTful APIs using JSON.

### Architecture

The application will follow a client-server architecture with a clear separation between the Angular frontend, Spring Boot backend, and PostgreSQL database.



---


# 8. Proposed Application Architecture

The application will follow a client-server architecture with a clear separation between the frontend, backend, and database.

### Frontend

The frontend will be developed using Angular with Standalone Components.

The application will provide separate interfaces for:

- Customer booking.
- Administrator dashboard.
- Staff operations.

Key frontend technologies:

- Angular Standalone Components.
- Angular Router for navigation.
- Angular Services for business logic and API communication.
- Angular Reactive Forms for form handling.
- Angular HttpClient for REST API communication.
- Angular Route Guards for route protection.
- SCSS for styling.

### Backend

The backend will be developed using Spring Boot, providing RESTful APIs for the frontend.

The backend will handle the following modules:

- Authentication and authorization.
- User management.
- Bus management.
- Bus type management.
- Route management.
- Pricing management.
- Trip management.
- Seat availability.
- Booking management.
- Payment management.
- Notifications.
- Reports.

Key backend technologies:

- Spring Boot.
- Spring Web for REST API development.
- Spring Data JPA for database operations.
- Spring Security for authentication and authorization.
- JWT for token-based authentication.
- Hibernate as the ORM framework.
- Bean Validation for request validation.
- Springdoc OpenAPI for API documentation.

### Database

PostgreSQL will be used as the primary relational database.

Spring Data JPA and Hibernate will handle database interactions.

The database will store:

- User information.
- Bus information.
- Bus types.
- Seating configurations.
- Routes and stops.
- Pricing rules.
- Trips and schedules.
- Seat availability.
- Bookings and passengers.
- Payment transactions.
- Refund information.
- Notifications.
- Audit logs.

### External Integrations

- Razorpay for online payments.
- Email service for notifications.
- SMS service for booking updates.
- WhatsApp Business API (optional).

### Application Architecture

The Angular frontend will communicate with the Spring Boot backend through RESTful APIs using JSON.

The Spring Boot backend will process business logic, validate requests, manage authentication, and interact with the PostgreSQL database.

External services such as Razorpay and notification providers will be integrated through the backend.

---


# 9. Proposed Database Entities

The following entities are proposed for the initial database design.

| Entity | Purpose |
|---|---|
| User | Stores customer, owner, and staff accounts |
| Role | Stores user roles |
| BusType | Stores different bus types |
| Bus | Stores individual bus information |
| BusSeat | Stores seating configuration |
| Route | Stores route information |
| RouteStop | Stores intermediate stops |
| PricingRule | Stores ticket pricing configurations |
| Trip | Stores scheduled bus trips |
| TripStop | Stores trip-specific stops and timings |
| TripSeat | Stores seat availability for trips |
| Booking | Stores customer bookings |
| BookingPassenger | Stores passenger information |
| BookingSeat | Stores booked seats and journey segments |
| Payment | Stores payment transactions |
| Refund | Stores refund information |
| Notification | Stores notification history |
| AuditLog | Stores administrative activities |

### Main Database Relationships

- One bus type can have multiple buses.
- One bus can have multiple seats.
- One route can have multiple stops.
- One bus can have multiple scheduled trips.
- One trip belongs to one bus and one route.
- One trip has multiple trip seats.
- One customer can have multiple bookings.
- One booking can contain multiple passengers.
- One booking can contain multiple seats.
- One booking can have multiple payment attempts.
- One bus type can have multiple pricing rules.

The final database schema should be designed after confirming all business rules.

---

# 10. Customer Booking Workflow

The customer booking process should follow these steps:

1. Customer searches for buses using starting point, destination, and travel date.
2. System retrieves matching scheduled trips.
3. System calculates ticket prices according to bus type and travel distance.
4. Customer selects a suitable trip.
5. System displays the bus seating layout.
6. Customer selects available seats.
7. Customer enters passenger information.
8. System temporarily reserves the selected seats.
9. Customer proceeds with payment.
10. Payment gateway processes the transaction.
11. System verifies payment status.
12. System confirms the booking.
13. System generates a unique booking reference.
14. Customer receives an electronic ticket.

---

# 11. Administrator Workflow

The bus owner should be able to perform the following operations:

1. Register bus types.
2. Add buses.
3. Configure seating layouts.
4. Create routes.
5. Add intermediate stops.
6. Configure pricing rules.
7. Create scheduled trips.
8. Assign buses to trips.
9. Monitor seat availability.
10. Manage customer bookings.
11. Manage payments and refunds.
12. View business reports.

---

# 12. Additional Features (Future Enhancements)

The following features can be introduced in future versions.

| Feature | Description | Priority |
|---|---|---|
| Boarding Point Selection | Allow customers to choose boarding points | High |
| Dropping Point Selection | Allow customers to choose dropping points | High |
| Booking Cancellation | Allow customers to cancel eligible bookings | High |
| E-Ticket PDF | Generate downloadable tickets | High |
| Driver Management | Manage drivers assigned to buses | Medium |
| Conductor Management | Manage conductors | Medium |
| GPS Tracking | Track live bus location | Low |
| Coupon Management | Provide promotional discounts | Medium |
| Customer Reviews | Collect customer feedback | Low |
| Expense Management | Track fuel and maintenance expenses | Medium |
| WhatsApp Notifications | Send booking details through WhatsApp | Medium |

---

# 13. Development Roadmap

Development should be divided into multiple phases.

## Phase 1: Project Setup and Authentication

- Project initialization.
- Frontend and backend setup.
- Database configuration.
- User registration and login.
- Role-based authentication.
- Authorization and permissions.

## Phase 2: Bus and Fleet Management

- Bus type management.
- Bus management.
- Seating configuration.
- Bus status management.

## Phase 3: Route and Pricing Management

- Route management.
- Intermediate stop management.
- Distance configuration.
- Pricing rule management.
- Ticket price calculation.

## Phase 4: Trip and Schedule Management

- Trip creation.
- Bus assignment.
- Schedule management.
- Boarding and dropping point configuration.
- Trip availability.

## Phase 5: Seat Availability Management

- Seat layout display.
- Seat selection.
- Temporary seat reservation.
- Seat availability tracking.
- Duplicate booking prevention.

## Phase 6: Customer Booking

- Bus search.
- Search results.
- Bus details.
- Passenger information.
- Booking creation.
- Booking history.

## Phase 7: Payment Integration

- Payment gateway integration.
- Payment verification.
- Payment status management.
- Refund management.
- Payment receipts.

## Phase 8: Booking Management

- Administrative booking dashboard.
- Manual bookings.
- Booking cancellation.
- Booking status management.
- E-ticket generation.

## Phase 9: Notifications

- Email notifications.
- SMS notifications.
- Booking confirmations.
- Cancellation notifications.

## Phase 10: Dashboard and Reports

- Admin dashboard.
- Booking analytics.
- Revenue reports.
- Bus occupancy reports.
- Route-wise reports.

## Phase 11: Testing and Deployment

- Unit testing.
- API testing.
- Integration testing.
- Frontend testing.
- Security testing.
- Performance testing.
- Production deployment.

---


# 14. Project Scope

The initial version of the application (MVP) will focus on the following core functionalities:

- Authentication and user management.
- Bus management.
- Bus type management.
- Route and stop management.
- Ticket pricing management.
- Trip and schedule management.
- Seat availability management.
- Customer bus search.
- Online ticket booking.
- Payment integration.
- Booking management.
- Basic administrative dashboard.

Advanced features such as GPS tracking, driver management, expense management, and advanced analytics can be introduced in subsequent versions.

---

## 15. Expected Outcome

The final application should provide a centralized platform for managing the bus owner's fleet and booking operations.

Customers should be able to conveniently search for buses, calculate ticket prices, select seats, and book tickets online.

The bus owner should be able to manage buses, routes, schedules, pricing, bookings, and payments through an administrative dashboard.

The application should be secure, scalable, maintainable, and accessible across desktop and mobile devices.
