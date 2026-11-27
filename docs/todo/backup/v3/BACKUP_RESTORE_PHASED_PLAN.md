# Backup & Restore — Phased Implementation Plan

**Status:** Proposed
**Date:** 2026-11-15
**Based on:** `BACKUP_RESTORE_ARCHITECTURE.md` (referred to below as "the architecture")
**Repos:** `online_shop_business_backend` (BE), `online_shop_business_frontend` (FE)

---

## How to read this plan

- Each phase ends in something shippable and has an explicit exit criterion.
- Phases 1–4 deliver backups with no restore risk at all. Restore arrives in phases 5–7, behind a feature flag (`BACKUP_RESTORE_ENABLED=false`) until phase 10 passes.
- Phases 9–11 are the disaster-recovery work: a fault-injection harness, the scenario suite, and a rehearsal on a staging server.
- Sizes are rough: **S** ≈ a day or two, **M** ≈ up to a week, **L** ≈ more than a week.

```mermaid
flowchart LR
    P0[0 Spike and foundations] --> P1[1 Engine core and backup]
    P1 --> P2[2 Worker, jobs, API]
    P2 --> P3[3 Admin UI for backups]
    P2 --> P4[4 Schedule, retention, verify]
    P4 --> P5[5 Restore prepare and drill]
    P2 --> P6[6 Maintenance gate]
    P5 --> P7[7 Swap, journal, rollback]
    P6 --> P7
    P7 --> P8[8 Restore UI, alerts, portability]
    P3 --> P8
    P7 --> P9[9 Fault-injection harness]
    P9 --> P10[10 Disaster scenario suite]
    P8 --> P11[11 Staging rehearsal and rollout]
    P10 --> P11
```

---

## Phase 0 — Spike and foundations (S)

Prove the two assumptions the whole design rests on, and fix the environment.

**Tasks**

- [ ] CI test: on MySQL **8.4**, with **all Alembic migrations applied** and seed data loaded, run the atomic swap (`RENAME TABLE` live→prev, stage→live), assert foreign keys, run the reverse, assert the original state. A local check on 8.0.46 with `db/schema.sql` already passed (see architecture §2.1).
- [ ] CI test: a multi-table rename with one invalid table moves nothing.
- [ ] CI test: a held-open transaction on a live table makes the rename fail on `lock_wait_timeout` instead of hanging.
- [ ] Assert the migrated schema has no triggers and no views; add this as a permanent test so a future migration cannot silently break restore.
- [ ] Replace `default-mysql-client` (MariaDB) with the MySQL 8.4 client in `Dockerfile` and `Dockerfile.test`. Confirm a dump from it loads into 8.4.
- [ ] Add the helper-database grants (architecture §9.1) to the Docker init script and write the one-time command for existing installs.
- [ ] Add `BACKUP_DIR`, `BACKUP_RESTORE_ENABLED` to `app/core/config.py`, `.env.example`, compose files.
- [ ] Move the two old plans in `docs/todo/` to `docs/archive/` and add the two new documents.

**Exit:** CI is green on the swap tests against 8.4; the image ships the MySQL client.

---

## Phase 1 — Engine core and backup creation (M)

**New package `app/backup/`**

| Module | Contents |
|---|---|
| `paths.py` | Directory layout, ID generation and validation |
| `fsutil.py` | Atomic write (temp + fsync + rename + dir fsync), safe tar create/extract, tree hashing |
| `lock.py` | `flock` on `control/worker.lock` |
| `manifest.py` | Pydantic model, read/write, checksum verification |
| `preflight.py` | Tool, privilege, schema, filesystem and disk-space checks |
| `dump.py` | `mysqldump` and `mysql` subprocess wrappers (streaming, exit codes of every pipe stage, trailer check, password via environment, never argv) |
| `backup.py` | `create_backup()` |
| `catalog.py` | List backups from manifests; classify `published`, `verified`, `damaged` |
| `cli.py` | `preflight`, `create`, `list`, `verify` (checksum level) |

**Tasks**

