# QuickMart

QuickMart is a web-based supermarket ordering and operations system developed as an academic group project for the Software Engineering (SE2030) module at the Sri Lanka Institute of Information Technology (SLIIT).

The application provides an online shopping flow for customers and separate operational dashboards for administration, inventory, payments, marketing, and delivery management.

## Features

- Customer registration and login
- Product browsing, cart management, wishlist management, and checkout
- Order history, order receipts, and order-status tracking
- Inventory product management and stock reporting
- User and role management through the administration dashboard
- Payment workflow for card, PayPal, and cash on delivery
- Payment strategy selection using the Strategy design pattern
- Promotion creation, editing, deletion, and reporting
- Driver management, order assignment, delivery-status updates, and delivery reporting
- Thymeleaf server-rendered dashboards with a responsive HTML/CSS interface

## Technology

- Java 21
- Spring Boot 3.5.6
- Spring MVC and Spring Data JPA
- Thymeleaf
- MySQL
- Maven Wrapper
- HTML, CSS, and JavaScript

The code follows a conventional layered structure:

```text
src/main/java/g115/quickmart/
├── Controller/   HTTP request handling and page routing
├── Model/        JPA entity classes
├── Repo/         Spring Data repositories
├── Service/      Application services
└── Strategy/     Payment strategy implementations
```

## Visual documentation

The primary diagrams are also available as repository images for quick review. The complete source documents remain in the [`Documentation`](Documentation) directory.

### Entity-relationship diagram

![QuickMart entity-relationship diagram](docs/images/eer-diagram.png)

### Use-case diagram

![QuickMart use-case diagram](docs/images/use-case-diagram.png)

### Sequence diagram

![QuickMart sequence diagram](docs/images/sequence-diagram.png)

### Application screenshots

The final report includes the following implemented dashboard views:

![QuickMart administration and inventory screens](docs/images/admin-inventory-screens.png)

![QuickMart payment and delivery screens](docs/images/payment-delivery-screens.png)

![QuickMart customer and inventory screens](docs/images/customer-inventory-screens.png)

## Key design decisions

| Decision | Rationale |
| --- | --- |
| Spring Boot with Spring MVC | Provides a clear Java web application structure and straightforward page routing. |
| Thymeleaf server-rendered views | Keeps the academic project simple to run while still supporting dynamic dashboards and forms. |
| MySQL with Spring Data JPA | Gives the system a relational data model for users, products, carts, orders, payments, promotions, and deliveries. |
| Controller, service, repository layers | Separates request handling, business logic, and persistence responsibilities. |
| Strategy pattern for payments | Allows card, PayPal, and cash-on-delivery workflows to share one payment interface while keeping their behavior replaceable. |
| Session-based login flow | Keeps authentication implementation lightweight for the academic prototype. |
| Environment-based database credentials | Prevents local database passwords from being committed to the repository. |

## Requirements

- JDK 21 or newer
- MySQL 8 or compatible MySQL server
- Git

Maven does not need to be installed because the repository includes the Maven Wrapper.

## Run locally

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/Shaanil/supermarket-management-system.git
   cd supermarket-management-system
   ```

2. Create the database in MySQL:

   ```sql
   CREATE DATABASE `G115.QuickMart`;
   ```

3. Configure the database connection. The application reads these environment variables:

   ```bash
   export DB_URL='jdbc:mysql://localhost:3306/G115.QuickMart'
   export DB_USERNAME='root'
   export DB_PASSWORD='your_mysql_password'
   ```

   The URL and username have local defaults; `DB_PASSWORD` should be set for any MySQL installation that requires a password. Database schema updates are enabled with `spring.jpa.hibernate.ddl-auto=update`.

4. Start the application:

   ```bash
   ./mvnw spring-boot:run
   ```

5. Open [http://localhost:8080](http://localhost:8080) in a browser.

To run the automated tests:

```bash
./mvnw test
```

## Main routes

| Area | Route |
| --- | --- |
| Welcome page | `/` |
| Login | `/login` |
| Registration | `/register` |
| Customer dashboard | `/customer/dashboard` |
| Customer orders | `/customer/orders` |
| Inventory dashboard | `/inventory/dashboard` |
| Admin dashboard | `/admin/dashboard` |
| Payment dashboard | `/payment/dashboard` |
| Marketing dashboard | `/marketing/dashboard` |
| Delivery dashboard | `/delivery/dashboard` |

## Project documentation

The [`Documentation`](Documentation) directory contains the project deliverables:

- [Proposal report](Documentation/Proposal_Report_B6G2-05.pdf)
- [Proposal presentation](Documentation/Proposal%20Presentation.pptx)
- [Design document](Documentation/2025-Y2-S1-MLB-B6G2-05-Design%20Document.pdf)
- [Final report](Documentation/SE%20Final%20Report%20%281%29.pdf)
- [EER diagram](Documentation/2025-Y2-S1-MLB-B6G2-05_EER%20Diagram.pdf)
- [Use-case diagram](Documentation/2025-Y2-S1-MLB-B6G2-05_UseCase.pdf)
- [Sequence diagrams](Documentation/2025-Y2-S1-MLB-B6G2_05_Sequence.pdf)
- [Additional project report](Documentation/2025-Y2-S1-MLB-B6G2-05.pdf)

## Team

This project was developed by Group B6G2-05:

- J.G.H. Jayalath — User management and authentication
- S.A.W. Fernando — Customer portal and cart system
- B.M.B.S. Alahakoon — Inventory management and stock control
- N. Thahani — Marketing and promotions
- M.G.M. Sanvidu — Payment gateway integration
- P.A.S. Dinod — Delivery management system

## Academic project notice

QuickMart is an academic project created for learning and assessment. It is not presented as a production-ready e-commerce platform. Payment providers are represented by application strategies; no live payment credentials or external payment gateway integration are included.

## Repository status

The repository includes the application source, views, static assets, tests, Maven wrapper, and project documentation. Database credentials are intentionally supplied through environment variables and are not stored in the repository.
