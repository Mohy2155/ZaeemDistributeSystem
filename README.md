# ZaeemDistributeSystem Architecture Engine

An enterprise-grade, high-throughput B2B logistics and heavy fleet management backend engine. This platform coordinates resource scheduling, handles programmatic invoice generation, and processes immutable ledger accounting transactions for industrial equipment and heavy machinery fleets.
---

## System Capability Matrix

This engine resolves critical operational bottlenecks inherent to high scale asset distribution and heavy equipment operations:

*   **Collision-Free Scheduling Engine:** Guarantees zero double-bookings on high-value machinery (such as Tower Cranes or Traxcavators) via deterministic time-slice overlapping checks directly at the database persistence layer, avoiding typical array lookup semantic errors.
*   **Accruing Balance & Financial Ledger:** Implements a strict, append-only ledger schema tracking real-time client liabilities and organizational accruals with complete mathematical audit trails.
*   **Logistics Ingestion Pipeline:** Consolidates disconnected operational timesheets into structured, unified billing profiles, eliminating manual compliance audits.

---

## Architectural Core & Technology Stack

The system is constructed around a decoupled, domain driven RESTful architecture using the .NET 8 Web API ecosystem and Microsoft SQL Server.

  ## System Architecture & Data Flow:

```mermaid
graph TD
    Client["Client Layer<br>Angular Single Page Application"]
    API["Web API Controllers<br>Input Sanitization & DTO Mapping"]
    Engine["System Engine / Service<br>Business Rules & Validation Framework"]
    EF["Data Persistence Layer<br>Entity Framework Core ORM"]
    SP["Transaction Management<br>Raw T-SQL Stored Procedures"]
    DB["Microsoft SQL Server<br>ACID Compliance & Row-Level Locking"]

    Client -->|HTTPS REST Requests| API
    API --> Engine
    Engine --> EF
    Engine --> SP
    EF --> DB
    SP --> DB

    style Client fill:#fff,stroke:#333,stroke-width:1px
    style DB fill:#f5f5f5,stroke:#333,stroke-width:2px
```
*   **Runtime Framework:** .NET 8.0 SDK (Cross-Platform Execution Core)
*   **Data Access Layer:** Entity Framework Core (EF Core) utilizing optimized LINQ queries for standard operations, alongside low-level database connection hooks for specialized data aggregation.
*   **Database Engine:** Microsoft SQL Server (MSSQL 2022)
*   **Concurrency Paradigm:** Transaction isolation levels paired with programmatic database locks to isolate parallel asset scheduling requests.

---

## Technical Implementation Details

### 1. Concurrency Control & Race Condition Mitigation
To eliminate scheduling collisions under high parallel request volumes, the allocation pipeline relies on explicit database-level isolation rather than application-tier checks. 
*   **Mechanic:** Reservation windows execute against custom T-SQL constraints wrapping localized transactions. 
*   **Validation Logic:** Before saving a lease window, the pipeline audits intersecting chronological ranges via a verification routine:
    $$\text{Collision} \iff (\text{RequestedStart} < \text{ExistingEnd}) \land (\text{RequestedEnd} > \text{ExistingStart})$$
    If an overlap is caught, the transaction rolls back cleanly and the app displays a simple toast informing the user of the temporal overlap, terminating the threat of asset over-allocation.

### 2. Timesheet Consolidation Pipeline
The engine handles raw telemetry and manual timesheet data directly from fleet logs. The backend maps cross-referenced equipment entries, applying structural parsing to standardize operational tokens into unified JSON structures before calculating final balance matrices.
---

## Core Database Schema & Relationships Flow Chart

```mermaid
erDiagram
    MACHINERY {
        Guid Id PK
        String SerialNo
        String Model
        Enum Status
    }

    RESERVATION {
        Guid Id PK
        Guid MachineryId FK
        DateTime StartTime
        DateTime EndTime
    }

    LEDGER_ENTRY {
        Guid Id PK
        Guid MachineryId FK
        Decimal AccruedValue
        Utc Timestamp
    }

    BILLING_WORKSHEET {
        Guid Id PK
        Guid ReservationId FK
        String LangCode
        Decimal CalculatedTotal
    }

    MACHINERY ||--o{ RESERVATION : "has"
    MACHINERY ||--o{ LEDGER_ENTRY : "generates"
    RESERVATION ||--o{ BILLING_WORKSHEET : "bills"
```

---

## API Documentation & Endpoint Specification

All communication exchanges utilize `application/json` formatting. Standard network security configurations filter and reject unauthorized payloads.

### Endpoint Inventory

Base URL Configuration: http://localhost:5000/api
| Domain Context | Method | HTTP Endpoint Routing | Target Operations & Side-Effects |
| :--- | :--- | :--- | :--- |
| **Asset Ledger** | `GET` | `/ledger/balance` | Compiles global financial balance sheets and organizational liabilities. |
| **Asset Ledger** | `POST` | `/ledger/transaction` | Appends a single, un-editable transaction record directly onto the financial ledger. |
| **Fleet Allocator**| `GET` | `/fleet/machinery` | Pulls complete inventory status indexes across active heavy equipment. |
| **Fleet Allocator**| `POST` | `/fleet/reserve` | Evaluates scheduling dates and initializes an isolated machinery booking transaction. |
| **Worksheets** | `POST` | `/worksheets/consolidate` | Runs translation matrix algorithms on Arabic/English data to create a billing output. |

---

## Step-by-Step Local Deployment Sequence

### Environment Dependencies
*   .NET 8.0 SDK or higher
*   SQL Server (Express, LocalDB, or a Dockerized MSSQL Instance)

### 1. Database Configuration String Setup
Modify your local configuration path within `src/ZaeemDistribute.Api/appsettings.json` to align with your running database credentials:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_LOCAL_INSTANCE;Database=ZaeemDistributeDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True;"
  }
}
```
### 2. Schema Migration Application
Initialize the database instance and programmatically generate your system tables and seed data arrays using the Entity Framework CLI tools:
 dotnet ef database update --project ZaeemDistribute.Api


### 3. Application Execution
Boot up the integrated runtime environment from your root terminal:
dotnet run --project ZaeemDistribute.Api

The server will bind to your network interfaces and establish operational state listening lines on its configured ports (http://localhost:5000 / https://localhost:7123).

Security Architecture & Middleware Pipeline
CORS Routing Matrix: The startup pipeline utilizes custom cross-origin resource strategies designed to white-list your development user interface on port http://localhost:4200 to guarantee smooth, secure, authenticated API handshakes.

Transaction Integrity: Database updates operate via clean transactional boundaries. In the event of system outages or parsing defects midway through a process, the state database is rolled back immediately to protect structural records.