- [ ] Implement the backup flow from architecture §5: partial directory, dump, tar, manifest last, atomic publish.
- [ ] Startup cleanup: remove `tmp/*.partial`.
- [ ] Introduce `app/core/upload_fs.py::remove_upload_dir()` and route all existing `shutil.rmtree` call sites through it (products, categories, product images — about 20 places). While `control/backup-active.json` exists it moves the directory to `uploads/.trash/` instead of deleting.
- [ ] Exclude dot-directories from the uploads static mount.
- [ ] Unit tests for every module; integration test that creates a backup from seeded data and checks the manifest, checksums and that the dump loads into an empty database.

**Exit:** `python -m app.backup.cli create` produces a valid backup on a Docker and a non-Docker setup; killing it midway leaves nothing in `archives/`.

---

## Phase 2 — Worker, job queue and backup API (M)

**Tasks (BE)**

- [ ] `app/backup/jobs.py`: job files (`queue/`, `current.json`, `history/`), one job at a time, cancel flag.
- [ ] `app/backup/worker.py`: main loop, heartbeat, recovery-on-start hook (cleanup only for now), graceful SIGTERM (finish or cleanly fail the current step).
- [ ] Job types: `backup`, `delete`, `verify-checksum`.
- [ ] `app/api/endpoints/backups.py` + `app/schemas/backup.py`: list, create, delete one, delete many, patch (label, pin), jobs current, jobs history, worker status. Admin auth via the existing cookie dependency; `slowapi` limits on create.
- [ ] `409` when a job is already queued or running of the same kind.
- [ ] `backup-worker` service in `docker-compose.yml`, `docker-compose.test.yml`, `docker-compose.debug.yml`; systemd unit example in `docs/`.
- [ ] Integration tests through the API: create → poll → list → delete; worker offline → job stays queued and UI-visible status says so.

**Exit:** a backup can be created, listed and deleted through the API with the worker running as its own process.

---

## Phase 3 — Admin UI for backups (M, FE)

**Tasks**

- [ ] `src/services/backups.ts`, types, query keys.
- [ ] Card "Backup-uri" on `AdvancedOperations.tsx`; route `/admin/advanced/backups`.
- [ ] Backups list: date, type, label, size, verification badge, pin; row selection and bulk delete with confirmation.
- [ ] "Creează backup" with optional label and a live progress panel (poll `jobs/current` every 2 s while a job runs).
- [ ] Worker-offline banner from `/admin/backups/worker`.
- [ ] Vitest coverage in the existing style (`src/pages/admin/__tests__`), MSW handlers for the new endpoints.

**Exit:** an admin can create, see and delete backups from the panel.

---

## Phase 4 — Schedule, retention and checksum verification (M)

**Tasks (BE)**

- [ ] `settings.json` model with validation; `GET`/`PUT /admin/backups/settings`.
- [ ] `app/backup/schedule.py`: due-run computation in the configured timezone, persisted `last_run`, single catch-up for a missed run under 24 h old, deferral while another job or a restore journal exists.
- [ ] `app/backup/retention.py`: keep-last, keep-weekly, pre-restore age; never delete pinned, the newest verified backup, or the source of a running job. Runs only after a successful verified backup.
- [ ] Automatic checksum verification after each backup.
- [ ] Prometheus metrics (architecture §11).
- [ ] Web push to admins on backup failure (reuse `send_to_all_admins`).
- [ ] Tests with a fake clock: DST change, clock jump backwards, missed run, overlapping manual and scheduled runs.

**Tasks (FE)**

- [ ] Schedule and retention form on the backups page; next-run display.

**Exit:** scheduled backups run unattended for a week on staging with retention applied and no manual intervention.

---

## Phase 5 — Restore *prepare* and the verification drill (M)

This phase ships the non-destructive half of restore. It cannot harm live data by construction, and it turns every backup into a tested backup.

**Tasks (BE)**

- [ ] `app/backup/stage.py`:
  - validate manifest and checksums; refuse a backup whose `alembic_revision` is unknown to the current code (backup from a newer app version)
  - drop and recreate the scratch database; load the dump
  - run `alembic upgrade head` against the scratch database (separate URL; never the live one)
  - verify: revision is head, every model table exists, no triggers/views
  - extract uploads into `uploads/.restore-<job>/`, verify against the tar checksum and file count
