# Dune Architecture Design Document

## 1. System Overview
Dune is a holistic personal finance platform bridging daily expense tracking with long-term wealth management. It features a unified net worth dashboard, intelligent expense tracking, and financial impact analysis. Validated data is ingested via manual entry, file uploads (CSV), or direct email forwarding.

## 2. Technology Stack

### Frontend (User Interface)
- **Framework**: React via **TanStack Start** (SSR/ISR capabilities).
- **Styling**: TailwindCSS (or Vanilla CSS per recent preferences, though Tailwind is industry standard for rapid dev).
- **State Management**: TanStack Query (Server State).

### Backend (API & Logic)
- **API Framework**: **FastAPI** (Python). High performance, async, easy integration with Data/AI libs.
- **Worker/Scheduler**: **Supabase Edge Functions** (for lightweight triggers) + Internal Async Task Queue (within FastAPI or separate worker) for heavy processing.
- **LLM**: **Gemini** (via OpenRouter/Google AI Studio) for data extraction and categorization.

### Data Persistence
- **Primary Database**: **PostgreSQL** (Managed via Supabase or Neon).
- **Timeseries Extension**: **TimescaleDB** (enabled on Postgres) for efficient storage of historical price data and high-frequency net worth snapshots.
- **Object Storage**: **Supabase Storage** (S3 Compatible) for raw bank statement PDFs and CSVs.

### Infrastructure & External Services
- **Inbound Email**: **Cloudflare Email Workers** (Wildcard routing `*@inbox.dune.app` -> API Webhook).
- **Email Sending**: **Nodemailer** (via SMTP provider like Resend/SendGrid/Postmark).
- **Containerization**: **Docker** (Dev & Prod parity).

---

## 3. High-Level Architecture

```mermaid
graph TD
    User["User"]
    
    subgraph "Clients"
        Web["Web App (TanStack Start)"]
        EmailClient["Email Client"]
    end

    subgraph "Edge / Ingestion"
        CF["Cloudflare Email Worker"]
    end

    subgraph "Dune Backend (Containerized)"
        API["FastAPI Server"]
        Worker["Async Process (Ingestion/LLM)"]
    end

    subgraph "Services & Storage"
        DB[("Postgres + TimescaleDB")]
        Storage[("Object Storage (S3)")]
        LLM["Gemini API"]
    end

    %% Flows
    User -- "Interacts" --> Web
    User -- "Forwards PDF" --> EmailClient
    
    EmailClient -- "SMTP to *@inbox.dune.app" --> CF
    CF -- "POST /webhooks/inbound-email" --> API
    
    Web -- "HTTP / REST" --> API
    
    API -- "Read/Write" --> DB
    API -- "Upload Files" --> Storage
    
    API -- "Dispatch Task" --> Worker
    Worker -- "Fetch Unprocessed" --> DB
    Worker -- "Read File" --> Storage
    Worker -- "Extract/Categorize" --> LLM
    Worker -- "Save Result" --> DB
```

---

## 4. Key Workflows

### 4.1. Intelligent Ingestion Pipeline ("The Inbox")

The core integration requirement is turning unstructured files (PDFs/CSVs) into structured Transactions.

1.  **Ingestion Source**:
    *   **Manual**: Upload via Web UI.
    *   **Email**: User forwards statement to `[alias]@inbox.dune.app`.
2.  **Capture**:
    *   Cloudflare Worker receives email, extracts attachment & sender.
    *   Worker sends Payload to Backend Webhook.
    *   Backend validates `inbox_alias` to identify User.
    *   File stored in Object Storage (`inbox/`); Record created in DB (`table: inbox_items`, status: `PENDING`).
3.  **Processing (Async)**:
    *   Worker detects `PENDING` item.
    *   **Extraction**: LLM (Gemini) reads file content -> Extracts Date, Amount, Merchant, Currency.
    *   **Normalization**: format dates to ISO-8601, normalize merchant names ("UBER *TRIP" -> "Uber").
    *   **De-duplication**: Check against existing DB records (fuzzy match on Date/Amount).
    *   **Categorization**: LLM assigns category with Confidence Score.
4.  **Staging**:
    *   Item status updated to `STAGED`.
    *   User reviews in "Inbox" UI:
        *   Confirms/Edits details.
        *   Accepts/Rejects duplicates.
5.  **Commit**:
    *   Approved items move to `transactions` table.
    *   `inbox_item` archived.

### 4.2. Net Worth Calculation (Timeseries)

1.  **Trigger**: New transaction added, or Market Data refresh.
2.  **Calculation**:
    *   Sum of all Asset Accounts (Current Balance).
    *   Less: Sum of Liability Accounts.
3.  **Snapshot**:
    *   Write result to `net_worth_snapshots` (Timescale hypertable).
    *   `timestamp`, `user_id`, `total_amount`, `currency`.

---

## 5. Data Model (Simplified)

### `users`
*   `id` (UUID, PK)
*   `email` (Unique)
*   `inbox_alias` (Unique, e.g., "wole.x9z@inbox.dune.app")

### `accounts`
*   `id` (UUID, PK)
*   `user_id` (FK)
*   `name` (e.g., "Chase Sapphire")
*   `type` (Asset, Liability, Investment)
*   `currency`

### `inbox_items` (Staging Area)
*   `id` (UUID)
*   `user_id` (FK)
*   `file_path` (Storage URL, nullable)
*   `raw_content` (Text, nullable)
*   `parsed_data` (JSONB: { amount, date, merchant, ... })
*   `status` (PENDING, PROCESSED, ERROR, COMMITTED)
*   `ai_confidence` (Float)

### `transactions` (Ledger)
*   `id` (UUID)
*   `account_id` (FK)
*   `date` (Timestamp)
*   `amount` (Decimal)
*   `merchant` (String)
*   `category_id` (FK)
*   `tags` (Array)

### `net_worth_snapshots` (Timeseries Hypertable)
*   `time` (Timestamp, PK part)
*   `user_id` (FK)
*   `amount` (Decimal)
*   `currency`

---

## 6. Implementation Strategy

1.  **Setup**: Docker Compose for Postgres + Timescale + Local FastAPI.
2.  **DB Schema**: Init SQL scripts for tables + Timescale hypertable conversion.
3.  **Backend Core**: FastAPI setup, Database connection (SQLModel/SQLAlchemy).
4.  **Ingestion Vertical**:
    *   Endpoint: `/api/webhooks/inbound-email`.
    *   Mock Cloudflare Worker for local dev (curl script).
    *   LLM Service integration (Gemini Client).
5.  **UI Core**: TanStack Start scaffolding, Authentication, "Inbox" Table View.
