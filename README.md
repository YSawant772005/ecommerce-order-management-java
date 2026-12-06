<h1 align="center">E-Commerce Polyglot Order Management &amp; Search Service</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-Spring_Boot_3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Vue_3-Storefront_%26_Admin-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/PostgreSQL_%2B_MongoDB-Polyglot-4169E1?style=for-the-badge" alt="Polyglot" />
  <img src="https://img.shields.io/badge/Elasticsearch_%2B_RabbitMQ-Async_Sync-005571?style=for-the-badge" alt="Elasticsearch" />
</p>

## Product &amp; Trade-Off Summary (PM Lens)

- **Problem Solved:** E-commerce checkout requires strict ACID integrity and immutable invoice prices, product catalogs have sparse per-category attributes, and admin order search requires instant partial-text + revenue aggregations.
- **Key Product &amp; Architecture Decisions (see [NOTES.md](NOTES.md)):**
  - **Checkout Never Depends on Search (A-queued vs A-inline):** Checkout commits order + outbox event in PostgreSQL; RabbitMQ updates Elasticsearch asynchronously so a 5-minute search outage never blocks customer revenue.
  - **Immutable Invoice Snapshots:** order_items.title and unit_price are locked via DB trigger at checkout so later catalog price edits never rewrite historical customer invoices.
  - **Workload-Fit Persistence:** PostgreSQL owns orders/money, MongoDB owns sparse product attributes, and Elasticsearch powers faceted admin search.


### My Role & Product Management Contributions (@YSawant772005)
- **Role:** Technical Product Architect (Workload Trade-Offs -> Checkout Reliability -> Data Integrity)
- **Revenue-Protecting Decision:** Evaluated `A-queued` vs `A-inline` vs `B polling` in [`NOTES.md`](NOTES.md) and decoupled Elasticsearch behind PostgreSQL Outbox + RabbitMQ so a search outage never fails customer checkout.
- **Customer Invoice Integrity:** Enforced DB-triggered checkout snapshotting (`order_items.title` & `unit_price`) so later catalog updates never alter historical customer invoices.

---
# E-Commerce Order Management â€” Java Backend

A production-style order management system built on **Java 17 + Spring Boot 3.5**, with a **Vue 3** storefront and admin console. The backend is the only application service; Python is no longer part of this repository.

The system demonstrates a polyglot persistence architecture: **PostgreSQL** as the source of truth, **MongoDB** for the product catalog, **Elasticsearch** for order search and analytics, and **RabbitMQ** for asynchronous index synchronization.

---

## Architecture

```
 ## System Architecture

```text
                         â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                         â”‚      Vue 3 Frontend      â”‚
                         â”‚    Storefront + Admin     â”‚
                         â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                      â”‚
                                      â”‚ HTTP / REST
                                      â”‚ /api
                                      â–¼
                         â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                         â”‚    Nginx / Web Server    â”‚
                         â”‚   Frontend + API Proxy   â”‚
                         â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                      â”‚
                                      â”‚ /api
                                      â–¼
                         â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                         â”‚   Spring Boot Backend    â”‚
                         â”‚        Java 17            â”‚
                         â”‚        Port 8000          â”‚
                         â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                                      â”‚
                    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                    â”‚                 â”‚                 â”‚
                    â”‚                 â”‚                 â”‚
                    â–¼                 â–¼                 â–¼
          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â” â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
          â”‚  PostgreSQL    â”‚ â”‚    MongoDB     â”‚ â”‚   Elasticsearch    â”‚
          â”‚                â”‚ â”‚                â”‚ â”‚                    â”‚
          â”‚ â€¢ Users        â”‚ â”‚ â€¢ Products     â”‚ â”‚ â€¢ Order Search     â”‚
          â”‚ â€¢ Orders       â”‚ â”‚ â€¢ Variants     â”‚ â”‚ â€¢ Filters          â”‚
          â”‚ â€¢ Order Items  â”‚ â”‚ â€¢ Attributes   â”‚ â”‚ â€¢ Aggregations     â”‚
          â”‚ â€¢ Status       â”‚ â”‚ â€¢ Tags         â”‚ â”‚ â€¢ Search Projectionâ”‚
          â”‚ â€¢ Money        â”‚ â”‚ â€¢ Catalog      â”‚ â”‚                    â”‚
          â”‚ â€¢ Versions     â”‚ â”‚                â”‚ â”‚                    â”‚
          â”‚ â€¢ Outbox       â”‚ â”‚                â”‚ â”‚                    â”‚
          â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜ â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚
                  â”‚ Transaction Commit
                  â”‚
                  â–¼
          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
          â”‚  Outbox Event  â”‚
          â”‚  PostgreSQL    â”‚
          â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚
                  â”‚ Async Event
                  â–¼
          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
          â”‚    RabbitMQ    â”‚
          â”‚ Message Broker â”‚
          â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚
                  â”‚ Message
                  â–¼
          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
          â”‚  Spring AMQP Listener  â”‚
          â”‚                        â”‚
          â”‚ Builds Elasticsearch   â”‚
          â”‚ Order Projection       â”‚
          â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                       â”‚
                       â”‚ Index / Update
                       â–¼
              â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
              â”‚   Elasticsearch   â”‚
              â”‚  Order Projection â”‚
              â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**Store responsibilities are deliberately separated:**

