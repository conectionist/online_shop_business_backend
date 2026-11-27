# Backup & Restore System: Architectural Specification & Disaster Recovery Manual

## 1. Executive Summary & Core Principles

This document specifies the complete architecture of the backup, scheduling, restoration, and disaster recovery subsystem for the online shop business platform.

The system is engineered around a single non-negotiable requirement:
**A restoration must NEVER leave the service in an inconsistent, corrupt, or unusable state.**

### 1.1 The Golden Invariants
1. **The Target Database Is Payload, Not State Store**:
   The application database (MySQL) must never be used to store backup manifests, active job states, or backup schedules. If a database is restored from a 3-week-old backup, storing metadata in MySQL causes an immediate split-brain: records of recent backups, active restore jobs, and current schedule settings are wiped out. All backup manifests, restore job states, and schedules reside in a **persistent, decoupled filesystem registry** (`/app/backups/`).
2. **Zero-DB Maintenance Mode**:
   Maintenance mode cannot depend on the database being online. During a database restore, tables are dropped and rebuilt. Shopper traffic is intercepted at the HTTP gateway/middleware level via a file flag (`flags/maintenance.flag`), immediately returning a polite `503 Service Unavailable` with zero database connections attempted.
3. **Cryptographic Control Plane During Downtime**:
   While the database is being restored, the Admin Panel must continue receiving live progress updates (`GET /api/v1/restores/{id}`). The API authenticates the admin via cryptographic verification of the self-contained JWT cookie (HMAC SHA-256) without querying MySQL, and reads the job status directly from the on-disk state file (`backups/restore_state.json`).
4. **Mandatory Pre-Restore Safety Snapshot & Automated Rollback**:
   Before a single table is dropped or a single media file is modified, the system takes an automated snapshot of the *current* database and creates a snapshot of the *current* uploads folder. If any failure occurs at any stage of the restore, the system **automatically rolls back** to this safety snapshot.
5. **Zero Platform/Container Lock-in**:
   The system relies exclusively on standard portable tooling (`mysqldump`, `mysql`, `tar`, `gzip`, Python standard library). It does not depend on Docker volumes, container restart commands, or VM-level hypervisor snapshots, allowing identical operation in Docker Compose, bare-metal VPS, systemd, or Kubernetes.

---

## 2. High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    ADMIN PANEL (REACT)                                  │
│       - Manual Backup Trigger    - Schedule Config (Cron/Retention)                    │
│       - Backup Catalog & Sizes   - Restore with Multi-Stage Live Stepper                │
└────────────────────────────────────────────┬────────────────────────────────────────────┘
                                             │ HTTP REST (Cookie Auth)
                                             ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                   FASTAPI BACKEND API                                   │
│                                                                                         │
│  ┌───────────────────────────────┐          ┌────────────────────────────────────────┐  │
│  │   Maintenance Middleware      │          │         API Endpoints (/api/v1)        │  │
│  │  - Checks `maintenance.flag`  │          │  - POST/GET/DELETE /backups            │  │
│  │  - Returns 503 for shoppers   │          │  - GET/PUT /backups/schedule           │  │
│  │  - Whitelists health & restore│          │  - POST/GET /restores                  │  │
│  └───────────────┬───────────────┘          └───────────────────┬────────────────────┘  │
└──────────────────┼──────────────────────────────────────────────┼───────────────────────┘
                   │                                              │ Reads/Writes
                   │                                              ▼
                   │                                 ┌─────────────────────────────────┐
                   │                                 │   Persistent Backups Storage    │
                   │                                 │          (/app/backups)         │
                   │                                 │  - `registry.json` (Catalog)    │
                   │                                 │  - `schedule.json` (Cron/Policy)│
                   │                                 │  - `restore_state.json` (Active)│
                   │                                 │  - `backup_<id>.meta.json`      │
                   │                                 │  - `backup_<id>.tar.gz`         │
                   │                                 │  - `safety_current_<id>.sql`    │
                   │                                 └────────────────┬────────────────┘
                   │                                                  │
                   ▼                                                  ▼
