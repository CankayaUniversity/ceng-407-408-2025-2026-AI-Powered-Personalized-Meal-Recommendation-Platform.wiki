# Modular Backend & Service Layer

The backend architecture of Me-Al is built on a highly modular and decoupled structure using **Java (Spring Boot)**. Instead of relying on traditional monolithic layers where business logic tightly couples with database models or presentation layers, this project enforces a strict boundary system. 

The primary goal is to treat the core business logic as an independent engine, making the system highly maintainable, testable, and adaptable to external changes.

## 🏗️ Architectural Pattern & Boundaries

The project architecture isolates responsibilities across three major logical boundaries:

### 1. Core Service Layer (Isolated Business Logic)
* This layer is the "brain" of Me-Al. It contains pure business rules, validation workflows, and the core algorithmic logic for features like AI-powered meal recommendations and ingredient-to-recipe matching.
* It is **strictly independent** of external layers. It does not care how the data is fetched (MySQL, PostgreSQL, or an external API) or how it is presented to the client (REST API, mobile client, etc.).

### 2. Application Layer (External Communications)
* This layer encapsulates the core business logic and manages interaction with the outside world.
* It handles inbound DTO (Data Transfer Object) parsing, routing requests, managing active user contexts derived from security tokens, and mapping data formats between external controllers and internal service models.

### 3. Infrastructure & Persistence Layer
* Contains the concrete implementations of database repositories, object storage connectors (MinIO), and security filters.
* By isolating data access patterns here, we ensure that changes to database schemas or shifting from one storage system to another have zero ripple effects on our core business rules.

---

## 🔧 Core Modules & Implementations

```text
              [Client / React UI]
                       │
                       ▼
┌──────────────────────────────────────────────┐
│              Application Layer               │ ◄── (Keycloak Auth / REST Controllers)
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│              Core Service Layer              │ ◄── (Pure Business Logic & AI Engines)
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│         Infrastructure & Persistence         │ ◄── (PostgreSQL / MySQL / MinIO)
└──────────────────────────────────────────────┘

```

During the CENG 408 phase, the backend codebase was structured around these primary functional modules:

* **Inventory Tracking Engine:** Handles real-time management of user ingredients, evaluating expiration metrics and stock levels.
* **Meal Recommendation Engine:** The core decision-making service that maps available inventory datasets against user nutritional profiles to generate optimal recipe outputs.
* **Authentication Bridge:** A dedicated configuration module that intercepts requests, validates JWT tokens issued by Keycloak, and propagates secure security contexts to the application boundaries.