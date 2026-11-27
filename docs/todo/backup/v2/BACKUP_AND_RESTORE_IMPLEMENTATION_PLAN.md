# Backup & Restore System: Technical Implementation Plan

This document provides the complete, step-by-step implementation plan for engineering the backup, restoration, scheduling, and disaster recovery subsystem for the online shop.

---

## Phase Breakdown Overview

```
Phase 1: Persistent Storage Layout & Core Backup/Restore Engine
Phase 2: Zero-DB Maintenance Mode & Backend API Control Plane
Phase 3: Autonomous Scheduler & Retention Pruning
Phase 4: Emergency Standalone Python CLI Tool (Disaster Recovery)
Phase 5: Frontend Admin UI (/admin/advanced/backups)
Phase 6: Chaos Engineering & Disaster Recovery Test Suite
```

---

## Phase 1: Persistent Storage Layout & Core Engine

### Goal
Establish the filesystem-first metadata storage engine completely decoupled from MySQL so that database resets cannot wipe or corrupt backup catalog states.

### File Locations & Responsibilities
- Directory: `/app/backups/`
  - `registry.json`: Index of all existing backup archives.
  - `schedule.json`: Scheduler configuration.
  - `backup_state.json`: Active/latest backup progress.
  - `restore_state.json`: Active/latest restore progress.
  - `backup_<id>.tar.gz` and `backup_<id>.meta.json`: Backup archives and sidecars.
  - `safety/`: Directory for pre-restore safety snapshots.

### Implementation Details

#### 1. Backup Registry Module: `app/services/backup_registry.py`
Provides thread-safe atomic reading and writing of `registry.json`, `backup_<id>.meta.json`, and state files using temporary file writing + atomic rename (`os.replace`).

**Core Functions**:
```python
def get_backups_registry() -> List[Dict[str, Any]]:
    """Reads registry.json; if missing or corrupted, scans /app/backups for *.meta.json files and reconstructs it."""

def register_backup(meta: Dict[str, Any]) -> None:
    """Atomically appends new backup metadata to registry.json and writes backup_<id>.meta.json."""

def remove_backup_from_registry(backup_id: str) -> Optional[Path]:
    """Deletes backup archive and sidecar, removes entry from registry.json, and returns deleted archive path."""

def get_active_restore_state() -> Optional[Dict[str, Any]]:
    """Reads restore_state.json directly from disk."""

def update_restore_state(state: Dict[str, Any]) -> None:
    """Atomically writes restore_state.json using os.replace."""
```

#### 2. Backup Executor Engine: `app/services/backup_service.py`
Executes zero-downtime backup generation:
- Subprocess call: `mysqldump --single-transaction --quick --routines --triggers -h {DB_HOST} -u {DB_USER} {DB_NAME} > database.sql`
- Subprocess call: `tar -czf backup_<id>.tar.gz -C {staging_dir} manifest.json database.sql uploads/`
- Computes cryptographic SHA-256 hash.
- Writes sidecar `.meta.json` and updates `registry.json`.

#### 3. Restore Executor Engine: `app/services/restore_service.py`
Implements the **6-Stage Zero-Disaster Restoration Protocol**:
- **Stage 1 (Pre-flight)**: Computes SHA-256 of target archive, inspects tar headers (`tar -tzf`), verifies free disk space >= 2.5x backup size.
- **Stage 2 (Maintenance)**: Creates `flags/maintenance.flag` and sleeps 3 seconds to drain in-flight requests.
- **Stage 3 (Safety Snapshot)**: Runs `mysqldump` of the live database to `backups/safety/safety_current_<id>.sql` and creates an archive copy of `/app/uploads`.
- **Stage 4 (Restore)**: Drops tables and imports `database.sql` into MySQL; unpacks uploads to temporary staging and atomically syncs into `/app/uploads`.
- **Stage 5 (Validation)**: Executes diagnostic checks (`SELECT 1`, verify core tables, verify `admins` count >= 1).
- **Stage 6A (Success)**: Removes `flags/maintenance.flag`, sets `status="completed"`, archives safety snapshot.
- **Stage 6B (Auto-Rollback on Exception)**: Catches any error, sets `stage="rolling_back"`, re-imports `safety_current_<id>.sql`, restores previous uploads, verifies rolled back DB responds, lifts maintenance mode, and records failure diagnostics.

---

## Phase 2: Zero-DB Maintenance Mode & Backend API Control Plane

### Goal
Implement high-performance, database-free maintenance mode interception and REST endpoints for the Admin UI.

### 1. Maintenance Mode Middleware: `app/main.py`
- Added to FastAPI middleware stack.
- Inspects `flags/maintenance.flag`:
  - If present and path is NOT `/health`, `/metrics`, or `/api/v1/restores/*`:
    Returns HTTP 503 JSON with `Retry-After: 300`.
  - If absent: passes request to normal router.

