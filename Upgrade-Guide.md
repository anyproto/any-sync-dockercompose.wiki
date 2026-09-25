This document provides detailed instructions for upgrading between different versions of the project.

# General Recommendations

- Always back up data dir (./storage) and configuration (./etc) before starting the upgrade process.
- Follow the instructions for the specific version you are upgrading to.

# Generic Update Routine

## Before the Upgrade

1. Ensure you have a complete backup of your data and configuration.

## Upgrade Process

1. Update the Git version to a specific tag:
   `git fetch -pP && git checkout <latest tag>`
   or to the latest version in the main branch:
   `git fetch -pP && git pull`
2. Run the command `make update`
3. Optionally, in some cases, it may be necessary to run `make upgrade`


## After the Upgrade

1. Check logs for any errors: `docker compose logs -f`
2. Verify that all critical functionalities are working as expected.

# Upgrading from v1.x.x to v2.x.x

Starting with version 2.0.1, we have switched from s3-emulator to MinIO for storing data uploaded via the any-sync-filenode daemon.
To preserve your data, you will need to manually migrate it from s3-emulator to MinIO.
You can use https://min.io/docs/minio/linux/reference/minio-mc/mc-mirror.html for this.

# Upgrading from v2.x.x to v3.x.x
Starting with version 3.0.0, mongo instances have been reduced from 3 to 1.
You need to reconfigure the mongo cluster for correct operation.
After upgrading, please run:
```
docker compose exec mongo-1 mongosh --port 27001 --eval 'rs.reconfig({_id: rs.conf()._id, members: [{ _id: 0, host: "mongo-1:27001" }]}, {force: true});'
```

# Upgrading from v3.x.x to v4.x.x
You need to transfer your modifications from the `.env` file to the `.env.override` file.

# Upgrading from v4.x.x to v5.x.x
A new variable has been added to the `.env.common` file, so before restarting, you need to run `make generate_env` to regenerate the `.env` file.
```
git fetch -pP
git checkout v5.<X>.<X>
make generate_env
make restart
```

# Upgrading from v5.x.x to v6.x.x
Same as [Upgrading from v4.x.x to v5.x.x](#upgrading-from-v4xx-to-v5xx).

# Upgrading from v6.x.x to v7.x.x
The `.env` file is no longer auto-generated. The `.env.default` and `.env.override` files have been replaced by a single `.env.example`.

1. Pull the latest changes:
   ```
   git fetch -pP && git pull
   ```
2. Create your new `.env` from the example:
   ```
   cp .env.example .env
   ```
3. Re-apply any customizations you had in `.env.override` directly into `.env` (e.g. `EXTERNAL_LISTEN_HOSTS`, `STORAGE_DIR`, etc.).

# Upgrading from v7.x.x to v8.x.x

Starting with version 8.0.0, MinIO is replaced by [Garage](https://garagehq.deuxfleurs.fr/) as the
S3-compatible storage backend for `any-sync-filenode`. MinIO
[declared its open-source edition unmaintained](https://github.com/minio/minio/commit/7aac2a2c5b7c882e68c1ce017d8256be2feea27f)
and now points users to its paid product — see
[issue #178](https://github.com/anyproto/any-sync-dockercompose/issues/178).

**Your files are not lost.** They stay in `./storage/minio` until you delete them yourself, and the
migration below copies them into Garage with a full checksum verification.

You cannot lose data by upgrading without reading this guide: an outdated `.env` makes
`docker compose` fail immediately, and a non-migrated `./storage/minio` makes the `s3-guard` service
stop the whole stack with instructions. A fresh install needs no migration and uses Garage from the start.

## 1. Stop the stack

```
docker compose down        # or: make down
```

## 2. Back up your data

```
cp -a storage storage.backup
```

Make sure you have enough free disk space: during the migration the blobs exist twice (in
`./storage/minio` and in `./storage/garage`).

## 3. Update the repository and your `.env`

```
git fetch -pP && git checkout v8.0.1
```

> **Use v8.0.1 or later.** In v8.0.0 the `migrate` profile uses the official `quay.io/minio/minio` image,
> which is no longer published, so `make migrate` may fail to pull it. v8.0.1 switches to a community build.

If you never customized `.env`, just run `cp .env.example .env` and re-apply your settings
(e.g. `EXTERNAL_LISTEN_HOSTS`, `STORAGE_DIR`). Otherwise apply the changes by hand.

Remove:
```ini
MINIO_VERSION=...
MINIO_BUCKET=...
MINIO_PORT=9000
MINIO_WEB_PORT=9001
```

Add (keep your existing `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`):
```ini
GARAGE_VERSION=v2.3.0

# used only by the one-off migration below; official MinIO images are no longer
# published, so a community build is used (any MinIO image you still have locally works too)
MINIO_LEGACY_IMAGE=pgsty/minio:RELEASE.2026-08-04T00-00-00Z
RCLONE_VERSION=1.71.1

S3_ENDPOINT=http://garage:3900
S3_BUCKET=any-sync-files
S3_REGION=us-east-1

# 64 hex chars; port 3901 is not published, so the default is fine for a single node
GARAGE_RPC_SECRET=6b6579206f6e6c792075736564206c6f63616c6c7920627920612073696e676c

# the name of your old MinIO bucket — set it to your previous MINIO_BUCKET value
S3_LEGACY_BUCKET=minio-bucket
```

## 4. Run the migration

```
docker compose --profile migrate run --rm s3-migrate
docker compose --profile migrate rm -sf minio-legacy   # stop the old MinIO again
```

or, with make:

```
make migrate
```

This starts the old MinIO server and Garage side by side, copies every object with
[rclone](https://rclone.org/), verifies all checksums, and writes
`./storage/garage/.migrated-from-minio` on success. It is safe to re-run: an interrupted copy
resumes, and a completed migration exits immediately without touching anything.

## 5. Start the stack

```
docker compose up -d       # or: make start
```

Check that everything is healthy (`docker compose ps`) and open a previously uploaded file or image
in the Anytype client.

## 6. Delete the old MinIO data (optional, later)

Once you are confident everything works:

```
rm -rf ./storage/minio     # or: make cleanLegacyMinio
```

## Rollback

The migration is non-destructive, so a rollback is possible until step 6:

```
docker compose down
git checkout v7.2.1
cp .env.backup .env        # or restore the MINIO_* variables
docker compose up -d
```

If you also want to discard anything written to Garage, remove `./storage/garage` before starting again.

## Notes

- Only file blobs are stored in S3. The filenode index lives in Redis and the coordinator state in
  MongoDB — neither is affected by this migration.
- Garage runs single-node (`replication_factor = 1`), configured in `garage/garage.toml`.
  It has no web console; MinIO's console port (`9001`) is gone.
- Garage data lives in `./storage/garage` (`meta/` + `data/`).
