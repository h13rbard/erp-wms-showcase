<div align="center">

# CORE-76 ERP & WMS
### Multi-Branch Inventory, RFID Package Traceability & Metrc Compliance Platform

**High-integrity warehouse and retail operations engine built with Rust (Axum), PostgreSQL, Astro, and n8n.**

![Rust](https://img.shields.io/badge/Rust-Axum%20%7C%20SQLx-000000?style=for-the-badge&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ACID%20Kardex-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-Bilingual%20EN%2FES-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-Immutable%20Deploy-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-Async%20Outbox-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

> *Note: This is a **code-free public showcase** documenting the architecture, domain workflows, and design decisions of a private production repository.*

</div>

---

## Overview

**CORE-76 ERP & WMS** is a lightweight, purpose-built monorepo engineered for multi-branch retail and warehouse environments requiring strict inventory traceability, financial accuracy, and regulatory compliance (**Metrc / RFID**).

Instead of relying on bloated off-the-shelf platforms, the system pairs a transactional **Rust (Axum + SQLx)** core with a fast, multilingual (**EN / ES**) **Astro** operational frontend and an asynchronous **Transactional Outbox → n8n** event pipeline.

---

## System Architecture

![System Architecture](./docs/system-architecture.svg)

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Core Engine (`erp-core`)** | Rust, Axum, SQLx, `rust_decimal` | ACID inventory ledger (Kardex), lot conversions, weighted average cost, RBAC/JWT auth, and API v1. |
| **Data Store** | PostgreSQL | Canonical locking by UUID, immutable `kardex_movimientos`, `paquetes_inventario`, `caja_turnos`, and `outbox_eventos`. |
| **Operational UI (`erp-web`)** | Astro, Tailwind CSS, Vanilla JS | Bilingual (`EN / ES`) dashboard, RFID burst capture terminal, POS cash register, and Excel/CSV reporting. |
| **Event Automation** | Transactional Outbox + n8n | Decoupled webhook delivery with HMAC signature verification and idempotency checks for alerts and integrations. |
| **Deployment** | Podman (`Containerfile` + `compose.yml`) | Multi-stage, immutable builds with offline SQLx verification (`SQLX_OFFLINE=true`). |

---

## Core Modules & Capabilities

### 1. Immutable Kardex & Multi-Branch Operations
- Real-time stock visibility across a central warehouse and retail branches.
- Canonical row-level UUID locking (`FOR UPDATE`) to prevent race conditions and deadlocks during concurrent stock movements.
- Full transfer workflow between locations with in-transit tracking and audit trail.

### 2. RFID / HID Burst Capture & Package UID Traceability
![RFID & 3-Way Reconciliation Flow](./docs/rfid-traceability-flow.svg)
- High-speed **24-character Metrc `package_uid` scanning** optimized for HID/RFID handheld readers.
- Real-time duplicate filtering in the browser before committing cycle counts or supplier receipts to the Rust engine.
- **FEFO (First Expired, First Out)** expiration traffic-light monitoring (`30d / 60d / 90d` windows).

### 3. Lot Conversions & Weighted Average Cost
- Atomic transformation of bulk or case SKUs (`CASE-01`) into individual retail units (`UNIT-01`).
- Optional **Metrc `package_uid` lineage**: when opening a tracked source package, the destination package automatically inherits `batch_number` and `expiration_date` while recalculating weighted average cost in the same database transaction.

### 4. 3-Way Reconciliation (ERP / POS / Metrc)
- Idempotent CSV ingestion for daily retail POS exports and official Metrc compliance reports.
- Automated variance detection across physical stock, POS sales, and regulatory records, triggering Outbox alerts when discrepancies occur.

### 5. Smart POS Cash Register & Blind Cash Count
- Shift-based cash session control (`ABIERTA`, `CERRADA_CUADRADA`, `CERRADA_CON_DIFERENCIA`).
- Supports mixed payment tracking (cash, card, bank transfer) plus cash-in / cash-out movements.
- **Blind cash count closing**: operators declare counted cash without seeing the expected total; any variance automatically queues an audit alert via the Outbox.

### 6. Master Catalog & Role-Based Access Control (RBAC)
- Dynamic CRUD for products (SKU, barcode, pricing, min stock, tax rate, supplier link) and suppliers.
- **Argon2** password hashing and **JWT** authentication with four operational roles:
  - `admin` — Global multi-branch access and user/role administration.
  - `almacenista` — Warehouse operations, RFID scanning, and conversions.
  - `gerente_sucursal` — Scoped strictly to their assigned retail branch.
  - `auditor_metrc` — Read/audit access for compliance and 3-way reconciliation.

---

## Asynchronous Outbox & n8n Pipeline

![Outbox to n8n Flow](./docs/n8n-outbox-flow.svg)

Every critical operation (conversions, transfers, reconciliation alerts, waste logs, cash variances) writes an event to `public.outbox_eventos` **within the same PostgreSQL transaction** as the business update.

- **HMAC Verification:** Outbound webhooks are signed and verified before processing in n8n.
- **Idempotency:** Duplicate deliveries are safely ignored without double-firing notifications.
- **Topic Routing:** Events are normalized, classified, and routed to dedicated handlers (e.g., reconciliation alerts, transfer status updates, conversion tracking).

---


---

## Interface Previews

| Executive Dashboard (EN / ES) | RFID / HID Burst Terminal |
| :---: | :---: |
| ![Executive Dashboard](./screenshots/dashboard-bilingual.png) | ![RFID Burst Terminal](./screenshots/rfid-burst-terminal.png) |

| POS Reconciliation |
| :---: |
| ![POS Cash Register](./screenshots/reconciliation.png) |


## Feature Flags & Bilingual Support

The Astro frontend adapts dynamically via environment configuration:
- `PUBLIC_DEFAULT_LANG` — Instant **`EN | ES`** runtime switching with `localStorage` persistence.
- `PUBLIC_MODO_METRC` — Enables/disables Metrc compliance, RFID burst terminal, and 3-way reconciliation views.
- `PUBLIC_MODO_POS_CAJA` — Enables/disables POS shift & blind cash count workflows.

---

## Security & Immutable Deployment

- **Zero-trust auth:** Argon2id password hashing + stateless JWT Bearer tokens + branch-level RBAC middleware.
- **Financial precision:** All monetary and inventory math uses fixed-point `rust_decimal` (never floating-point).
- **Offline-verified builds:** `cargo sqlx prepare` bundles query metadata into `.sqlx/` so multi-stage Podman `Containerfile`s compile cleanly without live database access.

---

## Contact

Designed and engineered by CORE-76 Consulting — Linux Infrastructure, Databases, Observability & Custom ERP/WMS Systems.

    🌐 Website: core-76.com

    💼 Focus: Rust / Axum • PostgreSQL • Astro • Podman • n8n • Wazuh / Prometheus / Grafana

## Repository Structure (Showcase)

```text
erp-wms-showcase/
├── docs/
│   ├── system-architecture.svg
│   ├── rfid-traceability-flow.svg
│   └── n8n-outbox-flow.svg
├── screenshots/
│   ├── dashboard-bilingual.png
│   ├── rfid-burst-terminal.png
│   └── reconciliation.png
└── README.md