### 2. Pydantic Schemas: `app/schemas/backup.py`
```python
from pydantic import BaseModel, Field
from typing import List, Optional, Dict, Any
from datetime import datetime

class BackupItem(BaseModel):
    backup_id: str
    filename: str
    created_at: datetime
    type: str  # "manual" | "automatic"
    description: Optional[str] = None
    size_bytes: int
    checksum_sha256: str
    app_version: str
    tables_count: int
    includes_uploads: bool

class BackupListResponse(BaseModel):
    items: List[BackupItem]
    total: int
    total_size_bytes: int

class BackupCreateRequest(BaseModel):
    description: Optional[str] = Field(None, max_length=255)
    include_uploads: bool = True

class BackupScheduleConfig(BaseModel):
    enabled: bool
    cron_expression: str = "0 3 * * *"
    retention_count: int = 14
    include_uploads: bool = True
    last_run_at: Optional[datetime] = None
    next_run_at: Optional[datetime] = None

class RestoreCreateRequest(BaseModel):
    backup_id: str

class RestoreStatusResponse(BaseModel):
    restore_id: str
    backup_id: str
    status: str  # "queued" | "running" | "completed" | "failed" | "rolled_back"
    stage: str   # "pre_flight" | "maintenance_mode" | "safety_snapshot" | "restoring_database" | "restoring_files" | "validating" | "completed" | "rolling_back"
    progress: int  # 0 to 100
    started_at: datetime
    completed_at: Optional[datetime] = None
    error_message: Optional[str] = None
```

### 3. API Endpoints: `app/api/endpoints/backups.py`
- `POST /api/v1/backups`: Validates admin JWT, enqueues manual backup. Returns 201 with `backup_id`.
- `GET /api/v1/backups`: Returns list of all available backups read from `registry.json`.
- `GET /api/v1/backups/{id}`: Returns details of a specific backup or active backup job state.
- `DELETE /api/v1/backups/{id}`: Deletes the backup file and updates `registry.json`.
- `GET /api/v1/backups/schedule`: Returns current schedule config from `schedule.json`.
- `PUT /api/v1/backups/schedule`: Updates `schedule.json`.

### 4. API Endpoints: `app/api/endpoints/restores.py`
- `POST /api/v1/restores`: Validates admin JWT, checks no active restore is already running, creates `restore_state.json` with `status="queued"`. Returns 201 with `restore_id`.
- `GET /api/v1/restores/{id}`:
  - **Zero-DB Auth**: Verifies HMAC SHA-256 signature of `access_token` cookie directly using `JWT_SECRET_KEY` without querying MySQL.
  - Reads `backups/restore_state.json`.
  - Returns `RestoreStatusResponse`.

---

## Phase 3: Autonomous Scheduler & Retention Pruning

### Goal
Provide automated periodic backups without external dependencies (no system cron or third-party cron service required).

### Implementation: `app/workers/backup_worker.py`
- Runs as a persistent Python background process.
- Loads configuration from `backups/schedule.json`.
- Uses `APScheduler` or a lightweight asyncio cron loop.
- Wakes up on schedule:
  1. Triggers `backup_service.create_backup(type="automatic")`.
  2. Upon completion, checks retention policy:
     - Scans `registry.json` for backups where `type == "automatic"`.
     - Sorts by creation date descending.
     - If count > `retention_count`, purges the oldest excess backups.
  3. Updates `schedule.json` with `last_run_at`, `last_run_status`, and `next_run_at`.

---

## Phase 4: Emergency Standalone CLI Tool

### Goal
Provide a zero-dependency, Python standard-library command-line tool (`backup_restore_manager.py`) located in the project root that can be executed directly on the server if the web frontend or backend containers are down.

### CLI Commands
```bash
# List all backups in a formatted ANSI table
python backup_restore_manager.py list

# Create a manual backup
python backup_restore_manager.py backup [--no-uploads] [--desc "description"]

# Restore a backup with automatic safety snapshot & rollback
python backup_restore_manager.py restore <backup_id_or_file>

# Manage maintenance mode flag manually
python backup_restore_manager.py maintenance status
python backup_restore_manager.py maintenance enable
python backup_restore_manager.py maintenance disable

# Verify archive integrity without restoring
python backup_restore_manager.py verify <backup_id_or_file>
```

---

## Phase 5: Frontend Admin UI (`online_shop_business_frontend`)

### Goal
Deliver an intuitive, clean interface in the Admin Panel at `/admin/advanced/backups`.

### 1. API Client Service: `src/services/backups.ts`
TypeScript methods:
- `getBackups(): Promise<BackupListResponse>`
- `createBackup(req: BackupCreateRequest): Promise<BackupResponse>`
- `deleteBackup(backupId: string): Promise<void>`
- `getSchedule(): Promise<BackupScheduleConfig>`
- `updateSchedule(cfg: BackupScheduleConfig): Promise<BackupScheduleConfig>`
- `initiateRestore(backupId: string): Promise<RestoreStatusResponse>`
- `pollRestoreStatus(restoreId: string): Promise<RestoreStatusResponse>`