┌──────────────────────────────────────┐          ┌───────────────────────────────────┐
│       flags/maintenance.flag         │          │   Decoupled Execution Workers     │
│  - Present: Shoppers get 503         │          │  - Backup Worker & Scheduler      │
│  - Absent: Normal shop operation     │          │  - Restore Worker (6-Stage Engine)│
└──────────────────────────────────────┘          └─────────────────┬─────────────────┘
                                                                    │
                                   ┌────────────────────────────────┴──────────────────┐
                                   │ Raw I/O Execution                                 │
                                   ▼                                                   ▼
┌───────────────────────────────────────────────────────┐ ┌────────────────────────────────────────┐
│                   MySQL 8.4 DATABASE                  │ │      UPLOADS STORAGE (/app/uploads)      │
│  - Backup: mysqldump --single-transaction --quick     │ │  - Backup: tar -czf                      │
│  - Restore: mysql < database.sql                      │ │  - Restore: atomic staging swap (rsync)  │
└───────────────────────────────────────────────────────┘ └────────────────────────────────────────┘
```

---

## 3. The Decoupled Metadata & Storage Engine

To prevent state wipeout upon restoring past database states, the entire backup management catalog is file-based and self-describing.

### 3.1 Directory Structure (`/app/backups/`)
```
/app/backups/
├── registry.json                    # Central catalog index of all backups
├── schedule.json                    # Autonomous scheduler configuration
├── restore_state.json               # Active or most recent restore job state
├── backup_state.json                # Active or most recent backup job state
│
├── backup_c3ad3ac7.tar.gz           # Encapsulated backup payload
├── backup_c3ad3ac7.meta.json        # Sidecar metadata manifest
│
├── backup_d268ffb8.tar.gz
├── backup_d268ffb8.meta.json
│
└── safety/                          # Temporary safety snapshots
    ├── safety_current_4a7c1e82.sql
    └── uploads_safety_4a7c1e82.tar.gz
```

### 3.2 Backup Archive Anatomy (`backup_<id>.tar.gz`)
Each backup `.tar.gz` archive is completely standalone:
```
backup_c3ad3ac7.tar.gz
├── manifest.json                    # Embedded copy of metadata + checksums
├── database.sql                     # Full mysqldump export with schema & data
└── uploads/                         # Recursive mirror of /app/uploads
    ├── products/
    ├── categories/
    └── business/
```

### 3.3 The Sidecar Metadata Schema (`backup_<id>.meta.json`)
```json
{
  "backup_id": "c3ad3ac7-5443-4115-bbb6-706400bb5b07",
  "filename": "backup_c3ad3ac7-5443-4115-bbb6-706400bb5b07.tar.gz",
  "created_at": "2026-11-15T18:00:00Z",
  "type": "manual",
  "description": "Pre-update manual snapshot",
  "size_bytes": 570251008,
  "checksum_sha256": "8f4e2...a19c",
  "app_version": "6.4.0",
  "database": {
    "db_name": "online_shop",
    "tables_count": 23,
    "total_rows": 14250,
    "sql_file_size": 24510000
  },
  "uploads": {
    "files_count": 1840,
    "directory_size_bytes": 545741008
  },
  "created_by": {
    "admin_id": 1,
    "username": "admin"
  }
}
```

### 3.4 Persistent Schedule Configuration (`schedule.json`)
```json
{
  "enabled": true,
  "cron_expression": "0 3 * * *",
  "human_readable": "Daily at 03:00 AM",
  "retention_count": 14,
  "include_uploads": true,
  "last_run_at": "2026-11-15T03:00:00Z",
  "last_run_status": "success",
  "next_run_at": "2026-11-16T03:00:00Z",
  "updated_at": "2026-11-15T12:00:00Z"
}
```

---

## 4. UML Sequence Diagrams

### 4.1 Sequence 1: Zero-Downtime Backup Creation (Manual or Scheduled)
Backups run with `--single-transaction` using MySQL InnoDB MVCC snapshot isolation. Shoppers can continue viewing products and placing orders without table locks or latency spikes.

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as Admin Panel
    participant API as FastAPI Backend
    participant Worker as Backup Worker / Scheduler
    participant FS as Backups Storage (/app/backups)
    participant MySQL as MySQL Database
    participant Uploads as Filesystem (/app/uploads)

    alt Manual Trigger
        Admin->>UI: Click "Create Backup Now"
        UI->>API: POST /api/v1/backups (include_uploads=true)
        API->>FS: Write backup_state.json (status="queued")
        API-->>UI: 201 Accepted (backup_id)
    else Scheduled Trigger
        Worker->>FS: Cron expression triggers at 03:00 AM
        Worker->>FS: Write backup_state.json (status="queued", type="automatic")
    end

    Worker->>FS: Read backup_state.json -> status="running"
    
    rect rgb(240, 248, 255)
        Note over Worker,MySQL: Step 1: Database Snapshot (Zero-Lock)
        Worker->>FS: Update backup_state.json (stage="db_dump", progress=15%)
        Worker->>MySQL: mysqldump --single-transaction --quick --routines
        MySQL-->>Worker: Stream SQL data
        Worker->>FS: Write database.sql to staging folder
    end

    rect rgb(240, 255, 240)
        Note over Worker,Uploads: Step 2: Uploads Archival
        Worker->>FS: Update backup_state.json (stage="archiving_files", progress=60%)
        Worker->>Uploads: Copy /app/uploads into staging directory
        Worker->>FS: Tar & Gzip payload -> backup_<id>.tar.gz
    end

    rect rgb(255, 250, 240)
        Note over Worker,FS: Step 3: Checksum & Registry Registration
        Worker->>Worker: Calculate SHA-256 of backup_<id>.tar.gz
        Worker->>FS: Generate backup_<id>.meta.json sidecar
        Worker->>FS: Update registry.json (add new backup entry)
        Worker->>FS: Update backup_state.json (status="completed", progress=100%)
    end

    rect rgb(255, 240, 245)
        Note over Worker,FS: Step 4: Retention Policy Pruning
        Worker->>FS: Read schedule.json (retention_count=14)
        Worker->>FS: Count existing automatic backups
        opt Count > 14
            Worker->>FS: Delete oldest backup .tar.gz and .meta.json
            Worker->>FS: Update registry.json
        end
    end

    UI->>API: GET /api/v1/backups (polls catalog)
    API->>FS: Read registry.json
    API-->>UI: 200 OK (New backup available)
```

