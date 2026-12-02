# Backup & Restore — Setup Guide

**Status:** Draft. It describes the setup of the v4 design once it is built; commands and settings below do not exist yet.
**For:** whoever installs and runs the shop, with or without Docker.
**Details:** `BACKUP_RESTORE_ARCHITECTURE.md` explains why each step exists. This guide only says what to do.

---

## 1. What you need

| Need | Docker install | Install without Docker |
|---|---|---|
| MySQL 8.4 server | The `db` service in the compose file | Your MySQL server |
| A MySQL administrator account, once | `root`, with `MYSQL_ROOT_PASSWORD` from `.env` | Any account that can create users and grant rights |
| MySQL 8.4 client tools (`mysqldump`, `mysql`) | Included in the image | Install them on the host from the [MySQL APT repository](https://dev.mysql.com/downloads/repo/apt/). The MariaDB client that Debian installs by default will not do |
| A process for the backup worker | The `backup-worker` service | A second systemd unit |
| Disk space | See section 3 | See section 3 |
| Redis | Optional | Optional |
| `age`, for encrypted copies | Optional; included in the image | Optional; `apt install age` |

Hosting where you have no MySQL administrator account at all (some shared hosting plans) is not supported for restore. Backups would still work there.

---

## 2. Checklist

1. Pick the backup directory and check the disk space (section 3).
2. Add the settings to `.env` (section 4).
3. Give the worker database access with `cli setup-db` (section 5).
4. Start the worker (section 6).
5. Decide about Redis (section 7).
6. Run preflight until it is clean (section 8).
7. Take a first backup and rehearse a restore (section 9).
8. Decide how copies get off the server (section 10).
9. Set the schedule and retention (section 11).
10. Turn on restore (section 12).

---

## 3. Backup directory and disk space

All backups, job records, the audit log and the settings live in one directory, `BACKUP_DIR`.

- **Docker:** `./backups` next to the compose file, mounted into both the API and the worker at `/app/backups`.
- **Without Docker:** any directory both the API and the worker can read and write, for example `/var/lib/online-shop/backups`.

Make it readable by the app's user only:

```bash
mkdir -p ./backups && chmod 700 ./backups
```

It must not be inside the upload directory or anywhere the web server serves files from. Backups contain password hashes and customers' personal data.

How much space:

| For | Roughly |
|---|---|
| Each backup | 1.2 × (database dump + uploads). The dump is compressed and usually much smaller than the database on disk |
| All kept backups | That, times `keep_last + keep_weekly` (11 with the defaults), plus pre-restore backups for 14 days |
| While a restore runs | 1 × uploads extra on the upload disk, and 2 × the database extra in MySQL's data directory |

`cli preflight` checks the space before every job and refuses to start one that would not fit.

---

## 4. Settings

Add these to `.env` (Docker) or to the environment file the API's systemd unit uses.

| Setting | Required | Default | What it is |
|---|---|---|---|
| `BACKUP_DIR` | yes | `/app/backups` | The backup directory of section 3 |
| `BACKUP_DB_USER` | yes | — | MySQL user the worker connects as. Created by `cli setup-db` |
| `BACKUP_DB_PASSWORD` | yes | — | Its password. Choose a long random one |
| `BACKUP_RESTORE_ENABLED` | no | `false` | Turn on restore from the panel (section 12) |
| `BACKUP_NO_REDIS` | no | `false` | Set to `true` only if the shop runs without Redis (section 7) |
| `BACKUP_OFFSITE_COMMAND` | no | — | Command run after each scheduled backup (section 10.3) |
| `BACKUP_ENCRYPT_RECIPIENT` | no | — | `age` public key; files leaving the server are encrypted to it (section 10.4) |
| `BACKUP_STAGE_DB`, `BACKUP_PREV_DB`, `BACKUP_VERIFY_DB` | no | `<database>_bkstage`, `_bkprev`, `_bkverify` | Names of the three helper databases, if you need others |

The worker also needs the connection settings the API already uses: `DB_HOST`, `DB_PORT`, `DB_NAME`, `REDIS_*`, `VAPID_*` and `UPLOAD_FOLDER`. In Docker, the compose file passes them (section 6). Without Docker, both units read the same environment file.

Schedule and retention are not set here; they are set in the admin panel (section 11).

---

## 5. Database access

### What and why

A restore never overwrites the live database. It loads the backup into a scratch database next to it, checks it, and then swaps the two in one step. Three helper databases are involved:

| Database | Used for |
|---|---|
| `<database>_bkstage` | Loading and checking the backup while the shop stays online |
| `<database>_bkprev` | Keeping the old data right after the swap, so a failed restore can be undone instantly |
| `<database>_bkverify` | Restore rehearsals ("drills") that never touch the live shop |

The worker creates and deletes them by itself. What it cannot do by itself is get the right to create them: the shop's normal MySQL user only has rights on the live database. So an administrator grants them once.

The worker gets its own MySQL user for this. The API, which faces the internet, keeps exactly the rights it has today.

### Run `cli setup-db`

Docker:

```bash
docker compose run --rm --entrypoint python backup-worker -m app.backup.cli setup-db
```

Without Docker, from the app directory with its environment loaded:

```bash
python -m app.backup.cli setup-db
```

It then:

1. Asks for a MySQL administrator user and password. In Docker that is `root` and `MYSQL_ROOT_PASSWORD`. The password is used for this run only; it is not stored or logged.
2. Shows the SQL it will run and asks you to confirm.
3. Creates `BACKUP_DB_USER` and grants it rights on the live database and the three helper databases, nothing else.
4. Tests the result as the new user, without touching the shop's tables.
5. Reports success, or exactly what is missing or more than needed.

Running it again is safe.

### Doing it by hand

`setup-db --print-sql` prints the statements without running anything. For a database named `online_shop` they look like this:

```sql
CREATE USER IF NOT EXISTS 'shop_backup'@'%' IDENTIFIED BY '<BACKUP_DB_PASSWORD>';

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES,
      LOCK TABLES, SHOW VIEW, TRIGGER
  ON `online_shop`.* TO 'shop_backup'@'%';

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX, REFERENCES,
      LOCK TABLES, CREATE TEMPORARY TABLES
  ON `online_shop_bkstage`.* TO 'shop_backup'@'%';
-- the same line for online_shop_bkprev and online_shop_bkverify
```

Use the printed version rather than this example: it has your names and the exact list the code expects. Grant on whole databases (`` `name`.* ``), never on single tables, because tables move between these databases during a restore. Replace `'%'` with the worker's host if you want to restrict where it may connect from.

### What is recorded

Every action, whether started from the panel, the schedule or the CLI, is written to `BACKUP_DIR/control/audit.log`: who, from which IP, when, what, and the result. Admins can read it in the panel under Backups → Audit log. Because the worker has its own MySQL user, its activity also shows under that name in MySQL's own logs and in `SHOW PROCESSLIST`.

---

## 6. Start the worker

The worker runs backups, the schedule, retention and restores. The API only queues requests for it.

### Docker

Add the service to `docker-compose.yml`:

```yaml
  backup-worker:
    image: <same image as api>
    entrypoint: ["python", "-m", "app.backup.worker"]
    restart: unless-stopped
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - DB_NAME=${MYSQL_DATABASE}
      - BACKUP_DB_USER=${BACKUP_DB_USER}
      - BACKUP_DB_PASSWORD=${BACKUP_DB_PASSWORD}
      - UPLOAD_FOLDER=/app/uploads
      - BACKUP_DIR=/app/backups
      - BACKUP_API_URL=http://api:8000
      - BACKUP_RESTORE_ENABLED=${BACKUP_RESTORE_ENABLED:-false}
      - BACKUP_NO_REDIS=${BACKUP_NO_REDIS:-false}
      - BACKUP_OFFSITE_COMMAND=${BACKUP_OFFSITE_COMMAND:-}
      - BACKUP_ENCRYPT_RECIPIENT=${BACKUP_ENCRYPT_RECIPIENT:-}
      # the same REDIS_* and VAPID_* lines as the api service
    volumes:
      - ./uploads:/app/uploads
      - ./backups:/app/backups
    depends_on:
      db: { condition: service_healthy }
    networks: [backend, egress]

networks:
  egress: {}
```

The worker gets its own database login, not the API's `MYSQL_USER`. Also add `./backups:/app/backups` and `BACKUP_DIR=/app/backups` to the `api` service, and `BACKUP_RESTORE_ENABLED` so the panel knows whether to offer restore.

The `egress` network exists because the `backend` network has no route out. The worker needs one to send push alerts to admins, and to run the off-site hook if you configure one. It publishes no ports.

If the hook needs credentials, for example an rclone configuration, mount them read-only into the worker only.

### Without Docker

A second systemd unit next to the API's, for example `/etc/systemd/system/online-shop-backup.service`:

```ini
[Unit]
Description=Online shop backup worker
After=network.target mysql.service

[Service]
User=shop
WorkingDirectory=/opt/online-shop
EnvironmentFile=/opt/online-shop/.env
ExecStart=/opt/online-shop/venv/bin/python -m app.backup.worker
Restart=always

[Install]
WantedBy=multi-user.target
```

Use the same user, directory, virtualenv and environment file as the API. Set `BACKUP_API_URL` to the API's local address, for example `http://127.0.0.1:8000`. Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now online-shop-backup
```

The worker uses the host's network, so nothing else is needed for alerts or the hook.

### One API process only

A restore waits for the API to finish the requests it is serving before it swaps the data. That only works with a single API process. Keep uvicorn at `--workers 1`, which is today's setting. Preflight refuses a restore if it sees more than one.

---

## 7. Redis

Redis only holds a cache of API responses. After a restore, the worker deletes all of it so nothing from before the restore is served.

**If you use Redis:**

- A restore needs Redis to be running. If it is down, the restore is refused before anything changes. Start Redis and try again.
- Recommended: run Redis without saving to disk. The cache is rebuilt on demand, so nothing is lost, and a Redis restart then really empties it. In the compose file:

  ```yaml
  command: ["redis-server", "--save", "", "--appendonly", "no", "--requirepass", "${REDIS_PASSWORD}"]
  ```

  Without Docker, set `save ""` and `appendonly no` in `redis.conf`.
- If your Redis is shared with other applications, that is fine: the worker deletes only keys starting with `cache:`.

**If you do not use Redis:** set `BACKUP_NO_REDIS=true`. The worker then skips the cache step.

---

## 8. Preflight

```bash
# Docker
docker compose run --rm --entrypoint python backup-worker -m app.backup.cli preflight
# without Docker
python -m app.backup.cli preflight
```

It also runs when the worker starts and before every job, and its result is shown in the panel. Every line should say `ok`. What it checks, and what to do when a check fails:

| Check | If it fails |
|---|---|
| MySQL client tools present, MySQL flavour, compatible version | Install the MySQL 8.4 client (section 1) |
| Worker's MySQL user has the expected grants | Run `cli setup-db` (section 5) |
| Worker's MySQL user has no more than it needs | Remove the extra privilege it names; `setup-db` prints the statement |
| No triggers or views in the shop's database | Something outside the shop added one. A restore cannot work with them; remove it or ask the developer |
| `BACKUP_DIR` writable, supports locking and atomic rename | Use a local disk. Some network file systems lack these |
| Upload directory writable; the worker and the API see the same one | In Docker, mount the same `./uploads` into both. Without Docker, set the same `UPLOAD_FOLDER` for both |
| Exactly one API process (restore only) | Section 6, last part |
| Redis answers (restore only) | Start Redis, or set `BACKUP_NO_REDIS=true` if you run without it |
| `age` present, when encryption is configured | Install `age` |
| Enough free disk space | Free space, or lower retention |

---

## 9. First backup and a rehearsal

1. In the panel, go to Advanced → Backups and press **Create backup**. Or run `cli create`.
2. When it finishes, press **Verify → Drill** on it. Or run `cli verify <id> --drill`.

A drill performs a complete restore into the `_bkverify` database and a scratch folder, checks the result, and throws it away. The live shop is not touched. If the drill passes, that backup can be restored.

From now on, every scheduled backup is drilled automatically by default.

---

## 10. Copies off the server

A backup on the same disk as the shop is lost with that disk. Keeping copies elsewhere is up to you; the service makes it easy in three ways, and you can use any combination.

### 10.1 Copy the directory (no setup in the shop)

Each backup is a plain folder under `BACKUP_DIR/archives/`. Whatever already backs up your server can copy it. Two examples, run by cron on the host a while after the scheduled backup time:

```bash
# to another server over SSH
rsync -a --delete /opt/online-shop/backups/archives/ backup@other-host:/srv/shop-backups/

# to cloud storage with rclone
rclone sync /opt/online-shop/backups/archives/ remote:shop-backups
```

Use `sync` or `--delete` only if the other side should mirror retention; leave it out to keep everything there.

Copy `archives/` only, not `tmp/` or `jobs/`. A backup folder without `manifest.json` is unfinished; the manifest is written last.

### 10.2 Download

Every backup has a **Download** button in the panel, which asks for your password again. On the server, `cli export <id> --out /path/backup.tar` does the same. You get one file per backup.

### 10.3 Hook

If you want the panel to show whether each copy succeeded, and to be alerted when one fails, set a command:

```bash
BACKUP_OFFSITE_COMMAND='rclone copyto {file} remote:shop-backups/{name}'
```

- `{file}` is the backup as one file; `{name}` is its file name.
- It runs after each scheduled backup that passed verification, and whenever you press **Send now**.
- Exit code 0 means success; anything else, or running too long, counts as failure and alerts admins. The backup itself stays valid either way.
- It can only be set in the environment, never from the panel.

Other examples:

```bash
BACKUP_OFFSITE_COMMAND='scp {file} backup@other-host:/srv/shop-backups/{name}'
BACKUP_OFFSITE_COMMAND='aws s3 cp {file} s3://my-bucket/shop/{name}'
```

The tool the command uses has to be available to the worker: in the image, or mounted in, for Docker; on the host otherwise.

### 10.4 Encryption (optional)

If the files that leave the server should be encrypted by the shop itself, rather than by your copy tool:

1. On your own computer, not the server, create a key pair:

   ```bash
   age-keygen -o shop-backup-key.txt
   ```

   It prints the public key, starting with `age1…`.
2. Put the public key on the server:

   ```bash
   BACKUP_ENCRYPT_RECIPIENT=age1...
   ```

3. Keep `shop-backup-key.txt` (the private key) safe and off the server, for example in a password manager and on a printed or offline copy. Without it, encrypted copies cannot be read. Local backups are not affected.

From then on, downloads and hook copies are `<id>.tar.age`. Backups stored on the server itself stay unencrypted, because they sit next to the live database anyway.

Copies from 10.1 are not encrypted by the shop; use your tool's encryption there if you need it (for example an rclone `crypt` remote).

### Using a copy

To bring a copy back, on the same server or a new one:

```bash
python -m app.backup.cli import backup.tar
python -m app.backup.cli import backup.tar.age --identity shop-backup-key.txt
```

The key file is read for that command only and not stored. The imported backup appears in the list and can be verified and restored like any other.

---

## 11. Schedule and retention

In the panel under Backups → Schedule:

| Setting | Default |
|---|---|
| Times and days | Off until you set them |
| Time zone | Set it to the shop's |
| Keep the last | 7 backups |
| Keep weekly | 4 |
| Keep pre-restore backups | 14 days |
| Verify after each scheduled backup | Drill |
| Run the hook after each scheduled backup | On, if a hook is configured |
| Alert if the last successful hook run is older than | 48 hours |

Retention never deletes the newest verified backup or a pinned one, and runs only after a backup succeeded. A failing backup never causes older ones to be deleted.

---

## 12. Turning on restore

Leave `BACKUP_RESTORE_ENABLED=false` until:

- preflight is clean,
- scheduled backups and their drills have passed for a while (two weeks is the plan's suggestion), and
- you have imported and drilled at least one copy kept off the server, on another machine.

Then set it to `true` and restart the API and the worker. The **Restore** button appears in the panel.

What a restore does, from the admin's side:

1. You choose a backup, see how many orders were placed since it was taken, type its ID and re-enter your password.
2. The backup is loaded and checked while the shop stays online. Most of the time is spent here.
3. The shop shows a maintenance page for a few seconds while the data is swapped and checked.
4. If anything fails, the swap is undone automatically and you are told why.
5. The state before the restore is kept as a backup, so the restore itself can be undone by restoring that.

Admin accounts and the devices that receive push notifications are kept as they are now, not taken from the backup. When restoring onto a different server, turn off "keep admin accounts" in the dialog.

If the API itself will not start, a restore can be run from the server:

```bash
python -m app.backup.cli restore <id> --api-down
```

---

## 13. Security checklist

- [ ] `BACKUP_DIR` is mode `700`, owned by the app's user, outside anything served over HTTP.
- [ ] `BACKUP_DB_PASSWORD` is long, random and different from the API's database password.
- [ ] Preflight reports no privileges beyond the expected ones.
- [ ] If you use encryption, the private key is not on the server.
- [ ] Hook credentials are mounted read-only and only into the worker.
- [ ] Copies are kept somewhere that does not share the server's disk, account or provider login.

---

## 14. When something goes wrong

| You see | Do this |
|---|---|
| "Worker offline" banner in the panel | Start the worker (section 6) and check its logs |
| A backup marked damaged | Delete it. If it keeps happening, check the disk |
| Hook failed alert | Run the command by hand inside the worker to see its error; then press **Send now** |
| Restore refused before starting | The message says which preflight check failed; see section 8 |
| Restore failed and was undone | The shop is as it was before. The job's page says why |
| `ROLLBACK_BLOCKED` or `NEEDS_ATTENTION` | Something outside the shop failed mid-restore, usually MySQL or the disk. Fix that, then run `cli doctor`. The shop stays on the maintenance page until then, rather than showing mixed data |