### 2. Page Component: `src/pages/admin/BackupsPage.tsx`
- **Dashboard Metric Cards**:
  - Total Backups Count
  - Total Disk Usage (e.g., `2.4 GB`)
  - Last Backup Time & Status
  - Scheduled Auto-Backup Indicator (e.g., `Daily at 03:00 AM`)
- **Primary Actions**:
  - `[ Create Backup Now ]` (Opens modal with options)
  - `[ Schedule Settings ]` (Opens cron & retention modal)
- **Backups Table**:
  - Columns: Timestamp, Type (Manual/Automatic badge), Archive Size, Tables/Uploads Summary, Actions (Restore, Download, Delete).
- **Restore Confirmation & Live Stepper Modal**:
  - Prominent warning: *"Restoring will replace all current shop data and enter maintenance mode."*
  - Requires the admin to type `"RESTORE"` to enable the submit button.
  - Upon submission, switches to a live animated 6-stage visual progress stepper:
    1. Pre-Flight Check
    2. Maintenance Mode
    3. Safety Snapshot
    4. Database Restoration
    5. Media Restoration
    6. System Verification
  - Polls `/api/v1/restores/{id}` every 1,500ms.
  - Automatically handles completion (showing green banner) or failure (showing red banner with auto-rollback details).

### 3. Navigation Integration:
- In `src/pages/admin/AdvancedOperations.tsx`: Add a card for "Backup & Restaurare".
- In `src/App.tsx`: Register route `<Route path="advanced/backups" element={<BackupsPage />} />`.

---

## Phase 6: Chaos Simulation & Disaster Recovery Test Suite

### Goal
Implement automated tests in `tests/integration/test_backup_disaster_recovery.py` simulating failures to verify that the system is truly foolproof.

### Test Cases

#### Test 1: Low Disk Space Abort
- **Action**: Mock `shutil.disk_usage` returning less free space than `2.5 * backup_size`.
- **Assertion**: Pre-flight verification raises `InsufficientDiskSpaceError`. Zero database changes made. `maintenance.flag` is never created.

#### Test 2: Checksum Corruption / Tampered Archive
- **Action**: Modify 1 byte of the `.tar.gz` archive. Call restore.
- **Assertion**: Fails in Stage 1 with `ChecksumMismatchError`. Aborts before Stage 2.

#### Test 3: Corrupted / Truncated SQL Import with Automated Rollback
- **Action**:
  1. Insert marker order `#99999` and dummy upload image.
  2. Create safety snapshot.
  3. Attempt restore using a malformed `database.sql` containing a syntax error.
- **Assertion**:
  - MySQL import returns non-zero error.
  - Stage 6B triggers automatic rollback.
  - `safety_current_<id>.sql` is re-imported.
  - Marker order `#99999` and dummy image are confirmed intact in MySQL and filesystem.
  - `maintenance.flag` is lifted.
  - `restore_state.json` records `status="rolled_back"`.

#### Test 4: Unclean Worker Process Crash Recovery (SIGKILL Simulation)
- **Action**: Write `restore_state.json` with `status="running"` and leave `maintenance.flag` active to simulate mid-restore process termination. Start worker.
- **Assertion**:
  - Worker's `_recover_on_startup()` detects orphaned job.
  - Evaluates database health.
  - Restores safety snapshot if database is broken.
  - Clears `maintenance.flag`.
  - Reconciles state to `status="failed"`.

#### Test 5: Orphaned Maintenance Flag Self-Healing
- **Action**: Create `flags/maintenance.flag` while `restore_state.json` indicates `completed`. Call API health check.
- **Assertion**: System detects stale flag, automatically deletes it, and resumes normal HTTP 200 responses.

#### Test 6: Zero-DB Auth Verification During Maintenance
- **Action**: Create `flags/maintenance.flag`. Stop MySQL database or point to invalid port. Call `GET /api/v1/restores/{id}` with valid JWT cookie.
- **Assertion**: Returns HTTP 200 with job state without throwing 500 database connection error.

#### Test 7: Admin Account Lockout Protection Guard
- **Action**: Provide a backup containing an empty `admins` table. Run restore.
- **Assertion**: Stage 5 post-restore validation detects zero active admins, aborts completion, and triggers auto-rollback to prevent locking administrators out of the system.

---

## Summary of Documentation Deliverables

1. **Architecture Manual**: `docs/BACKUP_AND_RESTORE_ARCHITECTURE.md` (Already generated).
2. **Implementation Plan**: `docs/BACKUP_AND_RESTORE_IMPLEMENTATION_PLAN.md` (This document).
3. **Artifact Plan**: Updated in the IDE memory artifact for review.
