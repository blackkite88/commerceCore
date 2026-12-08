# E-Commerce Microservices Platform (`ecommerce-microservices`)

A cloud-native, event-driven e-commerce backend built with Node.js (ES Modules), Express, Microsoft SQL Server, Redis, Apache Kafka (KRaft), and Nginx.

## Architecture Overview

- **API Gateway (`nginx`)**: Single public entrypoint on port `80` handling routing, CORS (`http://localhost:8080`), payload limits, static media delivery (`/uploads/`), and blocking external access to internal endpoints (`/api/internal/*` and `/api/cart/merge` return `403`).
- **Database-per-Service Isolation**: A single SQL Server 2022 container hosts an isolated logical database per SQL-backed service (`identity_service`, `catalog_service`, `inventory_service`, `order_service`, `media_service`, `notification_service`). Each service creates its database and applies its own `DDL`, `DML`, and `SP` migrations on startup.
- **Transactional Outbox & Saga Choreography**: State changes and `outbox_events` inserts execute inside the same SQL Server transaction. Each outbox-enabled service runs a background poller (`OUTBOX_POLL_INTERVAL_MS`, default `2000ms`) that publishes pending events to Kafka, while consumers enforce idempotency (e.g., `processed_orders`, `notification_logs`).
- **Redis Cache & Cart Store**: Used for cache-aside lookups and as the primary datastore for `cart-service`.

```text
Client ──▶ Nginx (:80)
             ├── /api/auth, /api/addresses       ──▶ identity-service (:5000) ──▶ SQL Server (identity_service)
             ├── /api/categories, /api/products  ──▶ catalog-service  (:5001) ──▶ SQL Server (catalog_service) + Redis
             ├── /api/stock                      ──▶ inventory-service(:5002) ──▶ SQL Server (inventory_service) + Redis
             ├── /api/cart                       ──▶ cart-service     (:5003) ──▶ Redis
             ├── /api/orders                     ──▶ order-service    (:5004) ──▶ SQL Server (order_service) + Redis
             ├── /api/products/*/images          ──▶ media-service    (:5005) ──▶ SQL Server (media_service) + Redis + Volume
             └── /uploads/                       ──▶ Shared uploads volume

Kafka (:9092) ◀── Outbox Pollers ──▶ order-service, inventory-service, media-service, notification-service (:5006)
```

---

## Services & Infrastructure

### Application Services

| Service | Host Port | Datastore | Swagger Docs | Responsibility |
| :--- | :---: | :--- | :---: | :--- |
| `identity-service` | `5000` | SQL Server (`identity_service`) | `/api-docs` | Registration, JWT access/refresh auth, password reset email, user addresses, internal user contact API |
| `catalog-service` | `5001` | SQL Server (`catalog_service`), Redis | — | Product & category catalog *(Note: `services/catalog-service/` is currently an empty placeholder directory)* |
| `inventory-service` | `5002` | SQL Server (`inventory_service`), Redis | `/api-docs` | Stock levels, admin adjustments, order stock reservation & release via Kafka |
| `cart-service` | `5003` | Redis | — | Guest & authenticated shopping carts, guest-to-user cart merge, internal cart clearing |
| `order-service` | `5004` | SQL Server (`order_service`), Redis | `/api-docs` | Idempotent checkout, order queries, admin status transitions, cancellation & stock release |
| `media-service` | `5005` | SQL Server (`media_service`), Redis | `/api-docs` | Product image uploads (`multer`), async image resizing (`sharp` via Kafka), primary image selection |
| `notification-service` | `5006` | SQL Server (`notification_service`) | — | Background Kafka consumer that emails users on order confirmation/cancellation and logs deliveries |

### Shared Infrastructure

