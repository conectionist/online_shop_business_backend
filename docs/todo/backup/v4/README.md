# Backup & Restore — Proposal v4

**Status:** Proposed
**Date:** 2026-12-02
**Contents of this folder:**

| File | What it is |
|---|---|
| `README.md` | This file: how v1, v2 and v3 compare, and what v4 changes and why |
| `BACKUP_RESTORE_ARCHITECTURE.md` | The architecture. v3's text with the amendments below applied |
| `BACKUP_RESTORE_PHASED_PLAN.md` | The implementation plan and disaster tests. v3's text with the amendments applied |
| `SETUP_GUIDE.md` | What an administrator has to do to get backups and restores working, Docker or not |

The two documents are complete on their own; nobody implementing v4 needs to read v3. To see exactly what changed, run `git diff --no-index docs/todo/backup/v3 docs/todo/backup/v4`. Changed passages carry a tag such as **[A3]** that points to section 4 of this file.

---

## 1. Summary

v3 is the best of the three by a clear margin, for one reason: it is the only proposal that never overwrites live data. It builds the restored shop next to the live one, verifies it, and switches the two by rename. v1 and v2 both drop live data and reload it, then rely on a second reload if the first one fails.

v4 is v3 with thirteen amendments. Three come from ideas in v1 and v2 that v3 lacked. The rest fix places where v3 does not match this codebase as it is today, close the decisions v3 left open, and move off-site copies from an optional late task to the core of the plan.

| | v1 | v2 | v3 |
|---|---|---|---|
| **Rating** | **4 / 10** | **6 / 10** | **8.5 / 10** |

---

## 2. Comparison

| | v1 | v2 | v3 |
|---|---|---|---|
| How a restore is applied | Live data dropped, backup loaded over it | Live data dropped, backup loaded over it | Backup loaded into a side copy, then swapped in by rename |
| If the restore fails halfway | Reload a safety dump taken beforehand | Reload a safety dump taken beforehand | Before the swap: delete the side copy. After: rename back |
| Shop unavailable for | The whole restore | Safety dump, upload archive, load and validation | The swap: seconds |
| Backup taken from an older schema | Migrated in place after loading (worker plan); not handled (first plan) | Not handled | Migrated on the side copy before the swap |
| Where the backup list and job state live | Database table (worker plan) | Files | Files |
| Is a backup known to be restorable | Checksum | Checksum | Checksum, plus a full restore rehearsal that touches nothing live |
| Create, schedule, list, delete from the panel | List and delete only in the worker plan; schedule left open | Yes | Yes |
| Works without Docker | Worker plan is built on Docker services, volumes and secrets | Yes | Yes |
| Recovery after a crash or power cut | Stale-lock cleanup | Recovery on worker start | Write-ahead journal; recovery for every state |
| Failure testing | Manual checklist | 7 scenarios, mostly mocked | About 80 scenarios with fault injection and invariants |
| Size of the build | Small (its own estimate: 7.5 days) | Medium (no estimate) | Large (roughly 10–12 working weeks by its own sizing) |

---

## 3. The three proposals

Facts about the code below were checked against the repository at commit `910cef7`.

### v1 — 4 / 10

v1 is two documents that disagree: a synchronous plan, and an async worker plan that overrides parts of it. The worker plan also refers to a strategy document that is not in the repository.

**For it**

- The smallest build of the three.
- The worker plan gets several things right that later proposals keep: restore progress in a file because the database is being replaced, a file flag for maintenance, a safety snapshot with automatic rollback, no Docker socket.
- Asymmetric encryption, with the private key kept away from the process that writes backups. v4 adopts this for copies that leave the server (A10).

**Against it**

