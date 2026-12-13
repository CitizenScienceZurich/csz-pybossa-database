# config/

| Path | Used by | Purpose |
|---|---|---|
| `secrets/postgres_pw.txt` | `postgres` (Compose secret) | Password of the superuser `postgres` |
| `secrets/pybossa_pw.txt` | `postgres` → `initdb/init-user-db.sh` | Password of the app user `pybossa`. Use the same value as `POSTGRES_PASSWORD` in csz-pybossa-orchestra's `.env.*` |
| `secrets/pgadmin_pw.txt` | `pgadmin` (Compose secret) | Password of the pgAdmin login |
| `pgadmin/.env` | `pgadmin` | `PGADMIN_DEFAULT_EMAIL=<login e-mail>` |
| `pgadmin/servers.json` | `pgadmin` | Pre-registers the server `Pybossa-Postgres` (host `postgres`, user `pybossa`) |
| `postgresql/postgresql.conf` | `postgres` (mounted, see note) | Tuned with [PGTune](https://pgtune.leopard.in.ua/) for 4 GB RAM / 4 CPU / HDD: `shared_buffers=1GB`, `max_connections=200`, `listen_addresses='*'` |
| `postgresql/pg_hba.conf` | `postgres` (mounted, see note) | Trusts local connections. Remote connections need `scram-sha-256` |

Secret files contain only the plain password (one line). Contents of `secrets/` are gitignored. Use a different password for each file. For production you can create external Docker secrets instead and reference them as `external: true` in [`../compose.yaml`](../compose.yaml).

**Note:** The two `postgresql/` files are currently mounted but not loaded. See *Known issues* in the [main README](../README.md#known-issues).
