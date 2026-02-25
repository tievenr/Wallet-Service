# Wallet Service

A production-ready internal wallet system for managing virtual currencies with strong consistency guarantees. Deployed on AWS EC2 with automated CI/CD, featuring double-entry bookkeeping, pessimistic locking for concurrency control, and complete audit trails.

## Live Demo

**Production deployment running on AWS EC2:**
- **API Base URL**: http://16.171.254.143:8080
- **Interactive Docs**: http://16.171.254.143:8080/docs
- **Health Check**: http://16.171.254.143:8080/health/ready

**Try it now:**
```bash
# Check balance
curl http://16.171.254.143:8080/api/v1/wallets/1/balance?asset_type_id=1

# Make a transaction
curl -X POST http://16.171.254.143:8080/api/v1/transactions/topup \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key": "demo-001", "user_id": 1, "asset_type": "COIN", "amount": 100.00}'
```

> **Note**: This is a demo API for portfolio purposes. Feel free to test the endpoints!

## Key Features

- **Concurrency Control**: Pessimistic locking prevents race conditions under high traffic
- **Double-Entry Ledger**: Every transaction creates balanced ledger entries for complete audit trails
- **Idempotency**: Duplicate requests return cached results, preventing double-charges
- **Strong Consistency**: Balances never go negative, deadlock-free transaction processing
- **CI/CD Pipeline**: Automated testing (69 tests) and deployment via GitHub Actions
- **Production-Ready**: Deployed on AWS EC2 with Nginx reverse proxy and Docker Compose

**Transaction Types:**
- **TOPUP**: User purchases credits (Treasury → User)
- **BONUS**: System grants promotional credits (Marketing → User)  
- **SPEND**: User spends credits on services (User → Revenue)

**Tech Stack**: FastAPI | MySQL 8.0 (InnoDB) | SQLAlchemy | Docker | Nginx | AWS EC2 | GitHub Actions

## Architecture


### System Architecture

```mermaid
graph TB
    Client[HTTP Client]
    API[FastAPI Application<br/>Port 8000]
    Service[Service Layer<br/>Transaction Processing]
    Repo[Repository Layer<br/>Data Access + Locking]
    DB[(MySQL 8.0<br/>InnoDB Storage Engine)]
    
    Client -->|REST API| API
    API -->|Business Logic| Service
    Service -->|Data Access| Repo
    Repo -->|SQL + SELECT FOR UPDATE| DB
    
    style API fill:#0ea5e9,stroke:#0284c7,stroke-width:2px,color:#000
    style Service fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#000
    style Repo fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    style DB fill:#10b981,stroke:#059669,stroke-width:2px,color:#000
```

### Transaction Flow

```
┌────────┐         ┌─────────┐         ┌─────────┐         ┌──────────┐
│ Client │         │   API   │         │ Service │         │ Database │
└───┬────┘         └────┬────┘         └────┬────┘         └────┬─────┘
    │                   │                   │                   │
    │ POST /spend       │                   │                   │
    ├──────────────────>│                   │                   │
    │                   │ process_spend()   │                   │
    │                   ├──────────────────>│                   │
    │                   │                   │                   │
    │                   │                   │ Check idempotency │
    │                   │                   ├──────────────────>│
    │                   │                   │                   │
    │                   │                   │  Already exists?  │
    │                   │                   │<──────────────────┤
    │                   │                   │      (YES)        │
    │                   │                   │  Return cached    │
    │                   │                   │<──────────────────┤
    │                   │                   │                   │
    │                   │                   │      (NO)         │
    │                   │                   │ BEGIN TRANSACTION │
    │                   │                   ├──────────────────>│
    │                   │                   │                   │
    │                   │                   │ SELECT FOR UPDATE │
    │                   │                   │  (Lock wallets)   │
    │                   │                   ├──────────────────>│
    │                   │                   │  Locks acquired   │
    │                   │                   │<──────────────────┤
    │                   │                   │                   │
    │                   │                   │ Validate balance  │
    │                   │                   │─┐                 │
    │                   │                   │ │ Check funds     │
    │                   │                   │<┘                 │
    │                   │                   │                   │
    │                   │                   │ UPDATE balances   │
    │                   │                   ├──────────────────>│
    │                   │                   │                   │
    │                   │                   │ INSERT ledger     │
    │                   │                   ├──────────────────>│
    │                   │                   │                   │
    │                   │                   │ UPDATE status     │
    │                   │                   ├──────────────────>│
    │                   │                   │                   │
    │                   │                   │ COMMIT            │
    │                   │                   ├──────────────────>│
    │                   │                   │ (Release locks)   │
    │                   │                   │<──────────────────┤
    │                   │                   │                   │
    │                   │ Transaction       │                   │
    │                   │<──────────────────┤                   │
    │                   │                   │                   │
    │  200 OK           │                   │                   │
    │<──────────────────┤                   │                   │
    │  {result}         │                   │                   │
    │                   │                   │                   │
```

