# Backup & Restore — Architecture

**Status:** Proposed (v4)
**Date:** 2026-12-02
**Applies to:** `online_shop_business_backend` (engine, worker, API) and `online_shop_business_frontend` (admin UI, maintenance page)
**Supersedes:** proposals v1, v2 and v3 in `docs/todo/backup/`
**Based on:** the v3 architecture, kept as written except where a passage carries a tag such as **[A3]**. Each tag names an amendment explained in `README.md`, section 4.
**Companion:** `BACKUP_RESTORE_PHASED_PLAN.md` (implementation phases and disaster-recovery tests)

---

## 1. Goals

An admin can, from the admin panel:

- create a backup manually
- schedule automatic backups
- see all available backups
- delete one or more backups
- restore a backup

Priorities, in order:

1. **A restore never leaves the shop in a bad state.** Every failure ends in one of three places: nothing happened, the shop was automatically put back exactly as it was, or the shop is parked on a maintenance page with recovery resumable. Customers never see a half-restored shop.
2. Restores and backups work the same with or without Docker.
3. Complexity is acceptable where it buys reliability.
4. A backup that exists only on the shop's own disk does not protect against losing that disk. Copies leave the server as part of the core feature. **[A10]**

### In scope

- The MySQL database, as a logical SQL dump.
- The upload directory (`UPLOAD_FOLDER`): every top-level entry except `staging/` and dot-entries. Today that is `products/` and `categories/`; an entry added later is covered without touching the backup code. **[A9]**

### Out of scope

- Docker images, volumes and compose files.
- Secrets and environment (`.env`, JWT secret, VAPID keys).
- Files on the frontend host (logo, payment icons, legal pages).
- `uploads/staging/` (transient upload staging) and Redis (cache only; cleared after a restore, section 6.6).

---

## 2. The core idea: never restore in place

The classic restore drops live data and loads the backup over it. If anything fails halfway, the system is broken, and the only way back is a second risky restore.

This design does not do that. A restore has two parts:

1. **Prepare** (shop fully live): the backup is loaded into a *side copy* — a scratch database and a scratch upload directory — then migrated and verified. This is the long, failure-prone part, and it touches nothing live.
2. **Swap** (shop gated for seconds): the side copy and the live copy trade places by *rename*. The previous live data is kept, intact, under a `_prev` name.

Consequences:

- A failure during prepare means deleting the scratch copy. The shop never noticed.
- A failure during or after the swap is undone by the same renames in reverse. That is exact and takes seconds.
- The API process never shuts down or restarts. The database name does not change, so its connection pool stays valid.

### 2.1 Database swap

All tables are InnoDB. MySQL executes a multi-table `RENAME TABLE` as one atomic statement, and it can move tables between databases on the same server:

```sql
RENAME TABLE
  `shop`.`produse`        TO `shop_bkprev`.`produse`,
  `shop_bkstage`.`produse` TO `shop`.`produse`,
  `shop`.`comenzi`        TO `shop_bkprev`.`comenzi`,
  `shop_bkstage`.`comenzi` TO `shop`.`comenzi`,
  ... -- every table, in one statement
```

Rollback is the mirror statement.

**Verified on 2026-11-15** against `db/schema.sql` (17 tables, 17 foreign keys) on MySQL 8.0.46:

| Check | Result |
|---|---|
| Swap of all tables in one statement | 0.2 s |
| Foreign keys after swap | All point inside their own database (live→live, prev→prev) |
| Statement with one bad table name | Error; no table moved |
| Reverse swap | Restores the original layout, foreign keys intact |

Limits of that check: it ran on 8.0, not the production 8.4, and on the base schema rather than the fully migrated one.

**Repeated on 2026-12-02** with all 22 Alembic migrations applied (24 tables including `alembic_version`, 25 foreign keys, no triggers, no views), again on MySQL 8.0.46, as an application user holding privileges only on the live and helper databases: **[A12]**

| Check | Result |
|---|---|
| Swap of all 24 tables in one statement | 0.4 s |
| Foreign keys after the swap and after the reverse swap | All 25 point inside their own database |
| Statement with one bad table name | Error 1146; no table moved |
| Another session holds a live table inside an open transaction | Error 1205 after `lock_wait_timeout` (3 s); no table moved |
| App user lacks privileges on a helper database | Error 1142; no table moved |
| Connection opened before the swap | The same connection reads the new data afterwards; no reconnect |

What is still unverified is MySQL 8.4 itself. Phase 0 of the plan repeats these checks in CI on 8.4.

Restrictions that the engine checks before every restore:

- No triggers or views in the schema (a cross-database rename refuses tables with triggers).
- The worker's MySQL user has privileges on the three helper databases (section 9.1).

The helper databases have to be separate databases on the same MySQL server. Keeping the side copy inside the live database is not an option: the schema's foreign keys have explicit names, which MySQL requires to be unique per database, so the dump cannot be loaded next to the live tables (checked: error 1826). **[A7]**

### 2.2 Upload swap

The upload directory may be a bind mount, so the directory itself cannot be renamed. Its top-level entries can. Staging and previous copies live *inside* the upload root so they are on the same filesystem:

```
uploads/
├── products/               ← live
├── categories/             ← live
├── staging/                ← untouched by backup and restore
├── .restore-<job>/         ← extracted + verified side copy
│   ├── products/
│   └── categories/
└── .prev-<job>/            ← previous live entries after the swap
```

The swap is two renames per entry (`products → .prev-<job>/products`, `.restore-<job>/products → products`). These are not atomic as a group, which is why every step is journaled (section 6.3). The swap covers every top-level entry in scope: one that exists live but not in the backup is still moved to `.prev-<job>/`, so nothing from the old state stays behind in the restored one. **[A9]**

Dot-directories are excluded from static file serving. Today the mount serves the whole directory, so this is a code change (section 7.4).

---

## 3. Components

One engine, three ways to drive it.

```mermaid
flowchart LR
    subgraph Browser
        ADM[Admin panel]
        CUS[Customer shop]
    end

    subgraph Backend host
        API[FastAPI API<br/>admin endpoints + maintenance gate]
        WRK[Backup worker<br/>python -m app.backup.worker]
        CLI[CLI<br/>python -m app.backup.cli]
        ENG[[Backup engine<br/>app/backup/]]
        BK[(Backups directory<br/>archives, jobs, control, settings)]
        UP[(Upload directory)]
        DB[(MySQL<br/>live + stage + prev)]
        RD[(Redis cache)]
    end

    ADM -->|HTTPS| API
    CUS -->|HTTPS| API
    API -->|enqueue job files, read status| BK
    WRK -->|poll jobs, write progress, gate, journal| BK
    WRK --> ENG
    CLI --> ENG
    ENG --> DB
    ENG --> UP
    ENG --> RD
    ENG --> BK
    API --> DB
    API --> UP
    API --> RD
```

