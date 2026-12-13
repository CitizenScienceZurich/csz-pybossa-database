# csz-pybossa-database

Docker Compose stack for the **PostgreSQL database of the CSZ Lab** (PyBossa), with pgAdmin and a backup script. It is based on [awesome-compose/postgresql-pgadmin](https://github.com/docker/awesome-compose/tree/master/postgresql-pgadmin). GitHub repo: [pybossa-postgresql](https://github.com/CitizenScienceCenter/pybossa-postgresql).

## Platform overview

The CSZ Lab (`lab.citizenscience.ch`) is a citizen-science project builder: a Vue single-page app on top of a [PyBossa](https://github.com/Scifabric/pybossa) backend. Each role lives in its own repo and runs as its own Compose stack. In deploy, each stack runs on its own VM. In local dev, all stacks run side by side on one machine.

```
                         Internet (HTTPS)
                                │
                     csz-internal-proxy          nginx · TLS · Let's Encrypt
          ┌─────────────────────┼──────────────────────┐
          │ /                   │ /pybossa             │ /pgadmin4/
          ▼                     ▼                      ▼
  csz-lab-orchestra    csz-pybossa-orchestra ──► csz-pybossa-database
  nginx serving        nginx → uWSGI → PyBossa   PostgreSQL 16 + pgAdmin
  csz-lab-app (Vue)    rq worker · scheduler
                       Redis master/replica/sentinel

  VMs share the private network 192.168.0.0/24; hostnames *.csz.internal come from csz-internal-dns.
  The browser loads the SPA from / and calls the PyBossa API on the same origin under /pybossa, so there is no CORS.
```

| Repo | Role |
|---|---|
| [csz-internal-proxy](https://github.com/CitizenScienceCenter/csz-internal-proxy) | Public entry point: TLS termination and path routing |
| [csz-lab-orchestra](https://github.com/CitizenScienceCenter/csz-lab-orchestra) | Frontend stack that builds and serves `csz-lab-app` |
| [csz-lab-app](https://github.com/CitizenScienceCenter/csz-lab-app) | Vue 2 SPA, the project builder UI (submodule of csz-lab-orchestra) |
| [csz-pybossa-orchestra](https://github.com/CitizenScienceCenter/csz-pybossa-orchestra) | Backend stack: PyBossa, workers, Redis |
| **[pybossa-postgresql](https://github.com/CitizenScienceCenter/pybossa-postgresql) (`csz-pybossa-database`)** | **PostgreSQL + pgAdmin, backups (this repo)** |
| [c3s-internal-dns](https://github.com/CitizenScienceCenter/c3s-internal-dns) (`csz-internal-dns`) | bind9 DNS for `*.csz.internal` |
| [task-presenter-projects](https://github.com/CitizenScienceCenter/task-presenter-projects) | Task presenter code for individual citizen-science projects |
| [pybossa](https://github.com/CitizenScienceCenter/pybossa) | CSZ fork of PyBossa (branch `prod` deployed, branch `docker` single-host stack) |

Start order (dev and deploy): **database → pybossa-orchestra → lab-orchestra → proxy**.

## Services

| Service | Image | Ports | Role |
|---|---|---|---|
| `postgres` | `postgres:16` | 5432 (published) | Database `pybossa`, owned by user `pybossa`. Healthcheck: `pg_isready -U pybossa -d pybossa` |
| `pgadmin` | `dpage/pgadmin4` | 8080 (internal only) | Web admin. Served by the proxy under `/pgadmin4/`. The server entry is pre-registered from `config/pgadmin/servers.json` |

Both services join the network **`pybossa-postgres-network`**. This stack creates it, and the dev stacks of csz-pybossa-orchestra and csz-internal-proxy attach to it as an external network. **Start this stack first.**

**This stack creates only the `pybossa` user and database.** The PyBossa tables are created on first start by the `pybossa-worker` container of csz-pybossa-orchestra.

## Repository layout

```
compose.yaml
initdb/init-user-db.sh   runs once on an empty data dir: creates user + DB "pybossa"
backup-db.sh             pg_dumpall into pgbackup/ (run on the host, e.g. via cron)
config/                  see config/README.md (postgres conf, secrets, pgAdmin)
pgdata/                  database files (bind mount, gitignored)
pgbackup/                backups (bind mount, gitignored)
```

## Configuration

See [`config/README.md`](config/README.md). At minimum, create the three password files in `config/secrets/` and set `PGADMIN_DEFAULT_EMAIL` in `config/pgadmin/.env`.

## Run

```shell
docker compose up -d
docker compose ps          # postgres should become "healthy"
```

On the **first** start, the data dir `pgdata/` is empty, so Postgres initialises it and runs [`initdb/init-user-db.sh`](initdb/init-user-db.sh). On every later start, the existing `pgdata/` is reused and the init script is skipped. To re-initialise from scratch: `docker compose down && rm -rf pgdata` (**this deletes all data**).

pgAdmin: open `https://<HOST_NAME>/pgadmin4/` (dev: `http://localhost.localdomain/pgadmin4/`) through csz-internal-proxy. Log in with `PGADMIN_DEFAULT_EMAIL` and the password in `pgadmin_pw.txt`. When you open the server, enter the `pybossa` DB password from `pybossa_pw.txt`.

**Deploy** (VM `*-db-primary.csz.internal`): same commands. Port 5432 is published for the backend VM. On OpenStack, set `{ "mtu": 1450 }` in `/etc/docker/daemon.json` first ([details](https://platform9.com/kb/openstack/no-connectivity-to-docker-containers-within-instance)).

## Backup & restore

[`backup-db.sh`](backup-db.sh) runs `pg_dumpall --clean` inside the container. It writes to `/var/lib/postgresql/backup/pybossa_pgbackup_YYYYMMDD.sql`, which is `pgbackup/` on the host. Mount a separate volume on `pgbackup/` (and add it to `/etc/fstab`) so backups don't fill the instance disk.

Daily at 03:00 (crontab of a user in the `docker` group):
```
0 3 * * * cd /path/to/csz-pybossa-database && ./backup-db.sh >> backup.log 2>&1
```
Old dumps are not rotated. Delete them yourself, e.g. with `find pgbackup -mtime +30 -delete`.

Restore. This drops and recreates the databases contained in the dump. Stop csz-pybossa-orchestra first, because `DROP DATABASE` fails while there are open connections:
```shell
docker exec -i postgres psql -U postgres -f /var/lib/postgresql/backup/pybossa_pgbackup_YYYYMMDD.sql
```
User uploads are not in the DB. They live in `uploads/` of csz-pybossa-orchestra.

## Known issues

- `config/postgresql/postgresql.conf` and `pg_hba.conf` are mounted to `/etc/postgresql/`, but Postgres is not started with `-c config_file=…`/`hba_file=…`. **The tuned settings are therefore not active.** The defaults in `pgdata/` apply instead. Fix: add `command: postgres -c config_file=/etc/postgresql/postgresql.conf -c hba_file=/etc/postgresql/pg_hba.conf`.
- pgAdmin's port 8080 is not published. In the multi-VM deploy, the proxy's upstream `${HOST_PGADMIN}:8080` therefore cannot reach it. It only works when the proxy is on the same Docker network (dev).
- The DNS zone has `*-db-standby` hosts, but replication is not set up (the replicator user is commented out in `initdb/`).
