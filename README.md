# Order Management (JFSD Exam)

A simple Spring Boot REST API for creating and storing product orders. This project demonstrates a basic Java/Spring Boot backend with JPA persistence and a MySQL database.

## Project Goal
Provide a minimal order-management API that accepts order details and persists them to a database.

## Key Features
- Create an order via a REST endpoint (`POST /api/orders`)
- Persists orders using Spring Data JPA
- MySQL-backed storage (configurable via environment variables)
- Simple layered structure (controller, service, repository, entity)

## Tech Stack
- Java 17
- Spring Boot 3 (Web, Data JPA)
- MySQL
- Maven

## Project Structure
```text
jfsd_exam/
├── src/main/java/com/klef/jfsd/exam/
│   ├── OrderManagementApplication.java   # Spring Boot entry point
│   ├── OrderController.java              # REST API controller
│   ├── OrderService.java                 # Business logic
│   ├── OrderRepository.java              # JPA repository
│   └── Order.java                        # JPA entity
├── src/main/resources/
│   └── application.properties            # App config (env-var driven)
├── .env.example                          # Sample environment variables
├── pom.xml
└── README.md
```

## Setup & Run
### Prerequisites
- Java 17+
- Maven 3.9+
- MySQL running locally (or accessible remotely)

### 1. Create a database
```sql
CREATE DATABASE labexam;
```

### 2. Configure environment variables
Copy `.env.example` values into your environment (or export them in your shell).

**PowerShell (example):**
```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/labexam"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_password_here"
```

**Linux/macOS (example):**
```bash
export DB_URL="jdbc:mysql://localhost:3306/labexam"
export DB_USERNAME="root"
export DB_PASSWORD="your_password_here"
```

> Do not commit real passwords or `.env` files.

### 3. Run the app
```bash
mvn spring-boot:run
```

The API starts on `http://localhost:8080` by default.

## API Usage
### Create an order
`POST /api/orders`

**Request body:**
```json
{
  "orderId": "ORD-1001",
  "productName": "Laptop",
  "quantity": 1,
  "orderDate": "2026-12-20",
  "customerName": "Lalitha"
}
```

**Example (curl):**
```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ORD-1001","productName":"Laptop","quantity":1,"orderDate":"2026-12-20","customerName":"Lalitha"}'
```

## Workflow
```mermaid
flowchart LR
    A[Client sends POST /api/orders] --> B[OrderController validates request]
    B --> C[OrderService]
    C --> D[OrderRepository (Spring Data JPA)]
    D --> E[(MySQL Database)]
    E --> D --> C --> B --> F[201 Created + saved order JSON]
```

## Notes / Next Improvements
- Add input validation (`@Valid`) and DTOs
- Add endpoints to list/get/update/delete orders
- Add tests and CI