| Component | Responsibility |
|---|---|
| **Engine** (`app/backup/`) | All backup, verify, restore, rollback and recovery logic. A library with no web dependencies. |
| **Worker** | A long-lived process from the same image/codebase. Runs jobs one at a time, runs the schedule, applies retention, runs crash recovery on start. |
| **API** | Stays up throughout. Authenticates admins, enqueues jobs, reports progress, and enforces the maintenance gate towards customers. Does no backup work itself. |
| **CLI** | Same engine, for when the API cannot start. Disaster recovery must not depend on the thing being recovered. |
| **Admin UI** | A "Backup-uri" card under *Operațiuni avansate*. |
| **Maintenance page** | Customer-facing page shown while the gate is closed. |

### Why a separate worker and not the API process

- The API runs one uvicorn worker with 1 CPU and 1 GB. Dumping, compressing and hashing would compete with customers.
- A job survives an API redeploy or crash.
- The schedule needs exactly one long-lived loop, independent of how many API workers exist.

### Why not a separate service with its own UI

- It would need its own authentication, its own deployment and its own way to tell customers about maintenance.
- The API has to stay up anyway, so it remains the single place that talks to browsers.

### Why state lives in files and not in the database

- The database is the thing being replaced. Job progress stored in it would vanish mid-restore.
- A backup list stored in the database would roll back with a restore: restoring an old backup would make newer backups disappear.
- Redis holds only cache entries that are deleted and rebuilt freely, so it is no place for state that has to survive.

---

## 4. Backups directory

`BACKUP_DIR` is shared by the API and the worker (a bind mount in Docker, a plain directory otherwise).

```
backups/
├── archives/
│   └── 20261115T183000Z-manual-a1b2/     ← one directory per backup
│       ├── manifest.json                 ← written last; no manifest = not a backup
│       ├── database.sql.gz
│       └── uploads.tar
├── tmp/
│   └── <backup_id>.partial/              ← in-progress backup, removed on crash
├── jobs/
│   ├── queue/<job_id>.json               ← written by API or scheduler
│   ├── current.json                      ← progress of the running job
│   └── history/<job_id>.json             ← finished jobs (bounded)
├── control/
│   ├── worker.lock                       ← flock held by the worker process
│   ├── worker-heartbeat.json
│   ├── backup-active.json                ← present while a backup runs
│   ├── gate.json                         ← maintenance gate
│   ├── api-ack.json                      ← API's drain acknowledgement
│   ├── api-instances/<instance>.json     ← one heartbeat file per API process [A11]
│   ├── restore-journal.json              ← write-ahead journal of a restore
│   └── audit.log                         ← append-only record of every action [A7]
└── settings.json                         ← schedule and retention
```

Rules for every file in this tree:

- **Atomic writes:** write to a temp file, `fsync`, rename over the target, `fsync` the directory. A reader never sees a half-written file.
- **Locking:** the worker holds an OS `flock` on `worker.lock`. The kernel releases it when the process dies, so there are no stale locks and no PID checks.
- **IDs:** backup and job IDs match a strict pattern (`^[0-9A-Za-z-]{8,64}$`); nothing from a request is ever used as a path without that check.

### 4.1 Manifest

```json
{
  "format_version": 1,
  "backup_id": "20261115T183000Z-manual-a1b2",
  "type": "manual",
  "label": "before price update",
  "created_at": "2026-11-15T18:30:00Z",
  "app_version": "6.4.0",
  "alembic_revision": "021",
  "mysql_version": "8.4.3",
  "dump_tool": { "name": "mysqldump", "flavor": "mysql", "version": "8.4.3" },
  "database": { "file": "database.sql.gz", "sha256": "…", "bytes": 1834221, "tables": 24 },
  "uploads":  { "file": "uploads.tar", "sha256": "…", "bytes": 734003200, "files": 4120, "entries": ["categories", "products"] },
  "verification": { "level": "drill", "at": "2026-11-15T18:34:10Z", "ok": true },
  "offsite": { "at": "2026-11-15T18:36:02Z", "ok": true, "file": "20261115T183000Z-manual-a1b2.tar.age", "sha256": "…", "encrypted": true },
  "pinned": false
}
```

`type` is one of `manual`, `scheduled`, `pre-restore`, `imported`.

`dump_tool` records which client wrote the dump, `uploads.entries` which top-level upload entries the archive holds, and `offsite` the result of the latest run of the off-site hook, when one is configured (section 5.4). **[A8] [A9] [A10]**

---

## 5. Backup

Backups run online. The shop is not put into maintenance.

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant API
    participant FS as Backups directory
    participant W as Worker
    participant DB as MySQL
    participant UP as Upload directory

    Admin->>API: POST /admin/backups
    API->>FS: write jobs/queue/job.json
    API-->>Admin: 202 Accepted with job id
    W->>FS: pick up job, write jobs/current.json
    W->>W: preflight checks disk space, tools, privileges
    W->>FS: create control/backup-active.json
    Note over API,UP: While backup-active exists the API moves deleted image folders to uploads/.trash instead of removing them
    W->>DB: mysqldump --single-transaction
    DB-->>W: consistent snapshot stream
    W->>FS: tmp/id.partial/database.sql.gz
    W->>UP: read products and categories
    W->>FS: tmp/id.partial/uploads.tar
    W->>FS: write manifest.json with checksums, fsync
    W->>FS: rename tmp/id.partial to archives/id
    W->>FS: remove control/backup-active.json
    W->>UP: empty uploads/.trash
    W->>FS: move job to jobs/history as succeeded
    loop every 2 seconds
        Admin->>API: GET /admin/backups/jobs/current
        API->>FS: read jobs/current.json
        API-->>Admin: progress
    end