| Component | Image | Host Port | Container Port | Notes |
| :--- | :--- | :---: | :---: | :--- |
| `db` | `mcr.microsoft.com/mssql/server:2022-latest` | `1434` | `1433` | Services connect internally on `1433`; use `1434` from host GUI clients |
| `redis` | `redis:7-alpine` | `6379` | `6379` | Append-only persistence enabled |
| `kafka` | `apache/kafka:3.7.0` | `9092` | `9092` | Single-node KRaft mode (auto-creates topics) |
| `nginx` | `nginx:1.27-alpine` | `80` | `80` | Reverse proxy, CORS, and static `/uploads/` |

---

## Event-Driven Flows (Kafka Topics)

| Topic | Producer | Consumer(s) | Purpose |
| :--- | :--- | :--- | :--- |
| `product.created` | `catalog-service` | `inventory-service` | Initializes stock rows for new products |
| `order.created` | `order-service` | `inventory-service` | Triggers all-or-nothing stock reservation (`reserve_stock_for_order`) |
| `inventory.reserved` | `inventory-service` | `order-service` | Confirms reservation and transitions order status |
| `inventory.rejected` | `inventory-service` | `order-service` | Cancels order when any line item lacks stock |
| `order.stock_release_requested` | `order-service` | `inventory-service` | Releases reserved stock when a `Processing` order is cancelled |
| `order.confirmed` | `order-service` | `notification-service` | Sends order confirmation email to the user |
| `order.cancelled` | `order-service` | `notification-service` | Sends order cancellation email to the user |
| `image.uploaded` | `media-service` | `media-service` | Triggers async thumbnail/preview generation via `sharp` |
| `image.processed` | `media-service` | — | Emitted after image processing completes |

---

## Prerequisites

- **Docker** and **Docker Compose**
- **Node.js 20+** and **npm** (for root scripts and database migration tooling)

---

## Getting Started

### 1. Run in Development Mode (Hot Reload)

By default, `docker compose` merges `docker-compose.yml` with `docker-compose.override.yml`, which uses each service's `dev` Dockerfile stage, bind-mounts source files, and runs `nodemon` (`npm run dev`):

```bash
npm run up:build
```

> **Important:** `services/catalog-service/` is currently empty (missing `Dockerfile` and `package.json`). Until `catalog-service` is implemented, building or starting the full stack (`npm run up:build`, `npm run up`, or `npm run install:all`) will fail on `catalog-service`. You can start the implemented services individually, for example:
> ```bash
> docker compose up -d --build db redis kafka identity-service inventory-service cart-service order-service media-service notification-service
> ```

### 2. Run in Production Mode

Pass only `docker-compose.yml` to skip `docker-compose.override.yml` (runs the pruned `production` target as the non-root `node` user without bind mounts):

```bash
docker compose -f docker-compose.yml up -d --build
```

### 3. Useful Root Commands

Defined in `package.json`:

| Command | Description |
| :--- | :--- |
| `npm run up` | Start containers in detached mode (`docker compose up -d`) |
| `npm run up:build` | Rebuild images and start containers (`docker compose up -d --build`) |
| `npm run down` | Stop and remove containers (`docker compose down`) |
| `npm run logs` | Follow logs across all containers (`docker compose logs -f`) |
| `npm run install:all` | Run `npm install` inside every service directory |
| `npm run make:migration -- <service> <DDL\|DML\|SP> <name>` | Generate a timestamped SQL migration file |

---

## Configuration & Secrets

Environment defaults are defined in `docker-compose.yml` under `x-shared-env` and per-service `environment` blocks:

- **`JWT_ACCESS_SECRET`**: Must be identical across all services that verify JWTs (`identity`, `catalog`, `inventory`, `cart`, `order`, `media`). A mismatch in `cart-service` will silently fall back to guest mode.
- **`JWT_REFRESH_SECRET`**: Used by `identity-service` for refresh tokens.
- **`INTERNAL_SERVICE_SECRET`**: Shared secret authenticating internal service-to-service HTTP calls (`x-internal-secret`), such as `order-service`/`notification-service` calling `identity-service`, or `identity-service`/`order-service` calling `cart-service`.
- **`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`**: Set to placeholder values in `docker-compose.yml` for `identity-service` and `notification-service`. Replace with real SMTP credentials (or a local tool like Mailhog/Mailtrap) for password-reset and order emails.
- **CORS Origin**: Configured in `nginx/nginx.conf` to allow `http://localhost:8080` with credentials.