| Store | Owns |
|---|---|
| PostgreSQL | users, orders, order_items, sync_outbox â€” the transactional source of truth |
| MongoDB | product catalog documents |
| Elasticsearch | denormalized order projection for full-text search + aggregations |
| RabbitMQ | work queue for asynchronous Elasticsearch indexing |

---

## Asynchronous Dual-Write Strategy

Writes are **not** simultaneous. Elasticsearch is updated through a transactional outbox so the database is never blocked by, or silently desynchronized with, the search index.

```
POST /api/orders
      â”‚
      â–¼â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  SINGLE PostgreSQL TRANSACTION             â”‚
â”‚   1. INSERT order                           â”‚
â”‚   2. INSERT order_items                     â”‚
â”‚   3. INSERT outbox event                    â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
      â”‚  COMMIT âœ“ durable
      â–¼ outbox row (pending)
      â”‚
      â–¼
   RabbitMQ  â”€â”€â–º @RabbitListener  â”€â”€â–º  Elasticsearch (idempotent write,
 external versioning)
      â”‚
      â–¼
   outbox row marked processed
```

Key guarantees:

- **PostgreSQL commits first.** The RabbitMQ publish happens only *after* a successful commit.
- **At-least-once delivery.** Consumers are idempotent, so duplicate messages are harmless.
- **Outbox drain.** A scheduled job re-publishes pending events every 15 seconds, guaranteeing eventual delivery even if RabbitMQ was unavailable at write time.
- **Optimistic concurrency.** Documents are written with `version_type=external`, so a stale event can never overwrite a newer document.
- **Version tracking.** A database trigger owns `version` and `updated_at` on `orders`, and the outbox rejects events whose version is behind the index.

---

## Technology Stack

### Backend
- **Java 17**
- **Spring Boot 3.5** â€” Web, JDBC, Validation, Scheduling
- **Spring AMQP** â€” RabbitMQ producer/consumer (replaces the former task queue)
- **PostgreSQL JDBC** â€” explicit `JdbcTemplate` SQL, transactional outbox
- **Spring Data MongoDB** â€” catalog persistence
- **Elasticsearch Low-Level REST Client** â€” byte-exact query bodies, external versioning
- **Jackson** â€” JSON serialization
- **JUnit 5 + Testcontainers-style integration tests**

### Frontend
- **Vue 3** (Composition API, `<script setup>`)
- **Pinia** for state
- **Vue Router**
- **Vite** dev server with `/api` proxy
- **NGINX** for production static serving and API reverse proxy

### Infrastructure
- **Docker Compose** â€” PostgreSQL, MongoDB, Elasticsearch, RabbitMQ, backend, frontend
- **NGINX** â€” single-container deployment mode

---

## Project Structure