- [ ] Job type `verify-drill` using the `_bkverify` database, discarding everything at the end.
- [ ] `POST /admin/backups/{id}/verify`; manifest `verification` block updated.
- [ ] `verify_after_scheduled: "drill"` setting honoured by the scheduler.
- [ ] Leftover scratch database or `.restore-*` directory from an earlier crash is removed before use and on worker start.
- [ ] Tests: old-revision backup migrates correctly; corrupted dump, truncated tar, unknown revision and path-traversal tar entries are all rejected with the live database fingerprint unchanged.

**Tasks (FE)**

- [ ] "Verifică" action and badge states (`checksum`, `drill`, `damaged`).

**Exit:** a drill passes on a backup taken two migrations ago; every rejection case leaves live data byte-identical.

---

## Phase 6 — Maintenance gate (M)

Built and tested on its own, with a manual toggle, before restore depends on it.

**Tasks (BE)**

- [ ] `app/core/maintenance.py`: gate state from `gate.json` **or** journal state (architecture §7.1), cached `stat`, in-flight request counter, `api-ack.json` with nonce.
- [ ] Pure ASGI middleware (not `BaseHTTPMiddleware`, so in-flight counting is exact for streaming responses), registered inside CORS so the 503 carries CORS headers. Exempt paths per architecture §7.2.
- [ ] `GET /system/maintenance` (public) and `GET /health/deep`.
- [ ] `docker-entrypoint.sh`: wait while the journal is in a mid-swap state before `alembic upgrade head`.
- [ ] Stale-gate handling (architecture §7.3).
- [ ] CLI: `gate close --reason`, `gate open` for testing and manual maintenance.
- [ ] Tests: 503 shape and headers; ack only after a slow request finishes; exempt paths work without a database; orphan gate cleared; gate file deleted while journal says closed → still closed.

**Tasks (FE)**

- [ ] Axios interceptor branch for `503` + `code: "maintenance"`; `maintenanceStore`.
- [ ] Maintenance page for customers; poll `/system/maintenance` every 5 s; on reopen clear the query cache and reload data. Cart must survive.
- [ ] Admin area shows a non-blocking banner instead of the full page, so the restore progress view stays usable.

**Exit:** `cli gate close` puts the shop on the maintenance page within one second, in-flight requests complete, `cli gate open` brings it back with the cart intact.

---

## Phase 7 — Swap, journal, rollback and recovery (L)

The critical phase. Feature-flagged off in production.

**Tasks (BE)**

- [ ] `app/backup/journal.py`: states, atomic persistence, attempt counters, cached admin push endpoints.
- [ ] `app/backup/swap.py`:
  - build the forward and reverse `RENAME TABLE` statements from `information_schema`; run with a short `lock_wait_timeout`
  - "did the DB swap happen" = `_bkprev` has tables
  - per-entry directory moves, idempotent in both directions
  - Redis cache flush (failure counts as a restore failure → rollback)
- [ ] `app/backup/restore.py`: the full sequence of architecture §6.1, including:
  - drain wait with timeout → `ABORTED`
  - re-check live Alembic head equals stage head → `ABORTED` on mismatch
  - carry-over of `admins` and `refresh_tokens` into stage (option)
  - deep health check via the API, or directly with `--api-down`