## Deployment

### Production Infrastructure

**AWS EC2 Setup:**
- **Instance**: Ubuntu 22.04 LTS (t2.micro)
- **Reverse Proxy**: Nginx routing port 8080 → FastAPI (8000)
- **Containerization**: Docker Compose with restart policies
- **Database**: MySQL 8.0 with persistent volume storage

**CI/CD Pipeline (GitHub Actions):**

1. **Test Job** (runs on every push):
   - Spins up MySQL 8.0 service container
   - Runs database migrations via Alembic
   - Executes 69 tests including concurrency tests
   - Tests must pass before deployment

2. **Deploy Job** (runs on push to main):
   - SSHs into EC2 instance
   - Pulls latest code from GitHub
   - Rebuilds Docker containers
   - Validates deployment via health check
   - Completes in ~2-4 minutes

**Manual Deployment:**
```bash
# On EC2 instance
cd ~/wallet-service
git pull origin main
docker-compose -f docker-compose.prod.yml up -d --build
```

## System Wallets

The service uses three system wallets per asset type for internal accounting:

| Wallet | User ID | Purpose |
|--------|---------|------|
| **TREASURY** | -1 | Source of funds for TOPUP transactions |
| **MARKETING** | -2 | Source of funds for BONUS transactions |
| **REVENUE** | -3 | Destination for SPEND transactions |

Each system wallet is seeded with 1,000,000 units per asset type (except REVENUE which starts at 0).

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Port 3306 (MySQL) and 8000 (API) available

### Setup and Run

```bash
# Clone the repository
git clone https://github.com/tievenr/Wallet-Service.git
cd Wallet-Service

# Copy environment configuration
cp .env.example .env

# Start services (MySQL + API)
./scripts/startup.sh
```

The API will be available at:
- **API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs (Swagger UI)
- **Health Check**: http://localhost:8000/health

### Verify Installation

```bash
# Check health endpoint
curl http://localhost:8000/health

# Expected response:
# {"status":"healthy"}
```

## API Usage

### TOPUP Transaction Example

```bash
curl -X POST http://localhost:8000/api/v1/transactions/topup \
  -H "Content-Type: application/json" \
  -d '{
    "idempotency_key": "topup-user1-001",
    "user_id": 1,
    "asset_type": "COIN",
    "amount": 100.00,
    "metadata": {"payment_id": "pay_123"}
  }'
```

**Response:**
```json
{
  "transaction_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "idempotency_key": "topup-user1-001",
  "transaction_type": "TOPUP",
  "user_id": 1,
  "asset_type_id": 1,
  "amount": "100.00000000",
  "status": "COMPLETED",
  "created_at": "2026-02-07T10:30:00",
  "completed_at": "2026-02-07T10:30:00"
}
```

**Additional endpoints:**
- `POST /api/v1/transactions/bonus` - Grant promotional credits
- `POST /api/v1/transactions/spend` - Spend credits on services  
- `GET /api/v1/wallets/{user_id}/balance` - Check wallet balance

Full API documentation with interactive testing available at: http://16.171.254.143:8080/docs

## Deployment

### Production Infrastructure

**AWS EC2 Setup:**
- **Instance**: Ubuntu 22.04 LTS (t2.micro)
- **Reverse Proxy**: Nginx routing port 8080 → FastAPI (8000)
- **Containerization**: Docker Compose with restart policies
- **Database**: MySQL 8.0 with persistent volume storage

**CI/CD Pipeline (GitHub Actions):**

1. **Test Job** (runs on every push):
   - Spins up MySQL 8.0 service container
   - Runs database migrations via Alembic
   - Executes 69 tests including concurrency tests
   - Tests must pass before deployment