```

Key points:

- **Database consistency:** `mysqldump --single-transaction` reads one InnoDB snapshot. Flags: `--routines --triggers --no-tablespaces --set-gtid-purged=OFF --hex-blob`, no `CREATE DATABASE`/`USE`, so the dump loads into any database name.
- **Files vs. database consistency:** the dump is taken first, files second. Files added after the dump are harmless extras. Files deleted after the dump would be missing, so physical deletes are deferred while `backup-active.json` exists. This needs every place that deletes upload files to go through one helper: the 19 `shutil.rmtree` call sites and `delete_file()` in `app/core/file_upload.py`. A test fails the build when upload paths are deleted anywhere else, so a call site added later cannot quietly reopen the gap. **[A9]**
- **Dump integrity:** the worker checks the exit code of every process in the pipe and the `-- Dump completed` trailer. A truncated dump is never published.
- **Publish is atomic:** the backup appears in `archives/` only by the final rename. Anything in `tmp/` is garbage after a crash.
- **Memory:** everything is streamed; nothing is held in memory.

### 5.1 Backup lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: worker picks job
    Running --> Published: manifest written and renamed
    Running --> Failed: any error or crash
    Failed --> [*]: partial directory removed
    Published --> Verified: checksum or drill passed
    Published --> Damaged: checksum mismatch or manifest unreadable
    Verified --> Damaged: later checksum mismatch
    Verified --> Deleted: admin or retention
    Published --> Deleted: admin or retention
    Damaged --> Deleted: admin
    Deleted --> [*]
```

### 5.2 Verification

| Level | What it does | When |
|---|---|---|
| **Checksum** | Recomputes SHA-256 of both artifacts against the manifest. | After every backup; before every restore; on demand. |
| **Drill** | Runs the full *prepare* phase of a restore (load into scratch, migrate, verify, extract files) and then discards it. | After scheduled backups (configurable); on demand ("Verifică"). |

A drill is a real restore test that never touches live data. It falls out of the design for free.

### 5.3 Schedule and retention

`settings.json`:

```json
{
  "schedule": { "enabled": true, "times": ["03:30"], "days": ["mon","tue","wed","thu","fri","sat","sun"], "timezone": "Europe/Bucharest" },
  "retention": { "keep_last": 7, "keep_weekly": 4, "keep_pre_restore_days": 14 },
  "verify_after_scheduled": "drill",
  "offsite": { "after_scheduled": true, "alert_if_older_than_hours": 48 }
}
```

```mermaid
flowchart TD
    T([Worker tick every 30 s]) --> D{Schedule enabled<br/>and a run is due?}
    D -- no --> T
    D -- yes --> R{Another job running<br/>or restore journal present?}
    R -- yes --> DEF[Defer to next tick] --> T
    R -- no --> B[Run backup]
    B --> OK{Backup published?}
    OK -- no --> AL[Record failure, alert admins] --> T
    OK -- yes --> V[Verify per settings]
    V --> VOK{Verification passed?}
    VOK -- no --> MD[Mark damaged, alert admins] --> T
    VOK -- yes --> OS[Run off-site hook if configured,<br/>alert admins if it fails]
    OS --> RET[Apply retention]
    RET --> G{Would deletion remove<br/>the newest verified backup,<br/>a pinned backup, or a young<br/>pre-restore backup?}
    G -- yes --> SK[Skip that backup]
    G -- no --> DEL[Delete expired backups]
    SK --> T
    DEL --> T
```

- A run missed because the server was off is caught up once on start, if it is less than 24 h late.
- Retention runs only after a *successful, verified* backup. A failing backup never causes older good backups to be deleted.

### 5.4 Getting copies off the server

**[A10]** A backup kept only next to the database it protects is lost together with it. Keeping copies elsewhere (the 3-2-1 rule) stays the administrator's job; the service makes it easy without taking it over. There are three levels, and each is optional beyond the first.

| Level | What the service does | Who it suits |
|---|---|---|
| 1. Plain directory (always) | Each backup is a directory of ordinary files under `BACKUP_DIR/archives/`. Any sync or backup tool can copy it | Admins who already back up the host with rsync, rclone, restic, Syncthing or a NAS |
| 2. Download (always) | The panel and the CLI hand out one file per backup | Admins who want a copy on their own machine |
| 3. Hook (optional) | After each verified scheduled backup, the worker runs a command the admin configured and records whether it worked | Admins who want "sent" or "failed" in the panel and an alert when it fails |

The setup guide has a ready recipe for level 1.

**Download.** `GET /admin/backups/{id}/download` and `cli export <id>` produce one tar of the backup directory, after password re-entry. Downloads are recorded in the audit log.

**Hook.**

- `BACKUP_OFFSITE_COMMAND` holds the command, for example `rclone copyto {file} remote:shop-backups/{name}`. `{file}` is the path of the single file to send and `{name}` its file name. The file is written to `tmp/`, handed to the command and removed afterwards.
- It is set in the environment only. A command editable from the admin panel would let anyone holding an admin session run programs on the server. `settings.json` only says whether to run it after scheduled backups and when to alert.
- Exit code 0 means delivered. The command runs under a timeout and is killed when it exceeds it.
- Time, result, file name and the SHA-256 of the file go into the manifest, so a copy fetched back later can be checked before it is imported.
- On failure the local backup stays valid and retention still runs. Admins are alerted, and alerted again when the newest successful run is older than `alert_if_older_than_hours`.
- An admin can run it for any backup from the panel or with `cli offsite <id>`.