- [ ] `app/backup/recovery.py`: the decision procedure of architecture §6.3, run on every worker start and every CLI invocation; bounded retries; `NEEDS_ATTENTION` for orphan artifacts.
- [ ] `app/backup/finalize.py`: turn `_bkprev` + `.prev-<job>` into a `pre-restore` backup, then drop them; resumable; `DONE_WITH_WARNING` when it cannot complete.
- [ ] `POST /admin/backups/{id}/restore` (typed confirmation, password re-check, option flag), cancel allowed only before `GATE_CLOSING`.
- [ ] CLI `restore`, `status`, `doctor`.
- [ ] A **fingerprint** utility used by tests and by `doctor`: `CHECKSUM TABLE` for every table + a hash of the upload tree.
- [ ] Integration tests: happy path (fingerprint equals the backup's), undo via the pre-restore backup (fingerprint equals the original), forced failure at verify → `ROLLED_BACK` with original fingerprint.

**Exit:** restore and undo both pass on staging with realistic data; a forced verify failure rolls back automatically.

---

## Phase 8 — Restore UI, alerts and portability (M)

**Tasks (FE)**

- [ ] Restore dialog: backup details, count of orders created since the backup, keep-admin-accounts option, typed confirmation, password.
- [ ] Progress view with the phase stepper; survives a page reload and a closed browser.
- [ ] Outcome screens for every terminal state in architecture §6.2, in plain language.
- [ ] Job history page.

**Tasks (BE)**

- [ ] Push notifications for all restore outcomes, including `ROLLBACK_BLOCKED` using endpoints cached in the journal.
- [ ] `GET /admin/backups/{id}/download` (streamed, password re-check).
- [ ] `POST /admin/backups/import` (streamed upload, size limit, validated like any backup, typed `imported`).
- [ ] Optional off-site copy hook: a configurable command run after a verified backup (for example an `rclone` call), with its result recorded in the manifest.
- [ ] Operator runbook `docs/BACKUP_RESTORE_RUNBOOK.md`: every alert, what it means, what to do; `doctor` walkthrough; restoring onto a fresh server.

**Exit:** the full feature is usable end to end on staging; the runbook covers every non-success state.

---

## Phase 9 — Fault-injection harness (M)

Infrastructure for phase 10. Nothing here ships to production behaviour.

**Tasks**

- [ ] **Fault points** in the engine: `faultpoint("name")` calls at every boundary (before and after each journal write, each subprocess, each rename). Disabled unless `BACKUP_FAULT_INJECT=<name>:<action>` is set, and refused outright when `ENVIRONMENT=production`.
  Actions: `kill` (`os._exit(137)`), `raise`, `hang:<seconds>`, `enospc`, `eio`.
- [ ] **Chaos helpers** for `docker-compose.test.yml`: kill -9 / pause / restart any of `api`, `backup-worker`, `db`, `redis`; "power cut" = kill all four at once and start them again.
- [ ] **Small-disk fixtures:** size-limited tmpfs mounts for `BACKUP_DIR`, the upload root and MySQL's data directory, to produce real `ENOSPC`.
- [ ] **Datasets:** `small` (seed data), `realistic` (≈50k orders, ≈2 GB images), `old-schema` (dump taken at an earlier migration).
- [ ] **Invariant checker**, run after every scenario once the system settles:

| ID | Invariant |
|---|---|
| **I1** | The live fingerprint equals *exactly* the pre-restore state or *exactly* the backup's state (allowing the carried-over tables). Never a mix. |
| **I2** | The gate is open if and only if I1 holds and no journal is in a mid-swap state. |
| **I3** | While the gate is closed, every non-exempt request gets 503 with `code: maintenance`. No request ever returns data from a mixed state. |
| **I4** | Every backup that existed before the scenario still exists and passes checksum verification. |
| **I5** | The job has a terminal status with a human-readable reason, visible via the API and CLI. |
| **I6** | After recovery completes there are no leftovers: no scratch or prev database, no `.restore-*`/`.prev-*`/`.partial` directories, no stale control files. |
| **I7** | The worker accepts a new job afterwards (no stuck lock). |

- [ ] A background **traffic generator** (catalog reads, order creation, image upload) that runs during scenarios and records every response, so I3 is checked against real concurrent load.
- [ ] `run_disaster_tests.sh`, wired into CI as a nightly job (too slow for every push).

**Exit:** the harness can kill the worker at a named fault point, restart everything, and report all seven invariants.

---

## Phase 10 — Disaster-recovery scenario suite (L)

Every scenario is an automated test unless marked *(manual)*. "Pre-state" means the shop exactly as it was before the operation; "backup-state" means exactly the restored backup.

### 10.1 During backup

| # | Scenario | How it is simulated | Expected outcome |
|---|---|---|---|
| B1 | Power outage during the database dump | `kill` at `backup.dump.mid`, then power-cut restart | No new entry in the list; `.partial` removed on start; live data untouched; next scheduled backup runs |
| B2 | Power outage while archiving uploads | `kill` at `backup.tar.mid` | Same as B1 |
| B3 | Power outage between writing the manifest and publishing | `kill` before and after the publish rename | Backup is either absent, or present and passes verification. Never present-but-broken |
| B4 | Not enough disk space, known up front | Small `BACKUP_DIR` | Refused in preflight with required vs. available space; nothing written |
| B5 | Disk fills up mid-backup | A second process fills the disk during the tar | Job fails with a disk-space reason; partial removed; older backups intact; retention did not run |
| B6 | MySQL restarts during the dump | Restart `db` at `backup.dump.mid` | `mysqldump` exits non-zero; truncated dump never published |
| B7 | Dump silently truncated | Fault that cuts the pipe but returns exit 0 | Missing trailer detected; backup not published |
| B8 | Dump tool missing or wrong flavour | Image without the MySQL client | Preflight fails with a clear message |
| B9 | Image deleted through the API mid-backup | Delete a product during the tar | The archive contains the image; `.trash` emptied afterwards; a restore of this backup has no dangling image |
| B10 | Image uploaded mid-backup | Upload during the tar | Backup succeeds; restore of it is consistent |
| B11 | Backups directory read-only or wrong owner | Remount read-only | Preflight fails; API reports worker status "cannot write backups" |
| B12 | API crashes during a backup | Kill `api` mid-job | Backup completes; result visible when the API returns |
| B13 | Two backups requested at once; schedule fires during a manual backup | Parallel requests | Exactly one runs at a time; the other is rejected with 409 or deferred |
| B14 | Worker not running | Stop the worker, request a backup | Job stays queued; UI shows worker offline; picked up on start |
| B15 | Worker killed by the OOM killer on a large dataset | `realistic` dataset with a 256 MB memory limit | Either completes within the limit (streaming) or fails cleanly as B1 |
| B16 | Bit rot in an archive | Flip one byte in `database.sql.gz` | Verification marks it damaged; restore refuses it in prepare |
| B17 | Manifest deleted or not valid JSON | Corrupt `manifest.json` | Listed as damaged; cannot be restored; can be deleted |
| B18 | Retention after a failed backup | Make tonight's backup fail | No older backup is deleted |
| B19 | Server was off at the scheduled time | Stop everything across the schedule time | One catch-up run on start, not zero and not two |
| B20 | Clock changes | DST transitions and a clock set back one hour | No duplicate and no skipped run |

### 10.2 During restore — prepare phase (shop live)

| # | Scenario | How it is simulated | Expected outcome |
|---|---|---|---|
| P1 | Backup archive corrupted | As B16 | `FAILED_CLEAN`; gate never closed; pre-state |
| P2 | Database cannot be restored: SQL error halfway through the dump | Inject an invalid statement into the dump (and fix the checksum) | `FAILED_CLEAN`; scratch database dropped; pre-state |
| P3 | Backup from a newer app version | Manifest with an unknown Alembic revision | Refused before loading anything |
| P4 | Old-schema backup whose migration fails | `old-schema` dataset + a migration forced to raise | `FAILED_CLEAN`; pre-state |
| P5 | Disk full while loading the scratch database | Small MySQL data directory | `FAILED_CLEAN`; scratch dropped; live database still writable |
| P6 | Disk full while extracting uploads | Small upload filesystem | `FAILED_CLEAN`; `.restore-*` removed |
| P7 | Power outage during prepare | `kill` at each `stage.*` fault point + power cut | On restart: scratch discarded, job failed, gate never closed, pre-state |
| P8 | MySQL restarts during the scratch load | Restart `db` | `FAILED_CLEAN` |
| P9 | Missing privileges on the helper databases | Revoke the grants | Preflight fails and prints the exact `GRANT` to run |
| P10 | Malicious imported archive | Tar with `../`, absolute paths, symlinks, a device node, a 100 GB sparse file | Rejected; nothing written outside the scratch directory |
| P11 | Leftovers from an earlier crash | Pre-create a scratch database and `.restore-old` | Cleaned before use; restore proceeds |
| P12 | Admin cancels during prepare | Cancel request | `FAILED_CLEAN`; scratch removed |
| P13 | Customers order during prepare | Traffic generator creating orders | All orders accepted; they end up in the pre-restore backup after the swap |
| P14 | Schema has a trigger or view | Add one to the live database | Refused in preflight with the object's name |

### 10.3 Maintenance gate

| # | Scenario | How it is simulated | Expected outcome |
|---|---|---|---|
| G1 | API is down or hung when the gate closes | Stop or pause `api` before `GATE_CLOSING` | No acknowledgement → `ABORTED`; gate reopened; pre-state |
| G2 | A request that never finishes | Slow upload held open past the drain timeout | `ABORTED`; pre-state |
| G3 | **`gate.json` goes missing during the swap** | Delete it at `swap.db.after` | API still returns 503 (journal says closed); worker rewrites the file; restore completes |
| G4 | `gate.json` and the journal both deleted mid-swap, worker alive | `rm -rf control/*` at `swap.db.after` | Worker rewrites both from memory; restore completes or rolls back; I1 holds |
| G5 | G4, and then the worker is killed too | G4 + `kill` | On start: orphan swap artifacts detected → gate closed, `NEEDS_ATTENTION`, alert; `cli doctor` shows both fingerprints and completes either direction |
| G6 | Stale `gate.json` with no restore in progress | Create the file by hand | Worker removes it within one heartbeat; with the worker stopped, the API ignores it after 2 minutes |
| G7 | API restarts while the gate is closed | Restart `api` mid-swap | Entrypoint waits; API comes up already gated; no migration runs against a database mid-swap |
| G8 | API does not see the backups directory | Start `api` without the backups mount | No acknowledgement → `ABORTED`; worker status reports the cause |
| G9 | Customers during the gate | Traffic generator + frontend test | Maintenance page shown; cart preserved; shop resumes without a manual reload |
| G10 | A second API instance not honouring the gate | Start a second `api` container | Its acknowledgement is required too, or the restore aborts (documented: single API instance supported) |

### 10.4 During the swap — the crash matrix

One parametrised test runs the full restore once per fault point with `kill`, then a full power-cut restart, then checks all invariants.

| # | Fault point | Expected outcome |
|---|---|---|
| S1 | After `DRAINED`, before the rename | Pre-state; gate opens |
| S2 | After journal `SWAPPING_DB`, before the rename executes | Pre-state |
| S3 | Immediately after the database rename | Rolled back to pre-state |
| S4 | After the first of the upload directory renames | Rolled back to pre-state |
| S5 | After all upload renames, before the cache flush | Rolled back to pre-state |
| S6 | During verification | Rolled back to pre-state |
| S7 | After journal `COMMITTED`, before the gate opens | Rolled *forward*: backup-state; gate opens; finalize runs |
| S8 | During finalize | Backup-state; finalize resumes; pre-restore backup appears |

Further swap scenarios:

| # | Scenario | How it is simulated | Expected outcome |
|---|---|---|---|
| S9 | MySQL killed during the rename | `kill -9 mysqld` at `swap.db.during` | After MySQL recovers the rename is all-or-nothing; worker inspects and rolls back; pre-state |
| S10 | Rename blocked by another session | Open transaction from a separate client | Fails on `lock_wait_timeout`; nothing swapped; pre-state |
| S11 | Upload rename fails | Make `products/` immutable (`chattr +i`) or simulate `EXDEV` | Rolled back; pre-state |
| S12 | Redis down at the cache flush | Stop `redis` | Treated as failure → rolled back; pre-state |
| S13 | Deep health check fails on restored data | Backup containing a row the API cannot serialise, or injected failure | `ROLLED_BACK`; admin told why |
| S14 | API crashes during verification | Kill `api` at `VERIFYING` | Verification fails → `ROLLED_BACK` |
| S15 | Deploy with a new migration during prepare | Run a migration on live between `READY` and the gate | Head mismatch → `ABORTED`; pre-state |
| S16 | Worker frozen mid-swap | `docker pause` the worker for 5 minutes | Shop stays gated; on unpause the restore continues; no second worker takes over |
| S17 | Two workers started | Start a second worker container | Second one cannot take the lock and idles |

### 10.5 During rollback and finalize

| # | Scenario | How it is simulated | Expected outcome |
|---|---|---|---|
| R1 | Power outage during rollback | `kill` at each `rollback.*` fault point | Rollback resumes on start; pre-state |
| R2 | MySQL down during rollback | Stop `db` after a forced verify failure | `ROLLBACK_BLOCKED`; gate stays closed; push alert sent from cached endpoints; when `db` returns, rollback completes and the gate opens |
| R3 | Previous upload copy deleted by hand mid-swap | Remove `.prev-<job>` then force a failure | Cannot roll files back → gate closed, `NEEDS_ATTENTION`; `doctor` offers "complete forward to backup-state"; documented in the runbook |
| R4 | Rollback fails and the worker crash-loops | `raise` on every rollback attempt | After 5 attempts the worker stops retrying, gate stays closed, one alert (not a flood) |
| R5 | Disk full during finalize | Fill `BACKUP_DIR` after `COMMITTED` | Shop open on backup-state; `DONE_WITH_WARNING`; prev data kept; finalize retried when space returns |
| R6 | Undo a restore | Restore the pre-restore backup | Fingerprint equals the original pre-state (apart from carried-over tables) |
| R7 | Restore, then power outage, then undo | S7 followed by R6 | Both complete; I1–I7 hold at each step |

### 10.6 Operator and security scenarios

| # | Scenario | Expected outcome |
|---|---|---|
| H1 | Admin deletes the backup that is being restored | `409`; backup kept |
| H2 | Restore clicked twice / requested from two tabs | One job; the second gets `409` |
| H3 | Admin stays logged in across a restore (keep-accounts on) | Session still valid; current password still works |
| H4 | Keep-accounts off | Admin is sent to login; the backup's password works |
| H5 | Browser closed during restore | Restore finishes; outcome shown on return |
| H6 | Restore onto a different server | Different database name and user, empty uploads → works via import or CLI |
| H7 | Unauthenticated, non-admin, or wrong-origin requests to any backup endpoint | `401`/`403` |
| H8 | Path traversal or malformed IDs | `422`; no filesystem access |
| H9 | Wrong confirmation text or wrong password on restore | Refused; no job created |
| H10 | API will not start at all | `cli restore <id> --api-down` restores; API starts afterwards |

### 10.7 Performance checks

| # | Check | Target |
|---|---|---|
| X1 | Gate-closed time on the `realistic` dataset | Under 30 s |
| X2 | Worker memory during backup and restore | Under 256 MB |
| X3 | API p95 latency during a backup | Within 20 % of baseline |
| X4 | Preflight space estimate vs. actual usage | Never under-estimates |

**Exit for phase 10:** every automated scenario passes in the nightly run three nights in a row, with invariants I1–I7 green. Any scenario that cannot pass gets either a fix or an explicit entry in the runbook's "known limits".

---

## Phase 11 — Staging rehearsal and rollout (S)

**Game day on a staging server** with a copy of production data *(manual)*:

- [ ] Scheduled backups for 7 days, drills passing.
- [ ] Restore, then undo.
- [ ] Hard power-off of the VM (hypervisor reset, not a clean shutdown) at three moments: during a backup, during prepare, during the swap. Check the invariants by hand with `cli status` and `cli doctor`.
- [ ] Fill the disk for real and repeat B5 and P6.
- [ ] Pull the backups mount during a swap.
- [ ] Follow the runbook as written, by someone who did not write it. Fix whatever was unclear.
- [ ] Restore the staging backup onto a brand-new server using only the runbook.

**Rollout**

- [ ] Ship with backups on and `BACKUP_RESTORE_ENABLED=false`.
- [ ] Run production backups and drills for two weeks.
- [ ] Configure the off-site copy.
- [ ] Enable restore.
- [ ] Add a quarterly reminder to repeat the game day.

---

## Requirement traceability

| Requirement | Delivered in |
|---|---|
| Manual backups | Phases 1–3 |
| Scheduled backups | Phase 4 |
| See all backups | Phases 2–3 |
| Delete one or more backups | Phases 2–3 |
| Restore a backup | Phases 5–8 |
| Restore never leaves a bad state | Phases 6–7, proven in 9–11 |
| Works without Docker | Phases 1–2 (systemd unit), verified in 11 |
| Raw data only (SQL + files) | Phase 1 |

## Open decisions

1. **Carry-over tables.** `admins` and `refresh_tokens` by default. Push subscriptions could be added so that devices subscribed after the backup keep receiving notifications.
2. **Backups while gated for manual maintenance.** Allowed; the gate and backups are independent.
3. **Encryption at rest.** Not planned. If backups are copied off-site, encrypt in the off-site hook.
4. **Multiple API instances.** Not supported by the drain acknowledgement as designed (G10). Supporting it means one acknowledgement file per instance.
