# Postgres

Several services run their own Postgres container. Minor and patch updates (for example 18.7 to 18.8) are safe to apply with the normal [upgrade](Upgrading.md) flow. Major updates (for example 18 to 19) are not, and Dependabot is configured to skip them.

## Why a major upgrade needs care

Each Postgres major version has its own on-disk format, so a new major version cannot read the old data directory.

From Postgres 18, the official image keeps its data under `/var/lib/postgresql/<major>/docker`, and our compose files mount the parent, `/var/lib/postgresql`. If you only change the image tag from 18 to 19, the new container finds `/var/lib/postgresql/19/docker` empty and creates a brand new, empty database. The old data is still there under `18/docker`, but the application starts against a blank database. For Authentik, that also breaks sign-in for every app that uses it.

So a major upgrade is a dump of the old version and a restore into the new one.

## Before you start

* Check that the application supports the new Postgres major version (release notes or install docs).
* Prefer waiting for the first point release (x.1) of a new major version.
* Upgrade one service at a time. Leave Authentik until last, since other apps sign in through it.
* Plan a short outage for the service.

## Procedure

Replace `<db>` with the Postgres container name (for example `linkwarden-postgres`), `<user>` with its `POSTGRES_USER`, and `<compose>` with its compose file.

1. Stop the application containers, but leave the database running, so nothing writes during the dump.

   ```shell
   docker stop <app containers>
   ```

2. Dump every database and role with the old version's tools.

   ```shell
   docker exec <db> pg_dumpall -U <user> > <db>-$(date +%F).sql
   ```

   Check the file is not empty and ends with `PostgreSQL database cluster dump complete`.

3. Stop the stack and back up the data directory (on the NAS, a snapshot of the share is enough).

   ```shell
   docker compose -f <compose> down
   ```

4. Change the image to the new major version in the compose file, pinned by digest with the version in a comment, and start only the database. It creates an empty cluster under the new major directory, next to the old one.

   ```shell
   docker compose -f <compose> up -d <db>
   ```

5. Restore the dump, then refresh the planner statistics. An error that the `<user>` role already exists is expected and harmless.

   ```shell
   docker exec -i <db> psql -U <user> -d postgres < <db>-YYYY-MM-DD.sql
   docker exec <db> vacuumdb -U <user> --all --analyze-in-stages
   ```

6. Start the rest of the stack, check the logs, and log in to confirm the data is there.

   ```shell
   docker compose -f <compose> up -d
   ```

7. Once you are happy, delete the old `<old major>/docker` directory and the dump file.

## Rolling back

Until step 7 the old data is untouched. Put the old image tag back and run `docker compose -f <compose> up -d`, and the old version picks up its own directory again.

## Immich

Immich uses its own image (`ghcr.io/immich-app/postgres`) with the VectorChord and pgvector extensions. Read the Immich release notes before a major upgrade, and make sure the new image carries the same extensions, or the restore will fail.