---

## Database Migrations

SQL-backed services (`identity-service`, `inventory-service`, `order-service`, `media-service`, `notification-service`) automatically ensure their database exists and execute pending migrations on startup via `src/database/scripts/migrate.js`, tracking applied scripts in `schema_migrations`.

To create a new timestamped migration (`YYYYMMDD_HHMMSS_<slug>.sql`):

```bash
npm run make:migration -- order-service DDL add_tracking_number_to_orders
```

Valid migration types:
- `DDL` — Table/index schema definitions
- `DML` — Seed or data scripts
- `SP` — Stored procedures (`CREATE OR ALTER PROCEDURE`)

To run migrations manually for a specific service:

```bash
npm --prefix services/order-service run migrate
```

---

## API Routes Overview

All public endpoints are exposed through Nginx on `http://localhost` (port `80`):

- **Gateway Health**: `GET /health`
- **Identity (`identity-service`)**
  - Auth: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/logout`, `POST /api/auth/forgot-password`, `POST /api/auth/reset-password`, `GET /api/auth/me`
  - Addresses: `GET /api/addresses`, `POST /api/addresses`, `GET /api/addresses/:id`
- **Inventory (`inventory-service`)**
  - `GET /api/stock/batch?ids=1,2,3`
  - `PATCH /api/stock/:productId` *(Admin)*
  - `PUT /api/stock/:productId` *(Admin)*
- **Cart (`cart-service`)**
  - `GET /api/cart`, `POST /api/cart/items`, `PATCH /api/cart/items/:productId`, `DELETE /api/cart/items/:productId`, `DELETE /api/cart`
- **Orders (`order-service`)**
  - `GET /api/orders`, `GET /api/orders/:id`, `POST /api/orders`, `PATCH /api/orders/:id/cancel`
  - `GET /api/orders/admin` *(Admin)*, `PUT /api/orders/:id/status` *(Admin)*
- **Media (`media-service`)**
  - `GET /api/products/images/batch`, `GET /api/products/:id/images`
  - `POST /api/products/:id/images` *(Admin, max 6MB)*, `PATCH /api/products/:id/images/:imageId/primary` *(Admin)*, `DELETE /api/products/:id/images/:imageId` *(Admin)*
  - Static processed files served at `/uploads/*`
- **Internal-Only Endpoints** *(Blocked at Nginx with `403`, accessible on the Docker network with `x-internal-secret`)*:
  - `GET /api/internal/users/:id/contact` (`identity-service`)
  - `POST /api/internal/cart/clear` (`cart-service`)
  - `POST /api/cart/merge` (`cart-service`)

Service health endpoints are exposed directly on each service port at `/api/health` (and `/api/health/liveness`, `/api/health/readiness` on SQL-backed services; `/api/health` on `notification-service`). Interactive Swagger UI is available at `http://localhost:<port>/api-docs` for `identity-service` (`5000`), `inventory-service` (`5002`), `order-service` (`5004`), and `media-service` (`5005`).

---

## Repository Structure

```text
.
├── docker-compose.yml           # Base orchestration for infra and all services
├── docker-compose.override.yml  # Dev overrides (hot-reload bind mounts + nodemon)
├── eslint.config.js             # ESLint configuration
├── package.json                 # Root workspace helper scripts
├── nginx/
│   └── nginx.conf               # API gateway & static uploads configuration
├── schemas/
│   └── IdentityDb.sql           # Reference identity database schema
├── tools/
│   └── make-migration.js        # Timestamped SQL migration generator
└── services/
    ├── cart-service/
    ├── catalog-service/         # Empty directory (to be implemented)
    ├── identity-service/
    ├── inventory-service/
    ├── media-service/
    ├── notification-service/
    └── order-service/
```