- Restores in place. Rollback is a second full load, on the same MySQL and disk that just failed.
- The first plan promises an all-or-nothing restore by wrapping "drop tables, load, commit" in a transaction. MySQL commits implicitly on every DDL statement, so that transaction protects nothing.
- The first plan holds the whole backup in memory as `bytes` and returns it in the HTTP response, and takes restores as uploads of up to 2 GB. The API container is limited to 1 GB.
- Locks, the maintenance flag and safety backups live in `/tmp` inside the container. They disappear when the container restarts, which is when they are needed.
- The first plan puts the shop in maintenance during every *backup*, and lets `GET` requests through during a restore, so customers would read a half-loaded database.
- The encryption password is a query parameter, which ends up in access logs.
- The first plan has no list, schedule or delete; they appear under "future enhancements". That is three of the five requirements.
- The worker plan keeps the backup list in a database table. Restoring an older backup makes every newer backup vanish from the list.
- The worker plan takes the safety snapshot *before* enabling maintenance, so writes in between are lost on rollback. Its middleware lets only `/health` and `/system/status` through, so the admin's own progress request gets a 503 during the restore.
- The worker plan is built on two extra containers, named volumes and Docker secrets, against the requirement that Docker be optional.

### v2 — 6 / 10

**For it**

- States the right principles plainly: the database is payload and must never hold backup state; maintenance mode must not depend on the database; state is in files written atomically.
- Checks before touching anything (checksum, archive readable, disk space), recovers on worker start, and reconciles a stray maintenance flag with the job state.
- Covers the whole requirement, including the admin UI with a typed confirmation and a progress stepper, and an emergency CLI.
- Two ideas v3 lacks, both adopted in v4: a guard against restoring a backup that leaves no admin account (A5), and a progress endpoint that still answers when MySQL is down (A6).

**Against it**

- Still restores in place. Its central promise, that a restore never leaves a bad state, rests on a second full import succeeding right after the first one failed.
- Downtime covers the safety dump, an archive of all uploads, the load and the validation, and on failure a second load.
- No handling of schema migrations at all: no Alembic revision in the manifest, no upgrade step. A backup from before a migration would go live with an old schema under new code, and its validation (core tables exist, one admin exists) would pass it.
- The "atomic swap" of `/app/uploads` cannot work in the shipped compose file, where that path is a bind-mount point and cannot be renamed. The document itself alternates between "atomic swap" and "rsync".
- Details that do not match the code: the lockout query filters on `admins.is_active`, a column that does not exist; the archive layout lists `uploads/business/`, which does not exist.
- The job model is one state file each for backup and restore, written by both the API and the worker, with no queue and no lock described.
- Draining in-flight requests is a three-second sleep.
- Every backup first copies all uploads to a staging directory and then archives the copy: twice the disk and I/O.
- No rehearsal of restores, no off-site copy, no sizing; most of the seven failure tests are mocks.

### v3 — 8.5 / 10

**For it**

- Never restores in place. The long, failure-prone part happens on a side copy while the shop is live; the switch is one atomic `RENAME TABLE` plus directory renames; undo is the same renames reversed. This was re-checked for v4 on the fully migrated schema (section 5).
- A restore rehearsal ("drill") falls out of the design at no extra risk, so scheduled backups can be proven restorable.
- Old backups are migrated on the side copy before the swap.
- The previous live state is kept and turned into a normal backup afterwards, so "undo the restore" is just another restore.
- A write-ahead journal with one rule: before `COMMITTED` go back, from `COMMITTED` go forward. Every state has a defined recovery.
- The maintenance gate is acknowledged by the API with a nonce, so the worker knows the running API has stopped serving.
- Grounded in the code. Its claims about the single uvicorn worker, the 1 GB limit, the MariaDB client in the image, the bind-mounted uploads, the scattered `rmtree` calls and the current Alembic head all hold.
- Backups ship phases before restore does, and restore stays behind a flag until the disaster suite passes.

**Against it**

- The size. Twelve phases, two of them over a week each. This is the price of the guarantee, but it is the main risk to the project.
- It needs three extra databases with grants only root can give. The shipped compose file provides neither. v3 mentions an init script that does not exist, and offers nothing to hosts where the names cannot be chosen freely (A7).
- Its check "every model table exists" would reject every backup of a healthy database (A1).
- Its instruction to run Alembic "against the scratch database (separate URL)" does not work with this repository's `env.py`, which ignores the URL and uses `DB_NAME` (A2).
- It calls Redis optional and also makes a failed cache flush roll the restore back, so an install without Redis could never restore (A3).
- Its worker is attached only to the internal Docker network and so cannot send the push alerts the design relies on (A13).
- Carry-over stops at `admins` and `refresh_tokens`. Push subscriptions are left as an open decision, with a privacy consequence (A4).
- Off-site copies are an optional hook in phase 8. Until then every backup sits on the disk it protects (A10).
- Replacing the database client is one line in the plan and more than that in practice (A8).