```
.
â”œâ”€â”€ backend-java/                 # Java / Spring Boot application
â”‚   â”œâ”€â”€ src/main/java/com/ecommerce/ordermanagement/
â”‚   â”‚   â”œâ”€â”€ config/               # DataSource, Rabbit, Elasticsearch, web config
â”‚   â”‚   â”œâ”€â”€ controller/           # REST controllers (API surface)
â”‚   â”‚   â”œâ”€â”€ model/                # DTOs and domain models
â”‚   â”‚   â”œâ”€â”€ repository/           # PostgreSQL / Mongo / Elasticsearch access
â”‚   â”‚   â”œâ”€â”€ service/              # Business logic
â”‚   â”‚   â”œâ”€â”€ seed/                 # Deterministic seed data generator
â”‚   â”‚   â””â”€â”€ worker/               # RabbitMQ listener + outbox drain scheduler
â”‚   â”œâ”€â”€ src/main/resources/
â”‚   â”‚   â”œâ”€â”€ application.yml       # Configuration
â”‚   â”‚   â”œâ”€â”€ db/001_schema.sql     # PostgreSQL schema (Java-owned)
â”‚   â”‚   â””â”€â”€ search/               # Elasticsearch index mappings
â”‚   â””â”€â”€ pom.xml
â”‚
â”œâ”€â”€ frontend/                     # Vue 3 SPA
â”‚   â”œâ”€â”€ src/
â”‚   â”‚   â”œâ”€â”€ api/                  # HTTP clients
â”‚   â”‚   â”œâ”€â”€ stores/               # Pinia stores
â”‚   â”‚   â”œâ”€â”€ views/                # Storefront + admin pages
â”‚   â”‚   â””â”€â”€ components/
â”‚   â”œâ”€â”€ nginx.conf                # Production NGINX config
â”‚   â””â”€â”€ Dockerfile
â”‚
â”œâ”€â”€ deploy/                       # Single-container deploymentâ”‚   â”œâ”€â”€ entrypoint.sh
â”‚   â”œâ”€â”€ nginx.single.conf
â”‚   â””â”€â”€ supervisord.conf
â”‚
â”œâ”€â”€ scripts/                      # Dev + operational helpers
â”œâ”€â”€ docs/                         # Design notes and audits
â”œâ”€â”€ knowledge-bytes/              # Architecture knowledge base
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ docker-compose.infra.yml      # Data stores only
â”œâ”€â”€ docker-compose.override.yml   # Local development stack
â”œâ”€â”€ Dockerfile                    # Single-container (backend + worker + NGINX)
â””â”€â”€ .env.example
```

---

## Requirements

| Tool | Version |
|---|---|
| JDK | 17+ |
| Maven | 3.8+ |
| Docker | 20+ |
| Docker Compose | v2 |
| Node.js | 18+ (frontend only) |

---

## Quick Start

### 1. Configure environment

```bash
cp .env.example .env
```

### 2. Start the full stack

```bash
docker compose up -d
```

This starts PostgreSQL, MongoDB, Elasticsearch, RabbitMQ, the Java backend, and the Vue frontend.

### 3. Apply the schema

The schema is Java-owned and applied on first start. To apply manually:

```bash
docker compose exec -T postgres \
  psql -U ecommerce -d ecommerce \
  < backend-java/src/main/resources/db/001_schema.sql
```

### 4. Seed data

```bash
docker compose exec backend java -jar /app/app.jar \
  --app.seed.run=true \
  --app.seed.reset=true \
  --spring.main.web-application-type=none
```

Produces: **8 users Â· 25 products Â· 40 orders Â· ~85 order items (avg â‰¥ 2 per order)**, including a deliberate snapshot-mismatch fixture and a fully caught-up Elasticsearch index. The seed is deterministic and self-verifying â€” it fails loudly if any invariant is violated.

### 5. Verify

```bash
curl http://localhost:8000/api/health
```

```json
{"postgres": "UP", "mongo": "UP", "elasticsearch": "UP"}
```

Open the frontend at **http://localhost:5173**.

---

## Local Development (without Docker for the app)

Run only the data stores:

```bash
docker compose -f docker-compose.infra.yml up -d
```

Run the backend directly:

```bash
mvn -f backend-java/pom.xml spring-boot:run
```

Run the frontend:

```bash
cd frontend
npm install
npm run dev
```

---

## Build and Test

```bash
# Compile and run all tests
mvn -f backend-java/pom.xml clean test

# Build the executable jar
mvn -f backend-java/pom.xml -DskipTests package

# Build the Docker image
docker build -t ecommerce-order-management .
```

Tests run in two layers:

- **Unit / contract tests** â€” API response shape, error format, validation, search document construction, seed determinism.
- **Integration tests** â€” run against a real PostgreSQL instance and verify snapshot immutability, trigger-owned versioning, outbox durability, and transactional atomicity. Core database behaviour is tested for real, not mocked.

