# High-Concurrency Inventory Management System

Full-stack web application built to manage product inventory and track inbound and outbound stock movements with transactional consistency guarantees, concurrency control, and complete auditing.

---

## System Features

1. **Product Catalog Management:**
   * Registration of new products with a unique SKU code, name, description, and initial stock balance.
   * General listing with visual status indicators (In Stock, Low Stock, Out of Stock).
2. **Stock Movement Control (Inbound and Outbound):**
   * Recording of inbound movements (`IN`) for merchandise restocking.
   * Recording of outbound movements (`OUT`) simulating sales or write-offs, with automatic blocking if the balance is insufficient.
3. **Auditing and Movement History:**
   * Every balance change generates an immutable record linked to a `reference_id` (e.g., order ID or invoice number) and exact timestamp.
4. **Race Condition Protection:**
   * Guarantee that multiple simultaneous requests attempting to purchase the last unit of an item will not result in negative stock.
5. **Visual Concurrency Simulator (UI Stress Test):**
   * Dedicated frontend feature to trigger multiple parallel requests against the same product, demonstrating the backend's transactional locking in practice.

---

## Implementation and Structuring Checklist

### 1. Database & Persistence
- [ ] Configure **PostgreSQL** as the primary relational database.
- [ ] Structure schema versioning with **Flyway** (`src/main/resources/db/migration`).
- [ ] Create migration `V1__create_products_table.sql` containing integrity constraints (`UNIQUE` on SKU and `CHECK (stock_quantity >= 0)`).
- [ ] Create migration `V2__create_stock_movements_table.sql` with a foreign key to `products` and an index on `reference_id` to prevent duplicate deductions (idempotency).
- [ ] Configure performance indexes on the most queried columns (`sku`, `product_id`, `created_at`).

### 2. Backend (Java 21 + Spring Boot 3)
- [ ] Structure the project following a layered architecture (`controller`, `service`, `repository`, `model`, `dto`, `exception`).
- [ ] Implement JPA entities (`Product` and `StockMovement`) with domain validations.
- [ ] Create immutable DTOs using **Java Records** for API input and output data.
- [ ] Implement pessimistic locking (`@Lock(LockModeType.PESSIMISTIC_WRITE)`) in `ProductRepository` to lock the database row during critical updates.
- [ ] Ensure atomicity in movement operations using `@Transactional` in the service layer.
- [ ] Create global exception handling (`@RestControllerAdvice`) returning semantic HTTP status codes (`400 Bad Request`, `404 Not Found`, `409 Conflict` for insufficient stock).
- [ ] Configure interactive API documentation with **Swagger / OpenAPI** (`/swagger-ui.html`).
- [ ] Configure CORS to allow secure communication with the frontend.

### 3. Automated Testing & Quality
- [ ] Configure **Testcontainers** to run integration tests against a real, isolated PostgreSQL database.
- [ ] Write unit tests for inbound and outbound inventory business rules.
- [ ] **Critical Concurrency Test:** Create a test using `ExecutorService` and `CountDownLatch` simulating 10 threads simultaneously attempting to purchase a product with only 1 unit in stock (asserting 1 success and 9 failures).
- [ ] Validate test coverage of critical business rules using JaCoCo.

### 4. Frontend (Web Interface)
- [ ] Initialize web project (React + TypeScript + Vite or Thymeleaf/HTMX).
- [ ] Build main screen (Dashboard) displaying summary cards (Total Products, Low Stock Alerts, Total Movements).
- [ ] Build products table with search by SKU/Name and stock status badges.
- [ ] Create modal/form to register new products with field validation.
- [ ] Create modal/form to record movements (`IN` / `OUT`) with visual success or error feedback (e.g., user-friendly alert when the API returns `409 Conflict`).
- [ ] Create a page or side drawer displaying the historical movement statement for each product.
- [ ] Implement **"Test Concurrency (5x)"** button that fires 5 simultaneous `POST` requests (`Promise.all`) and displays the scoreboard of accepted vs. blocked requests.

### 5. Infrastructure, DevOps & Documentation
- [ ] Create an optimized multi-stage `Dockerfile` to build and run the Java backend.
- [ ] Create a `Dockerfile` to serve the frontend.
- [ ] Configure `docker-compose.yml` orchestrating **PostgreSQL + Backend + Frontend** in an isolated network, with `healthchecks` ensuring the API only starts after the database is ready.
- [ ] Create an `.env.example` file documenting all required environment variables (without exposing real credentials).
- [ ] Configure a CI pipeline in **GitHub Actions** (`.github/workflows/ci.yml`) to build the code and run all tests automatically on every `push` or `pull request`.
- [ ] Add screenshots/GIFs of the UI and passing tests to this README.
- [ ] Document a **Known Limitations and Next Steps** section (e.g., future implementation of JWT authentication, cursor-based pagination, and asynchronous queues for reporting).

---

## How to Run the Project

```bash
# 1. Clone the repository
git clone [https://github.com/your-username/inventory-management-system.git](https://github.com/your-username/inventory-management-system.git)

# 2. Copy the environment variables file
cp .env.example .env

# 3. Spin up the entire infrastructure (Database, Backend, and Frontend)
docker compose up --build