---

### 4.2 Sequence 2: 6-Stage Zero-Disaster Restoration (Success Path)

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as Admin Panel
    participant API as FastAPI Backend
    participant Worker as Restore Worker
    participant MFlag as flags/maintenance.flag
    participant State as backups/restore_state.json
    participant MySQL as MySQL Database
    participant Uploads as /app/uploads

    Admin->>UI: Select Backup & Click "Restore Backup"
    UI->>UI: Show Safety Warning Modal (Requires typing "RESTORE")
    Admin->>UI: Confirms & Submits
    UI->>API: POST /api/v1/restores (backup_id)
    API->>State: Write restore_state.json (status="queued", backup_id)
    API-->>UI: 201 Accepted (restore_id)

    Worker->>State: Pick up restore job -> status="running"

    rect rgb(240, 248, 255)
        Note over Worker: Stage 1: Pre-Flight Integrity Check
        Worker->>State: Update stage="pre_flight", progress=10%
        Worker->>Worker: Verify SHA-256 matches backup_<id>.meta.json
        Worker->>Worker: Test-extract archive to /tmp/staging (verify tar header)
        Worker->>Worker: Check available disk space >= 2.5x backup size
    end

    rect rgb(255, 250, 240)
        Note over Worker,MFlag: Stage 2: Zero-DB Maintenance Mode
        Worker->>State: Update stage="maintenance_mode", progress=25%
        Worker->>MFlag: Touch flags/maintenance.flag
        Note over API: Shopper traffic immediately receives HTTP 503
        Worker->>Worker: Sleep 3s to let in-flight HTTP requests drain
    end

    rect rgb(245, 255, 245)
        Note over Worker,MySQL: Stage 3: Pre-Restore Safety Snapshot
        Worker->>State: Update stage="safety_snapshot", progress=40%
        Worker->>MySQL: Quick mysqldump -> backups/safety/safety_current_<id>.sql
        Worker->>Uploads: Snapshot /app/uploads -> backups/safety/uploads_safety_<id>.tar.gz
    end

    rect rgb(255, 245, 245)
        Note over Worker,MySQL: Stage 4: Atomic Restoration
        Worker->>State: Update stage="restoring_database", progress=65%
        Worker->>MySQL: Stream database.sql into MySQL (Drop & Recreate tables)
        Worker->>State: Update stage="restoring_files", progress=85%
        Worker->>Uploads: Unpack media into /app/uploads_staging
        Worker->>Uploads: Atomic swap /app/uploads_staging -> /app/uploads
    end

    rect rgb(240, 255, 255)
        Note over Worker,MySQL: Stage 5: Post-Restore Diagnostic & Sanity Test
        Worker->>State: Update stage="validating", progress=95%
        Worker->>MySQL: SELECT 1 (Connection verified)
        Worker->>MySQL: Verify core tables: admins, products, orders, categories
        Worker->>MySQL: Verify COUNT(admins) >= 1 (Prevent Admin Lockout)
    end

    rect rgb(245, 255, 250)
        Note over Worker,MFlag: Stage 6: Finalization & System Reopening
        Worker->>MFlag: Remove flags/maintenance.flag (Shop Open)
        Worker->>State: Update restore_state.json (status="completed", progress=100%)
    end

    UI->>API: GET /api/v1/restores/{id} (Polls state file)
    API-->>UI: 200 OK (status="completed")
    UI-->>Admin: Display: "Restoration Completed Successfully!"
