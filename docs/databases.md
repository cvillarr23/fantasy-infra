---
title: Databases
description: PostgreSQL storage, logical backups, restore and the read-only reader role.
sidebar_position: 4
---

`fantasy-db` runs one PostgreSQL 15/TimescaleDB pod with persistent storage. The chart provides no backup job or automated restore, so schedule and test backups yourself. Set `postgres.enabled: false` and `postgres.host` to use your own PostgreSQL with the TimescaleDB extension.

```mermaid
flowchart LR
    App[API and Jobs] -->|bot_admin| DB[(PostgreSQL / TimescaleDB)]
    Grafana[Grafana] -->|grafana_reader SELECT| DB
    Secret[Kubernetes Secrets] -->|credentials| App
    Secret -->|initialization and role Job| DB
    DB -->|PGDATA| PVC[RWO PVC]
    DB -->|pg_dump| Backup[Off-cluster backup]
    Backup -->|pg_restore rehearsal| Test[Isolated compatible database]
```

## What does the chart deploy?

| Setting | Behavior |
|---|---|
| StatefulSet | `fantasy-db`, one replica, with no failover |
| Image | `postgres.image`, `timescale/timescaledb:latest-pg15` by default. It's a floating tag, separate from the application digests. |
| Database and writer | `fantasy_football` and `bot_admin` |
| Storage | The `db-storage` claim template: `postgres.storage` (10Gi), ReadWriteOnce, `postgres.storageClassName` or the default class |
| Data directory | `pgdata` beneath the data mount, so PostgreSQL doesn't initialize a non-empty volume root |
| Connections | `max_connections=20`. `values-draft-day.yaml` raises it to 50. |
| Credentials | The `database-credentials` Secret. Never store passwords in Git. |

```bash
kubectl get statefulset fantasy-db -n <namespace>
kubectl get pvc -n <namespace>
kubectl describe pod fantasy-db-0 -n <namespace>
kubectl logs fantasy-db-0 -n <namespace> -c postgres --tail=100
```

A PVC that survives a pod restart is persistence, not a backup. Record your storage provider's retention policy and failure domain before maintenance.

## Back up the database

:::info[Prerequisites]
Use a private workstation with `kubectl` access, enough disk space and an encrypted off-cluster destination. Dumps contain private league data. Choose a compatible PostgreSQL/TimescaleDB environment for restores, and note the installed extension version.
:::

1. Create a custom-format logical dump without printing credentials:

   ```bash
   umask 077
   kubectl exec -n <namespace> fantasy-db-0 -c postgres -- \
     sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -h 127.0.0.1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc --no-owner --no-acl' \
     > fantasy-db.dump
   ```

2. Check the command's exit status, then list the archive with a compatible local `pg_restore --list fantasy-db.dump`.
3. Store the dump and its checksum off-cluster and encrypted. Record the database and extension versions and the source revision.
4. Restore it to an isolated database and check table counts, representative queries and TimescaleDB objects. A readable archive doesn't prove recoverability.

## Restore to an isolated target

1. Provision an empty PostgreSQL target with the same TimescaleDB extension version. Keep it disconnected from the API, the job launcher and queue consumers.
2. Supply a restricted libpq password file:

   ```bash
   export PGHOST=<restore-host> PGPORT=5432
   export PGUSER=restore_admin PGDATABASE=fantasy_restore
   export PGPASSFILE=/private/location/restore.pgpass
   psql -v ON_ERROR_STOP=1 -c 'CREATE EXTENSION IF NOT EXISTS timescaledb;'
   psql -v ON_ERROR_STOP=1 -c 'SELECT timescaledb_pre_restore();'
   pg_restore --exit-on-error --no-owner --no-acl --dbname="$PGDATABASE" fantasy-db.dump
   psql -v ON_ERROR_STOP=1 -c 'SELECT timescaledb_post_restore();'
   ```

3. Verify the schema, row counts, extension objects and application read queries. Recreate roles and grants separately, because the dump excludes ownership and ACLs.
4. For a production recovery, schedule downtime, pause writers and consumers, take a final backup and agree on the cutover before you change storage or connection settings. Keep the original PVC until validation completes.

Follow the [TimescaleDB logical restore procedure](https://www.tigerdata.com/docs/deploy/self-hosted/backup-and-restore/logical-backup). Restore serially: parallel `pg_restore -j` doesn't restore TimescaleDB catalogs correctly. If a restore fails, keep the target isolated and investigate before you use it.

:::warning[A restore doesn't undo ESPN actions]
Restored state can disagree with queued work or moves already made on ESPN. Reconcile execution records and broker messages before you resume publishers, and never replay queues just because a restore succeeded.
:::

## How do I maintain the read-only role?

With `postgres.readonlyRole.enabled: true`, the one-shot Job `postgres-readonly-role-init` is idempotent. It creates or rotates the `grafana_reader` login, grants connect, `public` schema usage and SELECT on existing tables, and sets default SELECT privileges for tables the executing role creates later. It reads the password from the `readonly-database-credentials` Secret.

Your Grafana datasource should use this reader, never `bot_admin`. Tables created by another owner need that owner's default privileges set separately.

A completed Job doesn't rerun when the reader Secret changes. After a rotation, delete the Job so your next sync or `helm upgrade` recreates it, refresh the datasource, then check that a read query succeeds and writes are refused.

## Related

- [Secrets](secrets.md)
- [Operations](operations.md)