---

## API Reference

Base URL: `http://localhost:8000/api`

### Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Connectivity status of every backing store |

### Users

| Method | Path | Description |
|---|---|---|
| `GET` | `/users` | List all users |

### Products

| Method | Path | Description |
|---|---|---|
| `GET` | `/products` | List products â€” supports `category`, `search`, `include_inactive`, `skip`, `limit` |
| `GET` | `/products/{id}` | Fetch a single product |
| `POST` | `/products` | Create a product |
| `PUT` | `/products/{id}` | Update a product |

### Orders

| Method | Path | Description |
|---|---|---|
| `POST` | `/orders` | Create an order (writes items + outbox in one transaction) |
| `GET` | `/orders/{id}` | Fetch an order |
| `PATCH` | `/orders/{id}/status` | Update order status |

### Search

| Method | Path | Description |
|---|---|---|
| `POST` | `/search/orders` | Full-text search, filters, pagination, aggregations |

Request parameters: `q`, `statuses`, `date_from`, `date_to`, `price_min`, `price_max`, `page`, `size`.

Response includes `total`, `page`, `size`, `revenue` (aggregated order value), `status_facets`, and `hits`.

### Sync

| Method | Path | Description |
|---|---|---|
| `GET` | `/sync/status/{order_id}` | PostgreSQL vs Elasticsearch sync state for an order |
| `POST` | `/sync/drain-outbox` | Manually trigger an outbox drain |
| `POST` | `/sync/reindex` | Rebuild the entire Elasticsearch index from PostgreSQL |

---

## Data Model

### PostgreSQL

| Table | Purpose |
|---|---|
| `users` | Customer accounts |
| `orders` | Order header, status, total, version |
| `order_items` | Line items with **price snapshot** at purchase time |
| `sync_outbox` | Pending Elasticsearch synchronization events |

Money is stored as `NUMERIC(12,2)` and serialized as a fixed two-decimal string (e.g. `"29.99"`) to avoid floating-point drift.

Order line items are **immutable snapshots**. Editing a product in MongoDB never changes the price or title recorded on a historical order â€” which is why the search index is built purely from PostgreSQL, never from the live catalog.

### MongoDB

Product documents keyed by `_id`, with SKU, title, description, price, category, tags, attributes, variants, active flag, and `updated_at`. Monetary values use `Decimal128` to preserve exact precision.

### Elasticsearch

Index `orders` stores a denormalized projection of each order including customer details and item snapshots. The mapping defines `status` and `items.product_id` as `keyword`, and monetary fields as `scaled_float`, which keeps aggregations fast and exact while still supporting full-text search on customer name and item title.

---

## Configuration

All settings are supplied through environment variables, defined in `.env.example`:

| Variable | Purpose |
|---|---|
| `PG_DSN` | PostgreSQL connection string |
| `MONGO_DSN` | MongoDB connection string |
| `ES_URL` | Elasticsearch base URL |
| `RABBITMQ_URL` | RabbitMQ connection string |
| `CORS_ORIGINS` | Allowed frontend origins |
| `APP_SEED_RUN` | Enable seed execution on start |

---

## Deployment

**Docker Compose (multi-container)** â€” the default. Each service runs in its own container with NGINX handling static assets and reverse-proxying `/api` to the backend.

**Single container** â€” `Dockerfile` at the repository root builds one image containing the Java jar, the NGINX configuration, and Supervisor, which manages the backend process. Suitable for compact single-host deployments.

---

## Operational Notes

- **Elasticsearch mapping drift** â€” if the backend ever starts while Elasticsearch is unreachable, the index can be auto-created with dynamic mapping, which breaks aggregations. `POST /api/sync/reindex` repairs this.
- **Outbox monitoring** â€” pending outbox rows indicate indexing lag. If this count grows, the RabbitMQ consumer or Elasticsearch is likely unavailable; the drain job retries automatically.
- **Sync visibility** â€” the frontend exposes sync state per order, so queued vs fully indexed data is observable directly in the UI.

---

## Documentation

| Path | Contents |
|---|---|
| `docs/` | Design specifications, implementation notes, audits |
| `knowledge-bytes/` | Detailed architecture knowledge base |
| `NOTES.md` | Strategy and decision history |

---