```

---

### 4.3 Sequence 3: Disaster Failure & Automated Rollback Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as Admin Panel
    participant Worker as Restore Worker
    participant MFlag as flags/maintenance.flag
    participant State as backups/restore_state.json
    participant MySQL as MySQL Database
    participant Uploads as /app/uploads

    Note over Worker: Restoring MySQL (Stage 4)...
    Worker->>MySQL: mysql < database.sql
    MySQL-->>Worker: ERROR 1064: SQL syntax error / corrupted dump!
    
    rect rgb(255, 230, 230)
        Note over Worker: EXCEPTION DETECTED! INITIATING AUTOMATED ROLLBACK
        Worker->>State: Update stage="rolling_back", progress=70%
        
        Note over Worker,MySQL: Rollback Step 1: Restore Safety Database
        Worker->>MySQL: mysql < backups/safety/safety_current_<id>.sql
        
        Note over Worker,Uploads: Rollback Step 2: Restore Safety Uploads
        Worker->>Uploads: Extract backups/safety/uploads_safety_<id>.tar.gz into /app/uploads
        
        Note over Worker,MySQL: Rollback Step 3: Diagnostic Verification of Reverted State
        Worker->>MySQL: SELECT 1; verify original admin & order records
        
        Note over Worker,MFlag: Rollback Step 4: Lift Maintenance Mode
        Worker->>MFlag: Remove flags/maintenance.flag (Shop Safe & Operational)
        
        Worker->>State: Update restore_state.json (status="rolled_back", error="SQL error on line 312: syntax error. System automatically rolled back to pre-restore state.")
    end

    UI->>Worker: Polls /api/v1/restores/{id}
    Worker-->>UI: status="rolled_back", error="Detailed diagnostics"
    UI-->>Admin: Red Alert Banner: "Restore failed and was safely rolled back. Zero data lost."
```

---

### 4.4 Sequence 4: Standalone Emergency CLI Flow (Off-Line / Disaster Recovery)

When the web server, Docker daemon, or frontend cannot boot, the admin runs the standalone standard-library CLI directly on the server terminal.

```mermaid
sequenceDiagram
    autonumber
    actor SystemAdmin as System Administrator (SSH/Terminal)
    participant CLI as backup_restore_manager.py
    participant FS as Backups Storage (/app/backups)
    participant MySQL as MySQL Database Client
    participant Uploads as Filesystem (/app/uploads)

    SystemAdmin->>CLI: python backup_restore_manager.py list
    CLI->>FS: Reads registry.json & *.meta.json
    CLI-->>SystemAdmin: Displays formatted CLI table of all available backups

    SystemAdmin->>CLI: python backup_restore_manager.py restore backup_c3ad3ac7.tar.gz
    CLI-->>SystemAdmin: Prompt: "WARNING: Destructive restore. Type YES to confirm:"
    SystemAdmin->>CLI: YES

    CLI->>CLI: Stage 1: Pre-flight verify checksum & disk space
    CLI->>FS: Stage 2: Create flags/maintenance.flag
    CLI->>MySQL: Stage 3: mysqldump to safety_current.sql
    CLI->>MySQL: Stage 4: Restore database.sql
    CLI->>Uploads: Stage 4: Unpack & sync uploads
    CLI->>MySQL: Stage 5: Run diagnostic query verification
    CLI->>FS: Stage 6: Remove flags/maintenance.flag
    CLI-->>SystemAdmin: Output: "[SUCCESS] Restore complete and verified."
```