**Encryption (optional).** `BACKUP_ENCRYPT_RECIPIENT` holds an [age](https://github.com/FiloSottile/age) public key. When it is set, every file that leaves through levels 2 and 3 is encrypted to it (`<id>.tar.age`):

- The server only ever holds the public key. The private key stays with the owner and is needed only to read a copy, typically when rebuilding on a new server. `cli import <file> --identity <keyfile>` decrypts with a key file the admin supplies at that moment; it is never stored.
- When it is not set, files leave unencrypted, and admins who want encryption use their tool's own (rclone crypt, restic, an encrypted disk).
- Local archives are never encrypted. They sit on the same disk as the unencrypted database, so encrypting them would add a way for restores to fail without protecting anything.

The asymmetric scheme is v1's idea, applied where data leaves the server.

**When nothing is set up.** Backups work as normal. The panel shows a dismissible notice that copies stay on this server until something copies them elsewhere.

---

## 6. Restore

### 6.1 Happy path

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant API
    participant FS as Backups directory
    participant W as Worker
    participant DB as MySQL
    participant UP as Upload directory
    participant R as Redis

    Admin->>API: POST /admin/backups/id/restore with typed confirmation
    API->>FS: write jobs/queue/job.json
    API-->>Admin: 202 Accepted

    rect rgb(232, 245, 233)
    Note over API,R: PREPARE - shop fully live
    W->>FS: create restore-journal.json in state PREPARING
    W->>W: preflight and checksum verification
    W->>DB: create shop_bkstage and load dump
    W->>DB: alembic upgrade head on shop_bkstage
    W->>DB: verify stage against the live schema, admin present
    W->>UP: extract to .restore-job and verify files
    W->>FS: journal READY
    end

    rect rgb(255, 243, 224)
    Note over API,R: GATE and SWAP - shop on maintenance page
    W->>FS: write gate.json with nonce, journal GATE_CLOSING
    API->>API: reject new requests with 503, wait for in-flight to finish
    API->>FS: write api-ack.json with same nonce
    W->>FS: journal DRAINED
    W->>DB: re-check live alembic head, carry over account and device tables
    W->>FS: journal SWAPPING_DB
    W->>DB: one atomic RENAME TABLE, live to prev and stage to live
    W->>FS: journal SWAPPING_FILES
    W->>UP: rename live entries to .prev-job, staged entries to live
    W->>FS: journal CLEARING_CACHE
    W->>R: delete every cache key
    W->>FS: journal VERIFYING
    W->>API: GET /health/deep
    API-->>W: database, schema and files ok
    W->>FS: journal COMMITTED
    W->>FS: remove gate.json
    end

    rect rgb(227, 242, 253)
    Note over API,R: FINALIZE - shop live on restored data
    W->>FS: archive shop_bkprev and .prev-job as a pre-restore backup
    W->>DB: drop shop_bkprev
    W->>UP: remove .prev-job
    W->>FS: delete journal, job succeeded
    end

    API-->>Admin: restore finished
```

Notes:

- **Typed confirmation:** the admin types the backup ID and re-enters their password.
- **The pre-restore backup** is the previous live state, turned into a normal backup after the fact. "Undo the restore" is simply restoring it. It costs no downtime because the data is already sitting in `_prev`.
- **Accounts and devices:** by default the tables that say who can log in and which devices receive notifications are carried over from the live database into the stage database after the gate closes (section 6.7). Without this, a restore would bring back old admin passwords, log the admin out mid-operation and bring back push subscriptions that were removed since the backup. The option is turned off when restoring onto a different server. **[A4]**
- **Deep health check** goes through the API's own connection pool, so it proves the *running API* works on the restored data: a query per core table, `alembic current == head`, and a sample of image files resolving on disk.

### 6.2 Restore state machine

The journal records one of these states. `COMMITTED` is the point of no return.

```mermaid
stateDiagram-v2
    [*] --> PREPARING
    PREPARING --> READY: stage database and files verified
    PREPARING --> FAILED_CLEAN: any error, scratch discarded

    READY --> GATE_CLOSING: gate written
    GATE_CLOSING --> DRAINED: API acknowledged with nonce
    GATE_CLOSING --> ABORTED: no acknowledgement in time

    DRAINED --> SWAPPING_DB
    DRAINED --> ABORTED: head mismatch or carry-over failed
    SWAPPING_DB --> SWAPPING_FILES: atomic rename done
    SWAPPING_FILES --> CLEARING_CACHE: directory renames done
    CLEARING_CACHE --> VERIFYING: cache keys deleted
    VERIFYING --> COMMITTED: deep health check passed

    SWAPPING_DB --> ROLLING_BACK: error
    SWAPPING_FILES --> ROLLING_BACK: error
    CLEARING_CACHE --> ROLLING_BACK: error
    VERIFYING --> ROLLING_BACK: check failed

    ROLLING_BACK --> ROLLED_BACK: reverse renames done and verified
    ROLLING_BACK --> ROLLBACK_BLOCKED: cannot complete
    ROLLBACK_BLOCKED --> ROLLING_BACK: retry with backoff

    COMMITTED --> FINALIZING: gate opened
    FINALIZING --> DONE: pre-restore backup archived, prev dropped
    FINALIZING --> DONE_WITH_WARNING: archive failed, prev kept for retry

    ABORTED --> [*]: gate opened, nothing changed
    FAILED_CLEAN --> [*]: shop never gated
    ROLLED_BACK --> [*]: gate opened, shop as before
    DONE --> [*]
    DONE_WITH_WARNING --> [*]
```

What the shop looks like in each terminal state:

| Terminal state | Shop data | Gate | Admin sees |
|---|---|---|---|
| `FAILED_CLEAN` | Unchanged | Never closed | "Restore failed during preparation: *reason*" |
| `ABORTED` | Unchanged | Reopened | "Restore aborted before any change: *reason*" |
| `ROLLED_BACK` | Exactly as before | Reopened | "Restore failed and was undone: *reason*" |
| `DONE` | Restored | Open | "Restore complete. Previous state saved as backup *id*" |
| `DONE_WITH_WARNING` | Restored | Open | "Restore complete. Saving the previous state is still pending" |
| `ROLLBACK_BLOCKED` (not terminal) | Unknown until resolved | **Closed** | Alert: "Shop is in maintenance; recovery is retrying" |

`ROLLBACK_BLOCKED` is the honest limit of the design. If MySQL itself is down, nothing can restore service. The shop stays on the maintenance page rather than serving mixed data, admins are alerted, and recovery resumes on its own when the dependency returns.

### 6.3 Journal and crash recovery

Before each step the worker writes the *intent* to `restore-journal.json` (atomic write, fsynced). Every step is idempotent and self-describing:

- **Database:** "did the swap happen?" is answered by looking: `shop_bkprev` contains tables if and only if it did. The rename is atomic, so there is no in-between.
- **Files:** each entry is in exactly one of `products/`, `.prev-<job>/products/`; the recovery code moves whatever is in the wrong place.

On every worker start (and on every CLI invocation) recovery runs first:

```mermaid
flowchart TD
    S([Worker starts]) --> L[Acquire worker.lock]
    L --> T[Remove tmp/*.partial and stale backup-active.json]
    T --> J{restore-journal.json<br/>exists?}
    J -- no --> O{Orphan swap artifacts?<br/>prev database has tables<br/>or .prev directory exists}
    O -- no --> G0[Remove orphan gate.json if any] --> N([Normal operation])
    O -- yes --> NA[Close gate, state NEEDS_ATTENTION,<br/>alert admins, wait for CLI doctor]
    J -- yes --> ST{Journal state}
    ST -- PREPARING or READY --> C1[Drop stage database,<br/>remove .restore directory,<br/>job FAILED_CLEAN] --> N
    ST -- GATE_CLOSING or DRAINED --> C2[Discard scratch,<br/>open gate, job ABORTED] --> N
    ST -- SWAPPING_DB to VERIFYING --> RB[Make sure gate is closed,<br/>then roll back]
    RB --> RB1[Files: move entries back from .prev]
    RB1 --> RB2[Database: if prev has tables,<br/>run reverse RENAME]
    RB2 --> RB3[Run deep health check]
    RB3 --> RBOK{All succeeded?}
    RBOK -- yes --> RBD[Open gate, job ROLLED_BACK] --> N
    RBOK -- no --> BL[ROLLBACK_BLOCKED: keep gate closed,<br/>alert, retry with backoff] --> RB
    ST -- COMMITTED or FINALIZING --> FW[Open gate, resume finalize] --> N
    ST -- ROLLING_BACK or ROLLBACK_BLOCKED --> RB
```

The rule in one line: **before `COMMITTED`, go back; from `COMMITTED` on, go forward.**

A crash loop is bounded: the journal counts attempts per state, and after 5 failed attempts the worker stops retrying, keeps the gate closed if the state is mid-swap, and alerts.

### 6.4 Failure with automatic rollback

```mermaid
sequenceDiagram
    autonumber
    participant W as Worker
    participant FS as Backups directory
    participant DB as MySQL
    participant UP as Upload directory
    participant API
    actor Admin

    Note over W,API: Gate is closed, database and files already swapped
    W->>FS: journal VERIFYING
    W->>API: GET /health/deep
    API-->>W: 500, product query failed
    W->>FS: journal ROLLING_BACK with reason
    W->>UP: move entries back from .prev-job to live
    W->>DB: reverse atomic RENAME TABLE, prev to live
    W->>API: GET /health/deep
    API-->>W: ok
    W->>FS: journal ROLLED_BACK
    W->>FS: remove gate.json
    W->>DB: drop stage and prev helper databases
    W->>UP: remove .restore-job and .prev-job
    W->>FS: delete journal, job failed with reason
    W-)Admin: push notification, restore failed and was undone
```

### 6.5 What prepare verifies

**[A1] [A2] [A5]** Everything that can be checked on the side copy is checked there, while the shop is still live. The stage is accepted only if all of these hold:

| Check | What it rules out |
|---|---|
| Both artifacts match the manifest checksums | A damaged archive |
| The manifest's Alembic revision is known to the running code | A backup from a newer app version, which cannot be migrated down |
| The dump loads without error and ends with its trailer | A truncated or invalid dump |
| `alembic upgrade head` succeeded and the stage revision is head | An older backup going live on a schema the code does not expect |
| The stage has the same tables and columns as the live database | A shape the running API has never worked on |
| No triggers or views | A swap statement MySQL would refuse |
| `admins` has at least one row once carry-over is applied | A restored shop nobody can log in to |

The number of image paths referenced by categories and product images that are missing from the extracted uploads is also counted and shown in the result. It does not fail the restore on its own: a reference that was already broken when the backup was taken must not make that backup unrestorable. The drill shows the count after every scheduled backup, so it is noticed long before a restore.

Three of the checks need care in this codebase.

**The schema reference is the live database, not the ORM models.** "Every model table exists" would reject every backup: the `ListProduct` model maps to `liste_au_produse`, which does not exist once all migrations have run, and the migrated database has `secondary_images`, which no model maps to. The live database at the same Alembic head is the shape the running API works on, so the stage is compared with it: table names, and per table the column names, types and nullability. When there is no usable live database (`--api-down` on a server whose database is gone), the reference is a scratch database built with `alembic upgrade head` from empty in the verify helper database.

**Alembic can only run against the stage.** `migrations/env.py` and its template build the connection URL from `DB_NAME` and overwrite whatever the Alembic configuration says. A URL passed through the configuration is silently ignored and the command runs against the live database (checked: with the configuration naming the stage and `DB_NAME` naming live, `alembic current` reported the live revision). So:

- the engine runs Alembic in a subprocess whose environment sets `DB_NAME` to the stage database and `ALEMBIC_EXPECT_DB` to the same name;
- `env.py` gains a guard: when `ALEMBIC_EXPECT_DB` is set and `SELECT DATABASE()` returns anything else, it exits before running a migration;
- the worker builds its Alembic configuration in code, because `alembic.ini` is generated by `docker-entrypoint.sh`, which the worker container does not run.

**The lockout guard** is v2's idea, adapted. `admins` has no `is_active` column here, so the test is that a row exists. With carry-over on, the live accounts are in the stage and the check passes whenever someone can log in today. With it off, a backup without accounts is refused in prepare. The CLI offers `--provision-default-admin`, which inserts the account from `ADMIN_USERNAME` and `ADMIN_PASSWORD` into the stage: the same account the API creates on a fresh start.

### 6.6 Cache

**[A3]** How the cache works in this codebase:

- Redis holds copies of API responses and resolved image versions, under keys starting with `cache:`. Nothing else is stored in it; rate limiting does not use it.
- Entries have no expiry. When data changes, the API deletes the affected entries, and they are rebuilt on the next request that needs them.
- The shipped compose file starts Redis with `--appendonly yes`, so the cache is also written to disk and survives a Redis restart.
- When Redis is unreachable the API serves everything from MySQL and reconnects on its own later.

After a restore every entry describes the old data, so all of them have to go. The restore does it like this:

- **Before the gate closes**, preflight checks that Redis answers. If it does not, the restore is refused and nothing has changed. An install that runs without Redis sets `BACKUP_NO_REDIS=true`, and the step is skipped.
- **After the file swap** (journal state `CLEARING_CACHE`), the worker deletes every key under `cache:` with `SCAN` and `DEL`. It does not use `FLUSHDB`, so a Redis shared with other applications is left alone. The gate is still closed, so no request can put an old entry back in between.
- **If that fails**, for example because Redis stopped between preflight and this step, the restore rolls back. A rollback needs no cache step: the old entries match the old data again, and anything already deleted is rebuilt on demand.

Stopping Redis instead of deleting keys does not work here. With persistence on, Redis reloads the cache from disk when it starts. And stopping it would mean giving the worker control over the Redis service (the Docker socket, or rights over a systemd unit), which is far more privilege than deleting keys.

**Recommended: run Redis without persistence.** It holds nothing that cannot be rebuilt, so `--save "" --appendonly no` loses nothing. A Redis restart then empties the cache. This also closes a gap that exists today, independent of backups: data changed while the API cannot reach Redis deletes no entries, so stale responses can be served once Redis returns. Phase 0 makes this change to the compose file.

### 6.7 Carry-over tables

**[A4]** A restore replaces shop content. It should not replace the answer to "who can log in right now" or "which devices asked for notifications", because those describe the present and not the moment of the backup. Taking them from an old backup has concrete effects: old admin passwords return, the admin doing the restore is logged out, devices that subscribed after the backup silently stop receiving notifications, and subscriptions that were deactivated or removed since then come back. Admin subscriptions are tied to accounts only through `web_push_subscription.user_id`, with no foreign key, so a stale row can deliver order notifications to a device that should no longer get them.

With `keep_admin_accounts` on (the default, for restores onto the same server), these tables are copied from live into the stage after the gate closes and before the swap:

| Table | Note |
|---|---|
| `admins` | |
| `refresh_tokens` | references `admins` and itself |
| `web_push_subscription` | |
| `notification_log` | references `web_push_subscription` |
| `subscription_topics` | references `web_push_subscription` and `notification_topics`; rows are matched to the restored topics by topic name, and rows whose topic is not in the backup are dropped |

`notification_topics` is shop content and comes from the backup.

The list lives in one place in the code. A unit test walks the schema's foreign keys and fails when a table references, or is referenced by, a carried-over table without being classified as carried over or as content. A table added later cannot end up half in each world unnoticed.

With the option off (restoring onto a different server), everything comes from the backup and the lockout guard of section 6.5 applies.

---

## 7. Maintenance gate

The gate is how the API, not the worker, tells customers what is happening.

### 7.1 When the API considers the gate closed

The API treats the shop as in maintenance when **either** is true:

- `control/gate.json` exists, **or**
- `control/restore-journal.json` exists with a state from `GATE_CLOSING` up to (not including) `COMMITTED`, or a rollback state.

So deleting `gate.json` by hand does not open the shop mid-swap; the journal still says closed, and the worker rewrites the gate file on its next heartbeat.

The check is a cached `stat` (refreshed every 500 ms), not a database query.

### 7.2 Behaviour while closed

- Every request gets `503` with `Retry-After: 15` and body `{"detail": "...", "code": "maintenance"}`.
- Exempt paths, which read only files: `/health`, `/api/v1/system/maintenance`, `/api/v1/admin/backups/jobs/current`.
- The gate middleware sits *inside* the CORS middleware, so the 503 carries CORS headers and the browser can read it.
- The API counts in-flight requests. A request counts until its ASGI call returns, which includes FastAPI background tasks (the list and login endpoints use them). When the count reaches zero it writes `api-ack.json` echoing the gate's nonce.
- The exempt admin path still authenticates. Cookie auth normally reads `refresh_tokens` and `admins`. When that fails because the database is unreachable *and* the gate is closed, a valid, unexpired access-token signature is accepted for this read-only, file-backed path alone. That is the `ROLLBACK_BLOCKED` case, where MySQL may be down and the admin most needs to see the status. The idea is v2's, narrowed to one path and one condition. **[A6]**
- Each API process writes a heartbeat file under `control/api-instances/`. The drain count is per process, so preflight refuses a restore when it sees more than one live API process. Today the API runs `uvicorn --workers 1`; this turns that assumption into a check. **[A11]**

The nonce matters: an acknowledgement proves the running API sees *this* gate in *this* directory. If the API's backups mount is missing or wrong, no acknowledgement arrives and the restore aborts before changing anything.

### 7.3 Gate lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closing: worker writes gate.json with nonce
    Closing --> Closed: API in-flight count is zero, ack written
    Closing --> Open: drain timeout, restore aborted
    Closed --> Open: worker removes gate after COMMITTED or ROLLED_BACK
    Closed --> Closed: gate.json deleted by hand, journal still says closed
    Closed --> Blocked: rollback cannot complete
    Blocked --> Closed: dependency back, recovery resumes
    Open --> Open: orphan gate.json with no journal removed by worker
```

Stale gate protection, for a `gate.json` with no journal behind it (for example copied from another server):

- The worker removes it on start and on every heartbeat.
- If the worker is not running, the API ignores a gate whose journal is absent and whose worker heartbeat is older than 2 minutes, and logs an error.

### 7.4 Other API changes

- **Startup:** `docker-entrypoint.sh` waits while a journal is in a mid-swap state before running `alembic upgrade head`, so an API restart cannot migrate a database that is being swapped.
- **Deploy during restore:** just before the swap, the worker re-checks that the live database's Alembic revision equals the stage's. If a deploy migrated the live database during prepare, the restore aborts with nothing changed.
- **Static files:** the uploads mount in `app/api/endpoints/system_config.py` is hard-coded to `/app/uploads` and serves everything in it, while uploads are written to `UPLOAD_FOLDER`. The mount changes to the configured upload directory, so that an install without Docker serves the directory the engine backs up, and it stops serving dot-entries. **[A9]**
- **`migrations/env.py`** and its template get the `ALEMBIC_EXPECT_DB` guard (section 6.5). **[A2]**

### 7.5 Customer experience

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant FE as Frontend
    participant API

    Customer->>FE: adds product to cart
    FE->>API: GET /api/v1/liste/current
    API-->>FE: 503 with code maintenance and Retry-After
    FE->>FE: show maintenance page, keep cart in local storage
    loop every 5 seconds
        FE->>API: GET /api/v1/system/maintenance
        API-->>FE: maintenance true
    end
    FE->>API: GET /api/v1/system/maintenance
    API-->>FE: maintenance false
    FE->>FE: clear query cache, reload data
    FE-->>Customer: shop is back, cart intact
```

Today a 5xx shows the generic "Something went wrong". The Axios interceptor in `src/services/api.ts` gains a branch for `503` + `code: "maintenance"` that sets a global store flag.

---

## 8. Interfaces

### 8.1 API endpoints

All under `/api/v1`, admin-only via the existing cookie auth, except where noted.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/admin/backups` | List backups (read from manifests) |
| `POST` | `/admin/backups` | Start a manual backup `{label?}` → `202` |
| `DELETE` | `/admin/backups` | Delete several `{ids: []}` |
| `DELETE` | `/admin/backups/{id}` | Delete one |
| `PATCH` | `/admin/backups/{id}` | Set `label` or `pinned` |
| `POST` | `/admin/backups/{id}/verify` | Start a checksum or drill verification |
| `POST` | `/admin/backups/{id}/restore` | Start a restore `{confirm, password, keep_admin_accounts}` |
| `POST` | `/admin/backups/{id}/offsite` | Run the off-site hook for this backup now **[A10]** |
| `GET` | `/admin/backups/{id}/download` | Stream the backup as one file, encrypted when configured **[A10]** |
| `POST` | `/admin/backups/import` | Upload an archive (later phase) |
| `GET` / `PUT` | `/admin/backups/settings` | Schedule and retention |
| `GET` | `/admin/backups/jobs/current` | Progress of the running job; gate-exempt |
| `GET` | `/admin/backups/jobs` | Job history |
| `POST` | `/admin/backups/jobs/{id}/cancel` | Cancel; allowed only before the gate closes |
| `GET` | `/admin/backups/worker` | Worker heartbeat and preflight status |
| `GET` | `/admin/backups/audit` | Read the audit log, newest first **[A7]** |
| `GET` | `/system/maintenance` | **Public.** `{maintenance, retry_after}`; gate-exempt |
| `GET` | `/health/deep` | Internal; used by the worker |

Conflicts return `409` (a job is already running, or the backup is in use). A backup that is the source of a running restore cannot be deleted.

### 8.2 CLI

```
python -m app.backup.cli list
python -m app.backup.cli create [--label TEXT]
python -m app.backup.cli verify <id> [--drill]
python -m app.backup.cli restore <id> [--api-down] [--no-keep-admins] [--provision-default-admin]
python -m app.backup.cli status
python -m app.backup.cli doctor        # inspect and resolve NEEDS_ATTENTION
python -m app.backup.cli preflight
python -m app.backup.cli setup-db      # create the backup MySQL user and its grants [A7]
python -m app.backup.cli export <id> [--out PATH]     # one file, encrypted when configured
python -m app.backup.cli offsite <id>                 # run the off-site hook now
python -m app.backup.cli import <file> [--identity KEYFILE]  # register a copy fetched from elsewhere
python -m app.backup.cli gate close|open
```

`--api-down` skips the drain acknowledgement and the HTTP health check (the engine runs the same checks directly). It is the path for "the API will not start".

### 8.3 Admin UI

Under `/admin/advanced/backups`:

- **List:** date, type, label, size, verification badge, pin; multi-select delete.
- **Create:** button with optional label; live progress.
- **Schedule:** times, days, retention, verify-after-backup.
- **Copies:** a download action per backup; when a hook is configured, per backup whether it ran, failed or never ran, and a "send now" action; a dismissible notice when neither has happened for a while. **[A10]**
- **Audit log:** read-only list of every action, filterable by type. **[A7]**
- **Restore:** dialog showing backup date, app version, how many orders were created since that backup, the keep-admin-accounts option, typed confirmation and password.
- **Progress:** phase stepper (Prepare → Gate → Swap → Verify → Finalize) polling `jobs/current`.
- **Worker offline banner** when the heartbeat is stale.

---

## 9. Deployment

### 9.1 Database access

**[A7]** A restore loads the backup into a scratch database next to the live one, swaps the two by rename and keeps the old tables in a second one until the restore is final. A third is used for restore rehearsals. The worker creates and drops these three itself:

| Database | Holds | Exists |
|---|---|---|
| `<DB_NAME>_bkstage` | The backup, loaded and migrated while the shop is live | From the start of a restore until the swap empties it |
| `<DB_NAME>_bkprev` | The old live tables after the swap, so undo is a rename back | Until the restore is finalized |
| `<DB_NAME>_bkverify` | A rehearsal copy of a backup | For the length of a drill |

The names can be changed with `BACKUP_STAGE_DB`, `BACKUP_PREV_DB` and `BACKUP_VERIFY_DB`.

**Why a one-time step is needed.** The API connects as an ordinary MySQL user with rights on the live database only. In the shipped compose file that is `MYSQL_USER`, which MySQL grants rights on `MYSQL_DATABASE` alone. Such a user cannot create a second database. Someone with MySQL administrator rights therefore grants them once per install. This is the same for Docker and non-Docker installs; what matters is having an administrator account on MySQL.

**A separate user for the worker.** The worker connects as its own MySQL user, `BACKUP_DB_USER`. The API, which faces the internet, keeps exactly the rights it has today. Only the worker can touch the helper databases.

| On | Privileges | Why |
|---|---|---|
| `<DB_NAME>.*` | `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES, LOCK TABLES, SHOW VIEW, TRIGGER` | Dump the live database, carry over the account tables, rename tables in and out |
| each helper database `.*` | `SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES, LOCK TABLES, CREATE TEMPORARY TABLES` | Load a dump, run migrations, rename, drop the database afterwards |
| anything else | nothing | No global privileges, no `GRANT OPTION`, no `CREATE USER`, no `FILE`, no `PROCESS`, no other databases |

All grants are database-level. Table-level grants would not follow a table when it is renamed into another database. The swap test on 8.0.46 ran with `ALL PRIVILEGES` on these databases; phase 0 confirms the narrower list above is enough.

**`cli setup-db`** does the one-time step:

1. It asks for a MySQL administrator login. The password is used for this run only and is never stored or logged.
2. It prints the exact SQL it is about to run and asks for confirmation.
3. It creates `BACKUP_DB_USER` with `BACKUP_DB_PASSWORD` if the user does not exist, and grants the privileges above.
4. It tests the result as the new user: create, rename and drop a table across the helper databases, without touching live tables.
5. It reports anything that differs from the expected grants, including privileges the user has beyond them.

It is safe to run again. `--print-sql` prints the statements without running anything, for admins who would rather run them by hand.

**Audit.**

- `control/audit.log` gets one line per action: backups created, verified, deleted, downloaded, restored or sent off-site; settings changed; `setup-db` runs. Each line records who, from which IP, when, what, and the result. The file is append-only, rotated by size, and never touched by retention. Admins read it in the panel.
- Each job's log records every database-level statement the worker issues (`CREATE DATABASE`, `DROP DATABASE`, `RENAME TABLE`).
- Because the worker has its own MySQL user, MySQL's own logs and `SHOW PROCESSLIST` attribute its activity to that user. MySQL Community has no audit plugin. Servers that have one (MySQL Enterprise, Percona Server, MariaDB) can filter on that user.

**When the grants are missing**, preflight says what is missing and prints the command that fixes it. Backups keep running; restore and drills are unavailable until it is fixed. There is deliberately no in-place fallback: it would bring back exactly the failure mode this design exists to remove.

### 9.2 Tools

The image currently installs Debian's `default-mysql-client`, which is the MariaDB client. Its dump output and authentication plugins differ from MySQL's. The image should install the MySQL 8.4 client, and `preflight` checks `mysqldump --version`.

**[A8]** Two things make this more than a one-line change:

- The MySQL 8.4 client is not in Debian's stable repositories. It comes from the MySQL APT repository, which has lagged behind a new Debian release before ([MySQL bug 118906](https://bugs.mysql.com/bug.php?id=118906)). Phase 0 confirms it carries 8.4 client packages for the base image's Debian release, and otherwise pins the base image to a release it does carry.
- `docker-entrypoint.sh` seeds test data with `mysql --ssl-verify-server-cert=OFF`. The MySQL client rejects that option (checked on 8.0.46: `unknown variable`), and the line ends in `|| true`, so seeding in the test environment would stop without any error.

The manifest records the tool that wrote each dump (`dump_tool`), and the engine loads a dump only with a client of the same flavour.

### 9.3 Docker

```yaml
  backup-worker:
    image: <same image as api>
    entrypoint: ["python", "-m", "app.backup.worker"]
    restart: unless-stopped
    environment: [DB_HOST, DB_PORT, DB_NAME, BACKUP_DB_USER, BACKUP_DB_PASSWORD, REDIS_*, VAPID_*, UPLOAD_FOLDER, BACKUP_DIR=/app/backups, BACKUP_API_URL=http://api:8000]
    volumes:
      - ./uploads:/app/uploads
      - ./backups:/app/backups
    depends_on: { db: { condition: service_healthy } }
    networks: [backend, egress]
```

The `api` service gains `./backups:/app/backups` and `BACKUP_DIR`.

**[A13]** The `backend` network is declared `internal: true`, so a container attached only to it has no route out of the host. The worker sends out web push alerts to admins, and runs the off-site hook when one is configured. It therefore joins a second, ordinary bridge network (`egress`) and publishes no ports. It also needs the VAPID keys for the push alerts and the API's internal address for the deep health check, and, when used, `BACKUP_OFFSITE_COMMAND`, `BACKUP_ENCRYPT_RECIPIENT` and whatever credentials the command reads (for example an rclone configuration mounted read-only).

The worker does not run `docker-entrypoint.sh`, so no `alembic.ini` is generated in its container. The engine builds its Alembic configuration in code (section 6.5).

### 9.4 Without Docker

A second systemd unit running `python -m app.backup.worker` with the same environment file as the API plus the `BACKUP_*` settings. `BACKUP_DIR` and `UPLOAD_FOLDER` are ordinary directories. The worker uses the host's network, so the network change of section 9.3 does not apply.

### 9.5 Preflight

Run on worker start, before every job, and by `cli preflight`:

- `mysqldump` and `mysql` present, MySQL client, compatible version
- the worker's MySQL user has the grants of section 9.1, and no more
- Redis answers, unless `BACKUP_NO_REDIS=true` (restore only)
- no triggers or views in the live schema
- `BACKUP_DIR`: writable, supports `flock`, atomic rename and `fsync` (self-test)
- upload root writable; a test rename inside it succeeds
- the upload directory the engine sees is the one the API writes to and serves
- exactly one live API process (restore only)
- `age` present when `BACKUP_ENCRYPT_RECIPIENT` is set
- free disk space: backups need ~1.2× (dump + uploads); restores need ~1× uploads on the upload filesystem and ~2× database size in MySQL's data directory

---

## 10. Security

- Archives contain password hashes and customer personal data. `BACKUP_DIR` is mode `0700`, owned by the app user, and never served statically.
- Restore and download require password re-entry in addition to the session.
- Backup IDs are validated against a strict pattern before touching the filesystem.
- Archive extraction rejects absolute paths, `..`, symlinks, hard links and device nodes, and enforces a size ceiling.
- Start-job endpoints are rate limited with the existing `slowapi` limiter.
- Every action is recorded in the audit log: who, from which IP, when, what, and the result (section 9.1). **[A7]**
- The worker connects to MySQL as its own user with database-level grants only; the API's rights do not change. **[A7]**
- The off-site command and the encryption key come from the environment only. No API call and no file in `BACKUP_DIR` can change what gets executed. **[A10]**
- When encryption is configured, files that leave the server are encrypted to a public key. The private key is never stored on the server.
- The signature-only authentication of section 7.2 applies to one read-only path, and only while the gate is closed and the database is unreachable. **[A6]**

---

## 11. Observability and alerts

- **Prometheus** (existing `/metrics`): `backup_last_success_timestamp`, `backup_last_duration_seconds`, `backup_last_size_bytes`, `backup_worker_heartbeat_timestamp`, `backup_offsite_last_success_timestamp`, `restore_state`, `maintenance_gate_closed`.
- **Web push to admins** (existing push infrastructure) on: backup failed, verification failed, off-site hook failed or overdue, restore finished, restore rolled back, rollback blocked, worker needs attention.
- At restore start the worker copies the admin push endpoints into the journal, so it can still alert when the database is unreachable.
- Structured logs with the job ID on every line.

---

## 12. Known limits

- **Backups on the same disk** do not survive a disk failure. Copying them elsewhere is the administrator's job; section 5.4 lists what the service offers to help. **[A10]**
- **Restore needs a one-time MySQL administrator step** (section 9.1). Until it is done, backups work and restore does not. **[A7]**
- **Restore needs Redis to answer**, unless the install runs without Redis (section 6.6). **[A3]**
- **The encryption private key**, when used, is the owner's to keep. Losing it makes encrypted copies unreadable; local backups are unaffected.
- **Data created after the chosen backup** (orders, push subscriptions) is not in the restored state. It is preserved in the pre-restore backup, and the restore dialog says how many orders are affected.
- **Rollback cannot outrun a dead dependency.** If MySQL or the upload filesystem is unavailable mid-swap, the shop stays in maintenance until it returns.
- **A human deleting `_prev` data mid-swap** removes the only copy of the previous state. The engine detects this and parks in `NEEDS_ATTENTION`; it cannot recreate the data.
- **Secrets are not in the backup.** Restoring onto a new server with different VAPID keys invalidates existing push subscriptions.