---

## 4. Amendments in v4

| # | Change | Why | Where |
|---|---|---|---|
| **A1** | The staged database is verified against the live schema, not against the ORM models | `ListProduct` maps to `liste_au_produse`, which does not exist after all migrations; `secondary_images` exists with no model. v3's rule would fail every restore | Arch. §6.5; plan phase 5, P17 |
| **A2** | Alembic runs with `DB_NAME` set to the stage database, behind a guard in `env.py` that refuses any other database | `env.py` overwrites the configured URL from the environment. Checked: with the configuration naming the stage, Alembic opened the live database | Arch. §6.5, §7.4; plan phases 0 and 5, P16 |
| **A3** | Clear every `cache:` key after the swap; refuse to start a restore while Redis is down; skip the step on installs that run without Redis; run Redis without persistence | Cached responses have no expiry and the shipped Redis writes them to disk, so a missed clear would leave pre-restore responses being served indefinitely. Checking first makes a missed clear unlikely, and a failed clear rolls back | Arch. §6.6; plan phases 0 and 7, S12, S18 |
| **A4** | Carry-over covers accounts *and* devices: `admins`, `refresh_tokens`, `web_push_subscription`, `notification_log`, `subscription_topics` | Restoring old push subscriptions drops devices subscribed since the backup and brings back ones removed since. Admin subscriptions are tied to accounts by `user_id` with no foreign key, so a stale row can send order notifications to the wrong device | Arch. §6.7; plan phase 7, H3 |
| **A5** | A backup that would leave no admin account is refused during prepare (from v2) | v2's guard, moved to where it costs nothing and adapted to the real `admins` table | Arch. §6.5; plan phase 5, P15 |
| **A6** | The progress endpoint accepts a valid access-token signature when the database is unreachable and the gate is closed (from v2) | Normal cookie auth reads two tables. In `ROLLBACK_BLOCKED` MySQL may be down, and that is when the admin most needs the status | Arch. §7.2; plan phase 6, R8 |
| **A7** | The worker gets its own MySQL user with database-level grants on the live and helper databases only; `cli setup-db` does the one-time step; every action goes to an audit log; no in-place fallback | The API's user can only reach the live database, so creating a helper database needs an administrator once. A separate user keeps the internet-facing API's rights unchanged. A side copy inside the live database is impossible because foreign key names are explicit and unique per database (checked: error 1826) | Arch. §2.1, §9.1; plan phases 0 and 1, P9, P18 |
| **A8** | The client swap is spelled out, and the manifest records the dump tool | The MySQL 8.4 client is not in Debian's stable repositories, and the entrypoint's seeding line uses a MariaDB-only option whose failure `\|\| true` would hide | Arch. §4.1, §9.2; plan phase 0 |
| **A9** | Uploads are backed up by exclusion (everything but `staging/` and dot-entries); `delete_file()` joins the 19 `rmtree` sites behind one helper, enforced by a test; the static mount follows `UPLOAD_FOLDER` | A fixed list silently skips any upload folder added later. The static mount is hard-coded to `/app/uploads` and serves the whole directory | Arch. §1, §2.2, §5, §7.4; plan phases 0 and 1 |
| **A10** | Copies off the server stay the administrator's job, with three levels of help in phase 4: a plain directory, a download, an optional hook set only in the environment. Optional `age` encryption for what leaves (from v1) | A backup on the same disk is lost with the disk. A command settable from the admin panel would be remote code execution | Arch. §5.4, §10; plan phase 4, B21, B22 |
| **A11** | Preflight refuses a restore when more than one API process is alive | The in-flight count behind the drain acknowledgement is per process. v3 assumed a single process; this checks it | Arch. §7.2; plan phase 6, G11 |
| **A12** | The disaster suite runs in two tiers, and the swap results are updated | Nothing is dropped. The gate tier names the scenarios that must pass before restore is first enabled; the rest run nightly | Arch. §2.1; plan phases 0 and 10 |
| **A13** | The worker joins a second Docker network with a route out | `backend` is `internal: true`. A container on it alone cannot send web push alerts or off-site copies | Arch. §9.3; plan phase 0 |