---

## 5. Zero-DB Maintenance Mode & Control Plane Authentication

### 5.1 Maintenance Mode Middleware
The FastAPI middleware intercepts incoming HTTP traffic at the very beginning of the request pipeline:

```python
MAINTENANCE_FLAG_PATH = Path(os.getenv("MAINTENANCE_FLAG_PATH", "/app/flags/maintenance.flag"))

# Whitelisted paths that must function even during full database replacement
WHITELISTED_PATHS = {
    "/health",
    "/api/v1/system/status",
}

@app.middleware("http")
async def maintenance_mode_middleware(request: Request, call_next):
    # Allow whitelisted system health checks
    if request.url.path in WHITELISTED_PATHS:
        return await call_next(request)

    # Allow restore polling endpoints (Admin Panel monitoring)
    if request.url.path.startswith("/api/v1/restores"):
        return await call_next(request)

    # If maintenance flag exists, intercept immediately (Zero DB calls)
    if MAINTENANCE_FLAG_PATH.exists():
        return JSONResponse(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            content={
                "status": "maintenance",
                "message": "The shop is temporarily offline for scheduled system maintenance or restoration. Please try again shortly.",
                "retry_after": 300,
            },
            headers={"Retry-After": "300"},
        )

    return await call_next(request)
```

### 5.2 Cryptographic Admin Authentication (No-DB Fallback)
Normally, admin requests query the `admins` and `sessions` tables in MySQL. But while MySQL is executing a restore, queries will fail.
For `/api/v1/restores/{id}` status polling:
1. The admin presents the `access_token` cookie.
2. The endpoint verifies the token cryptographically using `JWT_SECRET_KEY` and HMAC SHA-256.
3. If the signature is valid, token is not expired, and `payload["type"] == "access"`, the identity is cryptographically proven **without touching MySQL**.
4. The status is read from `/app/backups/restore_state.json`.
5. The Admin UI receives `200 OK` with real-time progress updates throughout the entire database replacement process.

---

## 6. Disaster Recovery Scenarios & Chaos Engineering Tests

The backup and restore system must be subjected to real chaos simulation tests before being certified for production.

### Scenario 1: Disk Space Exhaustion During Restore
- **Threat**: System runs out of disk space while unpacking the restore archive or safety snapshot, resulting in a half-written database or corrupt filesystem.
- **Defense Mechanism**:
  1. Worker checks available disk space on `/app/backups`, `/app/uploads`, and `/tmp`.
  2. Required free space threshold: `2.5 * backup_file_size`.
  3. If available space < threshold, pre-flight verification aborts immediately.
- **Expected Outcome**: Stage 1 fails with `InsufficientDiskSpaceError`. Zero database modifications made. Maintenance mode is never engaged.

### Scenario 2: Corrupted Archive / Cryptographic Tampering
- **Threat**: A backup archive was partially transferred, corrupted by disk bad sectors, or tampered with.
- **Defense Mechanism**:
  1. Worker computes `SHA-256` hash of the `.tar.gz` archive.
  2. Compares hash against the expected value in `.meta.json`.
  3. Performs test decompression of tar headers (`tar -tzf`).
- **Expected Outcome**: Stage 1 detects mismatch. Fails with `ChecksumMismatchError`. Aborts before touching database or filesystem.

### Scenario 3: Malformed / Truncated SQL Dump (The Auto-Rollback Test)
- **Threat**: The `database.sql` inside the backup is truncated or contains invalid foreign keys / syntax errors.
- **Defense Mechanism**:
  1. Stage 3 creates `backups/safety/safety_current_<id>.sql`.
  2. Stage 4 begins importing `database.sql` into MySQL.
  3. MySQL exits with non-zero code upon syntax failure.
  4. Worker catches `SubprocessError` and triggers **Stage 6B (Auto-Rollback)**.
  5. Worker replays `safety_current_<id>.sql` into MySQL and restores uploads snapshot.
  6. Worker verifies restored database responds to `SELECT 1`.
  7. Worker lifts maintenance mode.
- **Expected Outcome**: The shop is fully operational in its pre-restore state. Zero data loss. Admin UI displays exact line number and error message of the failed SQL script.