2. **Deploy Job** (runs on push to main):
   - SSHs into EC2 instance
   - Pulls latest code from GitHub
   - Rebuilds Docker containers
   - Validates deployment via health check
   - Completes in ~2-4 minutes

**Manual Deployment:**
```bash
# On EC2 instance
cd ~/wallet-service
git pull origin main
docker-compose -f docker-compose.prod.yml up -d --build
```

## System Wallets

The service uses three system wallets per asset type for internal accounting:

| Wallet | User ID | Purpose |
|--------|---------|---------|
| **TREASURY** | -1 | Source of funds for TOPUP transactions |
| **MARKETING** | -2 | Source of funds for BONUS transactions |
| **REVENUE** | -3 | Destination for SPEND transactions |

Each system wallet is seeded with 1,000,000 units per asset type (except REVENUE which starts at 0).

## Core Design Decisions

### 1. Double-Entry Ledger System

Every transaction creates two ledger entries with opposite signs, ensuring the sum of all entries equals zero. This provides:

- **Complete Audit Trail**: Every balance change is recorded with before/after snapshots
- **Data Integrity**: The system is self-verifying (sum of entries = 0)
- **Forensic Analysis**: Trace any balance discrepancy to its source transaction

**Example**: User spends 50 COIN
```
Ledger Entry 1 (User Wallet):
  - Type: DEBIT
  - Amount: -50.00
  - Balance: 100.00 → 50.00

Ledger Entry 2 (Revenue Wallet):
  - Type: CREDIT
  - Amount: +50.00
  - Balance: 0.00 → 50.00

Sum: -50 + 50 = 0 ✓
```

### 2. Concurrency Control (Pessimistic Locking)

The service uses database row-level locks (`SELECT ... FOR UPDATE`) to prevent race conditions:

```python
# Lock wallets before any balance operations
user_wallet = wallet_repo.get_wallet_with_lock(db, user_id, asset_type_id)
revenue_wallet = wallet_repo.get_wallet_with_lock(db, SYSTEM_USER_IDS["REVENUE"], asset_type_id)

# Locks are held until transaction commits
# Other threads attempting to lock the same wallets will WAIT
```

**Why Pessimistic Locking?**
- **Strong Consistency**: Impossible for two threads to simultaneously modify the same wallet
- **Automatic Serialization**: Database handles contention, no application-level retry logic needed
- **Low Latency**: Transactions complete in < 40ms even under load

**Critical Fix**: The initial implementation had a bug where `update_wallet_balance()` performed a new query instead of modifying the locked wallet object, effectively bypassing the lock. This was fixed by passing the locked wallet object directly.

### 3. Idempotency

Every transaction requires a unique `idempotency_key`. If a duplicate request arrives:

```python
# Check if already processed
existing = transaction_repo.get_by_idempotency_key(db, request.idempotency_key)
if existing:
    return existing  # Return cached result, no reprocessing
```

**Use Cases**:
- Network retries don't duplicate charges
- Client-side "double-click" protection
- Webhook replay safety

**Implementation**: Unique index on `transactions.idempotency_key` enforces database-level uniqueness.

### 4. Deadlock Avoidance

When a transaction requires multiple wallet locks, they are **always acquired in ascending wallet ID order**:

```python
# Correct: Always lock lower ID first
if user_wallet.id < revenue_wallet.id:
    lock(user_wallet)
    lock(revenue_wallet)
else:
    lock(revenue_wallet)
    lock(user_wallet)
```

**Why This Works**:
- Thread A locks wallet 100 then wallet 200
- Thread B locks wallet 100 then wallet 200 (same order)
- Result: Thread B waits for Thread A to release wallet 100, never creating a circular dependency

**System Wallet Design**: System wallets (Treasury=-1, Marketing=-2, Revenue=-3) use negative user_ids, ensuring they always sort before positive user IDs. This creates a natural lock ordering: system wallets → user wallets.

## Testing

Comprehensive testing documentation including unit tests, integration tests, concurrency tests, and load testing is available in [TESTING.md](TESTING.md).

**Quick start:**
```bash
# Run all 69 tests
pytest tests/ -v

# Run specific test categories
pytest tests/test_concurrency.py -v
``` 