### Considered and left out

| From | Idea | Why not |
|---|---|---|
| v1, v2 | Restore in place with a safety dump | The failure mode v3 exists to remove |
| v1 | Backup list and job state in the database | The database is the thing being replaced |
| v1 | Separate backup and restore containers, Docker secrets | Docker must stay optional; one worker process is enough |
| v1 | Encrypting local archives | They sit beside the unencrypted database; it would add a way for restores to fail and protect nothing |
| v2 | `registry.json` as a central index | A second source of truth beside the manifests |
| v2 | A standalone CLI using only the standard library | A second implementation of the engine. v3's CLI drives the same engine and works with the API down |
| v2 | Database-only backups (`include_uploads=false`) | A database restored without its files has dangling image references |
| v2 | Signature-only auth for all restore endpoints | Kept for one read-only path under one condition (A6) |

---

## 5. Checks behind this proposal

Run on 2026-12-02 on MySQL 8.0.46 with all 22 migrations applied (24 tables, 25 foreign keys), as a user with rights only on the live and helper databases:

| Check | Result |
|---|---|
| Forward swap, 24 tables, one `RENAME TABLE` | 0.4 s; data switched |
| Foreign keys after forward and reverse swap | All 25 inside their own database |
| Foreign keys enforced on the new live data | Yes (error 1451 on a violating delete) |
| One bad table name in the statement | Error 1146; nothing moved |
| Another session holding a table in an open transaction | Error 1205 after `lock_wait_timeout`; nothing moved |
| Missing grant on a helper database | Error 1142; nothing moved |
| Connection opened before the swap | Same connection reads the new data; no reconnect |
| Dump as the app user with v3's flags | Works; no `USE` or `CREATE DATABASE` in the output |
| Alembic with the configuration naming the stage and `DB_NAME` naming live | Opens the live database |
| Loading a dump beside prefixed live tables in one database | Error 1826, duplicate foreign key name |
| MySQL client with the entrypoint's `--ssl-verify-server-cert=OFF` | Rejected, `unknown variable` |
| Model tables against migrated tables | `liste_au_produse` has a model and no table; `secondary_images` a table and no model |

Not checked:

- **MySQL 8.4.** The image could not be pulled in the environment used. This is phase 0's first task.
- **The frontend repository.** v2 and v3 name files in it (`AdvancedOperations.tsx`, `src/services/api.ts`); those references were not verified.
- **Production data sizes**, which decide real disk needs and timings.
- **The Mermaid diagrams** in the two documents were not rendered after editing. The edits change labels and one state name only.

---

## 6. What v4 still costs

- The build is as large as v3's. The amendments add a little work to phases 0, 1, 4, 5, 6 and 7 and move the download out of phase 8.
- A one-time step with a MySQL administrator account on every install (`cli setup-db`).
- No restore while Redis is down, on installs that use Redis.
- Disk: each backup holds a full copy of the uploads, and a restore needs room for a second copy of the database and of the uploads while it runs.
- A restore is only as good as the newest backup. Orders placed after it are not in the restored shop; they are kept in the pre-restore backup, and the dialog says how many there are.

---

## 7. Revisions

**2026-12-02, second revision**, after review by the owner:

- **A3, cache.** The data epoch is dropped. The restore clears every `cache:` key after the swap, refuses to start while Redis is down, and skips the step on installs without Redis. Redis is to run without persistence, since it holds only rebuildable cache.
- **A7, database access.** Hosts without a MySQL administrator account are not a target. The worker gets its own MySQL user with the narrowest grants that work, set up once with `cli setup-db`. Every action is written to an audit log.
- **A10, copies off the server.** Keeping copies elsewhere is the administrator's job. The service offers a plain directory, a download and an optional hook. Encryption stays, as an option.
- **New:** `SETUP_GUIDE.md`.
- **Carry-over of push subscriptions (A4)** was confirmed as proposed.