### Scenario 4: Worker Process Termination (SIGKILL / Server Reboot Mid-Restore)
- **Threat**: Power outage or host kernel OOM killer kills the restore worker while tables are dropped.
- **Defense Mechanism**:
  1. Upon worker boot, `_recover_on_startup()` inspects `restore_state.json`.
  2. If a job is marked `status: "running"`:
     - Worker detects orphaned job from prior crash.
     - Tests database health (`SELECT 1` and checks core table presence).
     - If database is broken, automatically triggers rollback using `safety_current_<id>.sql`.
     - Once database is verified healthy, clears `flags/maintenance.flag`.
- **Expected Outcome**: The system automatically heals upon restart without requiring manual DBA intervention.

### Scenario 5: Orphaned / Missing Maintenance Flag
- **Threat**: A crash left `maintenance.flag` behind, keeping customers locked out, or someone accidentally deleted `maintenance.flag` during a restore.
- **Defense Mechanism**:
  1. The API and Worker health-check loops correlate `maintenance.flag` with `restore_state.json`.
  2. If `maintenance.flag` exists but `restore_state.json` reports `completed` or `rolled_back`, the flag is an orphan and is pruned automatically.
  3. If a restore is actively running and `maintenance.flag` is missing, the restore worker immediately re-asserts the flag.
- **Expected Outcome**: System state reconciles automatically.

### Scenario 6: Database Connection Loss Mid-Restore
- **Threat**: MySQL container or service restarts during dump import.
- **Defense Mechanism**:
  1. Subprocess pipe detects broken pipe or connection refusal.
  2. Worker attempts up to 3 reconnection retries with exponential backoff (1s, 3s, 5s).
  3. If connection cannot be re-established, worker initiates rollback once MySQL recovers.
- **Expected Outcome**: Controlled failure handling with clear diagnostic telemetry.

### Scenario 7: Admin Account Lockout Prevention
- **Threat**: A backup from a development or staging environment with different admin credentials or deleted admin users is restored into production.
- **Defense Mechanism**:
  1. Post-restore Stage 5 runs diagnostic validation: `SELECT COUNT(*) FROM admins WHERE is_active = 1`.
  2. If count == 0:
     - Triggers automated rollback OR emergency provision of the default environment admin (`ADMIN_USERNAME` / `ADMIN_PASSWORD`).
- **Expected Outcome**: Administrator is never locked out of the system after a restore.

---

## 7. Security, Permissions, and Data Protection

1. **Storage Isolation**:
   The `/app/backups` directory has filesystem permissions `0700` (read/write only by the application/worker UID).
2. **Path Traversal Protection**:
   All backup and restore identifiers are validated against strict UUIDv4 regex (`^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`). Filename parameters are never passed directly to shell subshells.
3. **Subprocess Sanitization**:
   All system calls (`mysqldump`, `mysql`, `tar`, `rsync`) execute via argument lists using `subprocess.run(["cmd", "arg1", ...])`, completely avoiding `shell=True` to eliminate shell injection vulnerabilities.
4. **Credential Isolation**:
   Database passwords are passed via standard MySQL client environment variables (`MYSQL_PWD`) or configuration files, preventing password leakage in process listings (`ps aux`).

---

## 8. Summary of Components & Deliverables

| Component | Responsibility | Technology |
| :--- | :--- | :--- |
| **Backups Registry** | Decoupled catalog of all backups, sizes, and sidecar metadata | JSON files on persistent storage (`/app/backups/`) |
| **Maintenance Middleware** | Instant, zero-DB 503 response for shoppers during restore | FastAPI BaseHTTPMiddleware + `flags/maintenance.flag` |
| **Backup Worker & Scheduler** | Non-blocking database dumps, media compression, cron scheduling | Python background daemon (`APScheduler`) + `mysqldump` |
| **Restore Worker** | 6-Stage Zero-Disaster Pipeline + automated rollback engine | Python worker daemon + `mysql` client + `tar` |
| **Admin Panel UI** | User-friendly management, schedule config, restore stepper | React + TypeScript + Lucide icons + Tailwind CSS |
| **Emergency CLI Tool** | Disaster recovery when web UI is unavailable | Standalone Python script (`backup_restore_manager.py`) |
| **Chaos Test Suite** | Automated simulation of 7 disaster scenarios | Pytest integration test suite |
